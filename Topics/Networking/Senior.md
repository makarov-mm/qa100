# Networking Senior Interview Questions

Architect network topologies for reliability and security, plan global traffic, and lead investigations of network incidents.

## Question 001

### Question
How would you design network topology for a multi-region service?

### Answer
Use isolated virtual networks per region with non-overlapping address ranges, private connectivity between regions, and global traffic management through anycast or DNS steering. Keep data paths regional where possible to limit cross-region latency and cost. Plan failover so one region can absorb another's traffic.

## Question 002

### Question
How do you plan IP address space for a growing organization?

### Answer
Allocate non-overlapping CIDR blocks per environment, region, and account from a central plan with growth headroom, because overlapping ranges block peering and VPNs later. Kubernetes pod and service ranges consume large blocks. Track allocations in an IPAM tool.

## Question 003

### Question
What is zero-trust networking?

### Answer
Network location grants no implicit trust. Every request is authenticated, authorized, and encrypted, based on workload and user identity, device posture, and policy. Implementation includes mTLS between services, identity-aware proxies for users, and fine-grained segmentation instead of flat internal networks.

## Question 004

### Question
How do you design global traffic failover?

### Answer
Combine health-checked DNS or anycast with regional load balancers. Define what triggers failover, such as error rates or synthetic checks, test it regularly, and make sure the target region has capacity. Account for DNS caching and the dependency on data replication for state.

## Question 005

### Question
How would you investigate a sudden rise in latency for one region's users?

### Answer
Segment by client network, ISP, and edge location; compare CDN and origin timings; check BGP route changes, provider status, and packet loss with traceroute or MTR from affected locations. Real user monitoring and synthetic probes from multiple networks distinguish internet path issues from server problems.

## Question 006

### Question
What are the trade-offs of terminating TLS at the edge versus end to end?

### Answer
Edge termination reduces handshake latency and lets the CDN or load balancer inspect and cache traffic. Traffic behind the edge must then be re-encrypted to stay protected, and keys live with the provider. End-to-end TLS limits exposure but prevents layer 7 features at intermediate hops.

## Question 007

### Question
How do you manage certificates at scale?

### Answer
Automate issuance and renewal with ACME or an internal CA, use short-lived certificates, monitor expiry, and centralize inventory. Certificate expiry remains a common outage cause. Plan for CA rotation and test clients with new chains before rollout.

## Question 008

### Question
How do you reduce the blast radius of network misconfiguration?

### Answer
Manage network configuration as code with reviews and automated validation, roll changes out gradually per zone or region, and keep fast rollback paths. Segment networks so one mistake does not affect all services, and avoid changing several layers at once.

## Question 009

### Question
How would you design egress control for a regulated environment?

### Answer
Route outbound traffic through controlled egress gateways or proxies with allowlisted destinations, log all connections, and use private endpoints for cloud services instead of public internet paths. Deny direct internet access from workloads by default.

## Question 010

### Question
What do you consider when choosing between a service mesh and library-based networking features?

### Answer
A mesh gives uniform mTLS, retries, and telemetry across languages without code changes, but adds latency, resource cost, and an operational component that can fail. Libraries are cheaper and simpler for homogeneous stacks. Choose based on the number of languages, security requirements, and platform team capacity.

## Question 011

### Question
How do you protect APIs from abusive traffic at scale?

### Answer
Layer defenses: edge DDoS protection, WAF rules, per-client rate limits and quotas, bot detection, authentication, and expensive-operation limits. Return 429 with retry hints and design clients with backoff. Monitor for distributed low-rate abuse that per-IP limits miss.

## Question 012

### Question
How does long-lived connection handling affect load balancing and deployments?

### Answer
WebSockets and gRPC streams pin clients to instances, so new instances receive little traffic and load stays uneven. Deployments must drain connections gracefully and clients must reconnect with jitter to avoid thundering herds. Periodically rebalancing connections helps.

## Question 013

