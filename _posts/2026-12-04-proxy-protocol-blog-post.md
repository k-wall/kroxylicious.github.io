---
title: "Preserving Client Identity: PROXY Protocol in Kroxylicious"
date: 2026-12-04
authors:
  - kwall
tags:
  - proxy-protocol
  - load-balancer
  - kubernetes
  - security
---

When you place a load balancer in front of your Kafka proxy, something important gets lost: the real client's IP address.
The proxy sees only the load balancer's address, making it impossible to implement IP-based security policies, accurate audit logs, or client-specific rate limiting.

For organizations with compliance requirements—such as financial services and healthcare—knowing the real client IP address isn't just useful, it's mandatory.
Audit trails must accurately reflect who accessed what data and when.
PROXY protocol support provides this foundation, preserving client identity through load balancers so that Kroxylicious and its filters can see the true source of every connection.

This is where the PROXY protocol comes in—and now Kroxylicious supports it! 🐊

## The Problem: Lost in Translation

Modern Kafka deployments often sit behind load balancers for high availability and traffic distribution.
Whether you're using AWS Network Load Balancers, HAProxy, Envoy, or any other Layer 4 load balancer, the challenge is the same: the load balancer terminates the original TCP connection and creates a new one to the backend proxy.

From the proxy's perspective, every connection appears to originate from the load balancer's IP address.
This creates several problems:

- **Security policies fail**: IP-based access controls can't distinguish between different clients
- **Audit trails are incomplete**: Compliance requirements demand knowing the real client identity
- **Rate limiting breaks**: Per-client quotas become per-load-balancer quotas
- **Troubleshooting is harder**: Correlating client behavior with connection logs becomes impossible

## The Solution: PROXY Protocol Support

The [PROXY protocol](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt) is an industry-standard solution that preserves client connection information through load balancers.
The load balancer prepends a small header to the connection containing the original client's IP address, port, and protocol details.
The backend service (Kroxylicious, in our case) reads this header and makes the real client information available to filters through the `FilterContext` API, which exposes both `peerAddress()` (the load balancer) and `clientAddress()` (the real client).

Kroxylicious 0.27.0 introduces comprehensive PROXY protocol support across three key integration points.

Here's how it works in practice:

**Bare Metal Deployment:**

```mermaid
graph LR
    Client[Kafka Client<br/>IP: 203.0.113.42]
    LB[Load Balancer<br/>HAProxy/Envoy<br/>IP: 10.0.1.10]
    Proxy[Kroxylicious<br/>FilterContext exposes:<br/>peerAddress: 10.0.1.10<br/>clientAddress: 203.0.113.42]
    Kafka[Kafka Cluster]
    
    Client -->|TCP Connection| LB
    LB -->|PROXY v2 Header<br/>+ Kafka Protocol<br/>Source: 203.0.113.42| Proxy
    Proxy -->|Kafka Protocol| Kafka
    
    style LB fill:#e1f5ff
    style Proxy fill:#fff4e1
    style Client fill:#f0f0f0
    style Kafka fill:#e8f5e9
```

**Cloud Deployment (AWS):**

```mermaid
graph LR
    Client[Kafka Client<br/>IP: 203.0.113.42]
    NLB[AWS NLB<br/>IP: 10.0.1.10]
    K8s[Kubernetes Service]
    Proxy[Kroxylicious Pod<br/>FilterContext exposes:<br/>peerAddress: 10.0.1.10<br/>clientAddress: 203.0.113.42]
    Kafka[Kafka Cluster]
    
    Client -->|TCP Connection| NLB
    NLB -->|PROXY v2 Header<br/>+ Kafka Protocol<br/>Source: 203.0.113.42| K8s
    K8s --> Proxy
    Proxy -->|Kafka Protocol| Kafka
    
    style NLB fill:#ff9900
    style K8s fill:#326ce5
    style Proxy fill:#fff4e1
    style Client fill:#f0f0f0
    style Kafka fill:#e8f5e9
```

Without PROXY protocol, Kroxylicious would see only the load balancer's IP (10.0.1.10) instead of the real client IP (203.0.113.42).

### 1. Runtime: Per-Gateway Configuration

The proxy runtime now supports PROXY protocol configuration at the virtual cluster level.
You can enable it selectively for specific gateways, giving you fine-grained control over which entry points expect PROXY protocol headers.

