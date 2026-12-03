# Networking JuniorPlus Interview Questions

Understand protocol behavior that affects application performance and troubleshoot common connectivity problems.

## Question 001

### Question
How does TCP ensure reliable delivery?

### Answer
Each byte has a sequence number, the receiver acknowledges received data, and the sender retransmits segments not acknowledged before a timeout or after duplicate ACKs. Checksums detect corruption. The receiver reorders segments so the application sees an in-order stream.

## Question 002

### Question
What is TCP flow control?

### Answer
The receiver advertises a window size telling the sender how much unacknowledged data it can accept. If the application reads slowly, the window shrinks and the sender pauses. This prevents overwhelming the receiver's buffer.

## Question 003

### Question
What is TCP congestion control?

### Answer
The sender limits its rate with a congestion window that grows while data is acknowledged and shrinks on signs of congestion such as packet loss. Slow start grows the window exponentially at first. Algorithms include CUBIC, the Linux default, and BBR, which models bandwidth and round-trip time.

## Question 004

### Question
What is the TIME_WAIT state?

### Answer
After actively closing a TCP connection, a socket stays in TIME_WAIT for twice the maximum segment lifetime, often 60 seconds in practice, to absorb delayed packets. Clients opening many short connections can exhaust ephemeral ports. Connection pooling and keep-alive avoid this.

## Question 005

### Question
Why should `HttpClient` be reused in .NET?

### Answer
Creating a new client per request opens new connections each time, leaving sockets in TIME_WAIT and risking port exhaustion. Reuse a long-lived client or use `IHttpClientFactory`, which pools handlers. Set `PooledConnectionLifetime` so DNS changes are picked up.

## Question 006

### Question
What is the difference between HTTP/1.1, HTTP/2, and HTTP/3?

### Answer
HTTP/1.1 sends one request at a time per connection, so browsers open several connections. HTTP/2 multiplexes many streams over one TCP connection with binary framing and header compression. HTTP/3 runs over QUIC on UDP, avoiding TCP-level head-of-line blocking and enabling faster connection setup.

## Question 007

### Question
What is head-of-line blocking in HTTP/2?

### Answer
HTTP/2 streams are independent at the HTTP layer, but they share one TCP connection. A lost TCP packet stalls delivery of all streams until it is retransmitted. QUIC handles loss per stream, so one lost packet only delays its own stream.

## Question 008

### Question
What happens during a TLS 1.3 handshake?

### Answer
The client sends supported cipher suites and a key share; the server replies with its key share, certificate, and a signature proving key ownership. Both derive session keys, and the handshake completes in one round trip. Resumption can allow 0-RTT data, which is replayable and must be idempotent.

## Question 009

### Question
How does a browser validate a TLS certificate?

### Answer
It checks that the certificate chains to a trusted root, is within its validity period, matches the hostname in the Subject Alternative Name, and has not been revoked. A missing intermediate certificate on the server is a common cause of failures on some clients.

## Question 010

### Question
What is SNI?

### Answer
Server Name Indication is a TLS extension where the client sends the requested hostname in the handshake. It lets one IP address serve many HTTPS sites with different certificates. Encrypted Client Hello hides this name from observers where supported.

## Question 011

### Question
What is a WebSocket?

### Answer
A full-duplex connection over a single TCP connection, started with an HTTP Upgrade handshake. Both sides can send messages at any time, suiting chat, live dashboards, and games. Proxies and load balancers must support long-lived connections and upgrades.

## Question 012

### Question
How do server-sent events differ from WebSockets?

### Answer
Server-sent events are a one-way stream from server to client over regular HTTP using `text/event-stream`, with automatic reconnection in browsers. They are simpler and proxy-friendly when only the server pushes updates. WebSockets are needed for frequent client-to-server messages.

## Question 013

### Question
What is CORS?

