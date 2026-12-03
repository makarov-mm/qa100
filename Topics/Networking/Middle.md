# Networking Middle Interview Questions

Design for network behavior in production: load balancing, service communication, performance tuning, and failure diagnosis.

## Question 001

### Question
What is the difference between layer 4 and layer 7 load balancing?

### Answer
A layer 4 balancer routes by IP and port without inspecting content, so it is fast and protocol-agnostic. A layer 7 balancer understands HTTP, so it can route by path or header, terminate TLS, retry, and inject headers. Layer 7 adds latency and CPU cost but enables richer policies.

## Question 002

### Question
What are sticky sessions, and why are they often discouraged?

### Answer
The load balancer routes a client to the same server each time, typically by cookie. They support in-memory session state but cause uneven load and lose sessions when a server fails. Storing session state in a shared store or token keeps servers stateless.

## Question 003

### Question
How do health checks affect availability?

### Answer
Liveness checks determine whether to restart an instance; readiness checks determine whether to send it traffic. A readiness check that depends on a shared database can mark every instance unhealthy at once, turning a partial outage into a full one. Keep checks cheap and scoped.

## Question 004

### Question
What is connection draining?

### Answer
When an instance is removed, the load balancer stops sending new requests but lets in-flight requests finish within a timeout. Applications should handle `SIGTERM` by failing readiness, finishing work, and closing connections. Without draining, deployments cause errors.

## Question 005

### Question
How does DNS-based load balancing differ from a load balancer?

### Answer
DNS returns different addresses to different clients, possibly by geography or weight. It is simple and global but limited by caching: clients and resolvers may ignore low TTLs, so failover is slow and uneven. Anycast or load balancers react faster.

## Question 006

### Question
What is anycast?

### Answer
The same IP prefix is announced from many locations, and BGP routing delivers packets to the topologically nearest one. CDNs and public DNS resolvers use it for low latency and DDoS absorption. Long-lived TCP connections can break if routes change mid-connection.

## Question 007

### Question
What is BGP, and why do BGP incidents cause large outages?

### Answer
The Border Gateway Protocol exchanges routes between autonomous systems on the internet. Misconfigured or hijacked announcements can withdraw or redirect traffic for whole networks. Route filtering, RPKI validation, and careful change management reduce the risk.

## Question 008

### Question
What is Nagle's algorithm, and when do you disable it?

### Answer
It delays small TCP writes to combine them into larger segments, reducing packet overhead. Combined with delayed ACKs, it can add tens of milliseconds of latency to request-response protocols. Interactive and low-latency applications set `TCP_NODELAY` and batch writes themselves.

## Question 009

### Question
What is the bandwidth-delay product, and why does it matter?

### Answer
It is bandwidth multiplied by round-trip time, the amount of data in flight needed to fill the link. A 1 Gbit/s link with 100 ms RTT needs about 12.5 MB in flight. If TCP buffers or windows are smaller, throughput stays below link capacity regardless of bandwidth.

## Question 010

### Question
How do you reduce latency for users far from your servers?

### Answer
Serve static content from a CDN, terminate TLS at edge locations, reuse connections, use HTTP/2 or HTTP/3, reduce round trips by batching requests, and deploy read replicas or services in additional regions. The speed of light sets a minimum: about 1 ms RTT per 100 km of fiber.

## Question 011

### Question
What is a service mesh?

### Answer
An infrastructure layer, often sidecar proxies like Envoy managed by Istio or Linkerd, that handles service-to-service traffic: mTLS, retries, timeouts, load balancing, and telemetry. It moves networking concerns out of application code at the cost of extra hops, resource use, and operational complexity.

## Question 012

### Question
What is mTLS, and why use it between services?

### Answer
Mutual TLS requires both client and server to present certificates, authenticating both sides and encrypting traffic. It supports zero-trust networks where the internal network is not trusted. Certificate issuance and rotation must be automated.

## Question 013

### Question
How does service discovery work?