### Question
What is the thundering herd problem in networking?

### Answer
Many clients act simultaneously, such as reconnecting after an outage or refreshing cached DNS or tokens at the same time, overwhelming a service. Add jitter to retries and expiry times, use exponential backoff, and admit reconnects gradually.

## Question 014

### Question
How do you approach network performance testing before launch?

### Answer
Generate load from multiple regions and networks that match real user distribution, include TLS handshakes and connection churn, and test failure scenarios like packet loss and latency injection. Validate limits of load balancers, NAT gateways, and conntrack, not just application servers.

## Question 015

### Question
What hidden network limits commonly cause production incidents in the cloud?

### Answer
NAT gateway port exhaustion, per-instance bandwidth or packets-per-second limits, load balancer connection limits, DNS query rate limits per instance, and security group connection tracking limits. Read provider quotas and monitor these metrics before they surprise you.

## Question 016

### Question
How do you secure DNS for an organization?

### Answer
Use DNSSEC where supported to authenticate records, restrict zone transfers, protect registrar accounts with MFA and registry locks, monitor for unexpected record changes, and clean up dangling CNAMEs that allow subdomain takeover. Use encrypted DNS for clients where appropriate.

## Question 017

### Question
What is subdomain takeover?

### Answer
A DNS record points to a deprovisioned external resource, such as a deleted cloud storage bucket or app, and an attacker claims that resource name to serve content on your subdomain. Remove records when deleting resources and scan DNS zones regularly.

## Question 018

### Question
How would you design connectivity between on-premises systems and the cloud?

### Answer
Choose between site-to-site VPN for quick, lower-throughput links and dedicated connections like ExpressRoute or Direct Connect for predictable bandwidth and latency. Use redundant links and BGP for failover, plan DNS resolution in both directions, and avoid overlapping address ranges.

## Question 019

### Question
How do you observe network behavior in a microservices system?

### Answer
Collect per-hop metrics for latency, errors, and retries from proxies or clients, distributed traces with network spans, flow logs for connectivity, and TCP-level statistics like retransmissions. eBPF-based tools can observe traffic without application changes.

## Question 020

### Question
How do retries at multiple layers interact during an outage?

### Answer
If the client, gateway, and each service retry three times, a single failing call can multiply into dozens of attempts, amplifying load on the struggling dependency. Retry at one layer, use retry budgets, and honor `Retry-After` and circuit breakers.

## Question 021

### Question
How do you evaluate migrating internal APIs to HTTP/3?

### Answer
HTTP/3 helps most on lossy, high-latency, or mobile networks. Inside data centers the benefit is small, while UDP may be rate-limited or poorly supported by middleboxes and observability tools. Evaluate CPU cost, tooling support, and fallback behavior before adopting it.

## Question 022

### Question
What is a network partition, and how should applications behave during one?

### Answer
Groups of nodes cannot communicate while each continues running. Applications must decide whether to stop serving to preserve consistency or continue with possible divergence. Use timeouts, quorum-based decisions, and clear user-facing degradation instead of indefinite hangs.

## Question 023

### Question
How do you plan for the failure of a cloud availability zone?

### Answer
Spread instances and load balancers across zones, replicate data synchronously within the region, and keep enough spare capacity to absorb a zone's traffic. Avoid zonal single points such as one NAT gateway, and test by draining a zone deliberately.

## Question 024

### Question
How do you lead a network incident postmortem?

### Answer
Build a timeline from logs, metrics, flow data, and change records, identify contributing factors including monitoring gaps and unclear ownership between teams or providers, and focus on systemic fixes. Network incidents often cross team boundaries, so involve all owners of the path.

## Question 025

### Question
What networking knowledge should application developers have, in your view?

### Answer
How DNS caching, TCP connections and pooling, TLS, timeouts, and HTTP caching behave, and how to use tools like `curl`, `dig`, and `tcpdump`. Most production network issues surface as application symptoms, and developers who understand them resolve incidents faster.