### Answer
Cross-Origin Resource Sharing lets a server tell browsers which other origins may read its responses, using headers like `Access-Control-Allow-Origin`. Non-simple requests trigger a preflight `OPTIONS` request. CORS is enforced by browsers and does not protect an API from non-browser clients.

## Question 014

### Question
What is an origin in web security?

### Answer
The combination of scheme, host, and port, such as `https://app.example.com:443`. The same-origin policy restricts scripts from reading responses from different origins. `http` and `https` versions of a site are different origins.

## Question 015

### Question
How does HTTP caching work?

### Answer
Servers send `Cache-Control` directives like `max-age` or `no-store`, and validators like `ETag` or `Last-Modified`. Clients reuse fresh responses and revalidate stale ones with `If-None-Match`, getting `304 Not Modified` if unchanged. CDNs and proxies follow the same headers.

## Question 016

### Question
What is a CDN?

### Answer
A content delivery network caches content on servers close to users, reducing latency and origin load. It serves static assets and can cache dynamic responses with proper headers. CDNs also absorb DDoS traffic and terminate TLS near users.

## Question 017

### Question
What is keep-alive in HTTP?

### Answer
Persistent connections allow multiple requests over the same TCP connection instead of opening a new one per request. HTTP/1.1 uses them by default. They save handshake round trips but idle connections consume server resources, so both sides set idle timeouts.

## Question 018

### Question
What is MTU, and what problems can it cause?

### Answer
The maximum transmission unit is the largest packet size a link carries, typically 1,500 bytes on Ethernet. Tunnels and VPNs reduce the effective MTU. If path MTU discovery fails because ICMP is blocked, large packets vanish while small ones work, causing hangs during TLS handshakes or large responses.

## Question 019

### Question
What is the difference between a timeout on connect and on read?

### Answer
A connect timeout limits how long to wait for the connection to be established; it fails fast when a host is unreachable. A read timeout limits waiting for data on an established connection, catching hung servers. Set both, plus an overall request deadline.

## Question 020

### Question
How do you troubleshoot "connection refused" versus "connection timed out"?

### Answer
"Refused" means the host responded with a TCP reset, usually because nothing listens on that port or a firewall actively rejects it. "Timed out" means no response, typically due to a dropping firewall, wrong IP, or routing problem. Check listening sockets with `ss -ltn` or `netstat`, then firewall rules.

## Question 021

### Question
What do `curl -v`, `nslookup`/`dig`, and `netstat`/`ss` help diagnose?

### Answer
`curl -v` shows connection, TLS, request, and response headers. `dig` or `nslookup` shows DNS answers and TTLs from specific resolvers. `ss` or `netstat` lists listening ports and connection states. Together they separate DNS, connectivity, TLS, and application problems.

## Question 022

### Question
What is a subnet mask, and how does a host decide to use the gateway?

### Answer
The mask identifies which bits of an address are the network part. If a destination is in the same subnet, the host sends directly using ARP; otherwise it sends the packet to the default gateway. Wrong masks cause some local hosts to be unreachable.

## Question 023

### Question
What is the difference between IPv4 and IPv6 beyond address size?

### Answer
IPv6 removes the need for NAT through its huge address space, uses neighbor discovery instead of ARP, supports stateless address autoconfiguration, and has a simplified header. Many networks run dual stack, and applications should handle both address families.

## Question 024

### Question
What is a VPN?

### Answer
A virtual private network creates an encrypted tunnel between a device or network and another network, making remote resources reachable as if local. Protocols include IPsec, WireGuard, and OpenVPN. Split tunneling sends only certain traffic through the tunnel.

## Question 025

### Question
What is gRPC, and how does it use HTTP/2?

### Answer
gRPC is an RPC framework using Protocol Buffers for contracts and serialization, running over HTTP/2 streams. It supports unary calls and client, server, and bidirectional streaming. Browsers need gRPC-Web through a proxy because they cannot control HTTP/2 framing directly.