### Answer
Services register their instances in a registry such as Consul, etcd, or Kubernetes endpoints, and clients look them up by name, often via DNS or a sidecar. Health information removes failing instances. Client-side discovery lets clients balance load; server-side uses a load balancer.

## Question 014

### Question
What happens to TCP connections behind a NAT or firewall with idle timeouts?

### Answer
Middleboxes drop state for idle connections after a timeout, sometimes a few minutes. The next packet is dropped or reset, and the application may hang until its own timeout. Send application-level or TCP keep-alives more often than the shortest idle timeout.

## Question 015

### Question
How do you diagnose intermittent network timeouts between services?

### Answer
Correlate timeouts with time, instances, and destinations; check connection pool exhaustion, DNS resolution times, retransmission counters, conntrack table usage, and load balancer logs. Packet captures with `tcpdump` at both ends show whether packets were sent, lost, or delayed.

## Question 016

### Question
What is the conntrack table, and how can it fail?

### Answer
Linux netfilter tracks connection state for NAT and stateful firewalling in a fixed-size table. Under many short connections it fills up, and new connections are dropped with "nf_conntrack: table full" messages. Increase limits, reduce connection churn, or bypass tracking for specific traffic.

## Question 017

### Question
How does QUIC improve connection setup and mobility?

### Answer
QUIC combines transport and TLS 1.3 handshakes, needing one round trip, or zero for resumed connections. Connections are identified by connection IDs rather than IP and port, so they survive network changes such as switching from Wi-Fi to cellular.

## Question 018

### Question
What should you consider when designing timeouts for chained service calls?

### Answer
Use a total deadline from the edge and pass the remaining budget downstream, so inner calls never wait longer than the caller will. Leave time for retries and error handling. Uniform fixed timeouts at every layer cause wasted work after the client has already given up.

## Question 019

### Question
What is a DDoS attack, and how is it mitigated?

### Answer
A distributed denial-of-service attack floods a target with traffic from many sources, at the network layer (SYN floods, UDP amplification) or application layer (expensive HTTP requests). Mitigations include anycast scrubbing services, rate limiting, SYN cookies, caching, and autoscaling with cost limits.

## Question 020

### Question
What are SYN cookies?

### Answer
A defense against SYN floods. Instead of storing state for each half-open connection, the server encodes it into the initial sequence number of its SYN-ACK. Only when a valid ACK returns does it allocate state, so the backlog cannot be exhausted by spoofed SYNs.

## Question 021

### Question
How does Kubernetes networking route traffic to pods?

### Answer
Every pod gets its own IP, and a CNI plugin connects pods across nodes. A Service gets a stable virtual IP, and kube-proxy (iptables or IPVS) or eBPF dataplanes route it to healthy pod endpoints. Ingress or Gateway API resources expose HTTP routes from outside.

## Question 022

### Question
What is the difference between egress and ingress traffic controls?

### Answer
Ingress rules control traffic entering a network or workload; egress rules control traffic leaving it. Restricting egress limits data exfiltration and the reach of compromised workloads. Kubernetes NetworkPolicies and cloud security groups support both directions.

## Question 023

### Question
How do you choose between REST, gRPC, and messaging for service communication?

### Answer
REST over HTTP is universal and easy to debug, suiting public APIs. gRPC offers typed contracts, efficient binary encoding, and streaming for internal low-latency calls. Messaging decouples services in time and absorbs load spikes, suiting asynchronous workflows where immediate responses are unnecessary.

## Question 024

### Question
What is TCP head-of-line blocking at the connection-pool level?

### Answer
With HTTP/1.1, a slow response occupies a pooled connection, and requests queue behind it when the pool is exhausted. Symptoms are latency spikes despite low CPU. Increase pool size carefully, use HTTP/2 multiplexing, and set per-request timeouts.

## Question 025

### Question
How do IPv6 and dual-stack environments affect applications?

### Answer
Clients may prefer IPv6 and fall back to IPv4 using Happy Eyeballs. Applications that store IP addresses must handle both formats, and allowlists must include both. Binding a server only to `0.0.0.0` listens on IPv4 only; use `::` with dual-stack settings to accept both.