```yaml
virtualClusters:
  - name: demo
    target:
      cluster: my-cluster
    gateways:
      - name: loadbalanced
        portIdentifiesNode:
          bootstrapAddress: proxy.example.com:9192
          advertisedBrokerAddressPattern: proxy.example.com
        proxyProtocol:
          mode: required
```

The runtime supports both PROXY protocol v1 (text-based) and v2 (binary), with v2 being the recommended choice for better performance and extensibility.

### 2. Operator: Kubernetes Integration

For Kubernetes deployments, the operator now exposes PROXY protocol configuration through the `KafkaProxyIngress` custom resource.
This makes it seamless to integrate with Kubernetes load balancers and ingress controllers that support PROXY protocol.

```yaml
apiVersion: kroxylicious.io/v1alpha1
kind: KafkaProxyIngress
metadata:
  name: demo-ingress
spec:
  loadBalancer:
    bootstrapAddress: "$(virtualClusterName).kafkaproxy.example.com"
    advertisedBrokerAddressPattern: "broker-$(nodeId).$(virtualClusterName).kafkaproxy.example.com"
    proxyProtocol:
      mode: REQUIRED
  infrastructure:
    annotations:
      service.beta.kubernetes.io/aws-load-balancer-proxy-protocol: "*"
```

The operator automatically configures the proxy deployment to expect PROXY protocol headers on the appropriate ports, handling all the plumbing for you.
The `infrastructure.annotations` section shows how to enable PROXY protocol on an AWS Network Load Balancer—the annotation instructs AWS to send PROXY protocol v2 headers to all target groups.

### 3. Filter API: Access to Client Context

Filter authors can now access the real client address and PROXY protocol information through the enhanced `FilterContext`.
This enables filters to make decisions based on the actual client identity, not the load balancer's address.

```java
@Override
public CompletionStage<RequestFilterResult> onRequest(
        ApiKeys apiKey,
        RequestHeaderData header,
        RequestData request,
        FilterContext context) {
    
    // Access the real client address
    SocketAddress clientAddress = context.clientAddress();
    
    // Access PROXY protocol details if available
    Optional<ClientProxyProtocolContext> proxyContext = context.clientProxyProtocolContext();
    
    // Implement IP-based logic using real client identity
    return applySecurityPolicy(clientAddress);
}
```

This API enables powerful use cases like IP allowlisting, geographic routing, and client-specific transformations—all based on the true client identity.

One important caveat: `clientAddress()` is **not authenticated** by Kroxylicious.
It's derived from the PROXY protocol header sent by whatever connected to the listener, so a client that can reach the listener directly could forge it with a syntactically valid header of its own.
Treat it as untrusted for authorization or audit decisions unless your deployment guarantees that only a trusted PROXY protocol sender (your load balancer) can reach the listener—something Kroxylicious itself cannot verify.
Where that guarantee doesn't hold, use `peerAddress()`, the actual remote address of the connection, which can't be forged this way.

## See It In Action

Want to try PROXY protocol support yourself?
We've prepared a complete demonstration showing Kroxylicious working with various load balancers.

**[Video Walkthrough]** _(Coming soon)_

**[Step-by-Step Instructions]** _(Coming soon)_

The demo covers:

- Setting up a load balancer with PROXY protocol enabled
- Configuring Kroxylicious to accept PROXY protocol connections
- Verifying client IP preservation in logs and filters
- Deploying on Kubernetes with the operator

## Contributors

This feature represents significant engineering effort across multiple components of Kroxylicious.
Special thanks to:

- **[Keith Wall](https://github.com/k-wall)**
- **[Tom Bentley](https://github.com/tombentley)**
- **[Hrishabh Gupta](https://github.com/hrishabhsaini)**
- **[OuO](https://github.com/mapan1984)**

## What's Next?

PROXY protocol support opens up new possibilities for Kroxylicious deployments.
We're excited to see how the community uses this feature to build more secure, observable, and compliant Kafka infrastructures.

Have questions or feedback?
Join the conversation on our [GitHub Discussions](https://github.com/kroxylicious/kroxylicious/discussions) or [Slack channel](https://kroxylicious.io/community/).

Happy proxying! 🐊