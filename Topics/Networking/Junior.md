# Networking Junior Interview Questions

Explain how data travels between machines, from addresses and ports to DNS and HTTP.

## Question 001

### Question
What are the layers of the TCP/IP model?

### Answer
Link (Ethernet, Wi-Fi), Internet (IP), Transport (TCP, UDP), and Application (HTTP, DNS, SMTP). Each layer uses the services of the one below. The seven-layer OSI model splits these further and is mainly used as a vocabulary, for example "layer 4 load balancer".

## Question 002

### Question
What is an IP address?

### Answer
A numeric identifier for a network interface used to route packets. IPv4 addresses are 32 bits, written like `192.168.1.10`; IPv6 addresses are 128 bits, written like `2001:db8::1`. A device can have several addresses, and addresses can change.

## Question 003

### Question
What are private IP addresses?

### Answer
Ranges reserved for internal networks and not routed on the public internet: `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. Home and office devices usually use them and reach the internet through NAT on a router.

## Question 004

### Question
What is NAT?

### Answer
Network Address Translation rewrites source addresses and ports so many private devices share one public IP. The router tracks connections to map replies back. It complicates incoming connections, which need port forwarding or NAT traversal techniques.

## Question 005

### Question
What does CIDR notation like `10.0.0.0/24` mean?

### Answer
The number after the slash is how many leading bits form the network prefix. A `/24` has 8 host bits, giving 256 addresses, `10.0.0.0` to `10.0.0.255`. Smaller prefixes mean larger networks: `/16` has 65,536 addresses.

## Question 006

### Question
What is a port?

### Answer
A 16-bit number identifying an application endpoint on a host, so one IP can serve many services. Well-known ports include 80 for HTTP, 443 for HTTPS, 22 for SSH, and 53 for DNS. A connection is identified by source IP, source port, destination IP, destination port, and protocol.

## Question 007

### Question
What is the difference between TCP and UDP?

### Answer
TCP is connection-oriented and provides reliable, ordered byte streams with retransmission, flow control, and congestion control. UDP sends independent datagrams without delivery or ordering guarantees but with less overhead. Web traffic historically uses TCP; DNS queries, games, and video calls often use UDP.

## Question 008

### Question
What is the TCP three-way handshake?

### Answer
The client sends SYN, the server replies SYN-ACK, and the client answers ACK. Both sides agree on initial sequence numbers and the connection is established. It adds one round trip before data can be sent, which is why connection reuse matters.

## Question 009

### Question
What is DNS?

### Answer
The Domain Name System translates names like `example.com` into IP addresses and other records. A resolver queries root, top-level domain, and authoritative servers, caching answers according to their TTL. Common records are A, AAAA, CNAME, MX, and TXT.

## Question 010

### Question
What is the difference between an A record and a CNAME record?

### Answer
An A record maps a name directly to an IPv4 address (AAAA for IPv6). A CNAME makes a name an alias for another name, which is then resolved. A CNAME cannot coexist with other records at the same name, so it is not allowed at a zone apex without provider-specific workarounds.

## Question 011

### Question
What happens when you type a URL into a browser?

### Answer
The browser parses the URL, resolves the host with DNS, opens a TCP connection (or QUIC for HTTP/3), performs a TLS handshake for HTTPS, sends an HTTP request, and receives the response. It then parses HTML and requests additional resources such as CSS, scripts, and images.

## Question 012

### Question
What is HTTP?

### Answer
The Hypertext Transfer Protocol is a request-response application protocol. A request has a method, path, headers, and optional body; a response has a status code, headers, and optional body. HTTP itself is stateless; cookies and tokens add session state.

## Question 013

### Question
What are common HTTP methods?

### Answer
`GET` reads a resource, `POST` creates or triggers processing, `PUT` replaces a resource, `PATCH` partially updates it, and `DELETE` removes it. `GET`, `PUT`, and `DELETE` are idempotent by definition; `POST` is not.

## Question 014

### Question
What do HTTP status code classes mean?

### Answer
1xx informational, 2xx success (200 OK, 201 Created, 204 No Content), 3xx redirection (301, 302, 304 Not Modified), 4xx client errors (400, 401, 403, 404, 429), and 5xx server errors (500, 502, 503, 504).

## Question 015

### Question
What is the difference between 401 and 403?

### Answer
401 Unauthorized means the request lacks valid authentication; the client should authenticate. 403 Forbidden means the client is authenticated or identified but not allowed to access the resource. Some APIs return 404 instead of 403 to avoid revealing that a resource exists.

## Question 016

### Question
What is HTTPS?

### Answer
HTTP over TLS. TLS encrypts traffic, protects it from tampering, and authenticates the server with a certificate issued by a trusted certificate authority. It prevents eavesdropping and modification on untrusted networks such as public Wi-Fi.

## Question 017

### Question
What is a MAC address?

### Answer
A hardware address identifying a network interface on a local link, such as `00:1A:2B:3C:4D:5E`. Switches use MAC addresses to forward frames within a LAN. Routers forward between networks using IP addresses, and ARP maps IPv4 addresses to MAC addresses.

## Question 018

### Question
What is the difference between a switch and a router?

### Answer
A switch forwards frames within one local network based on MAC addresses. A router forwards packets between different networks based on IP addresses and routing tables. Home routers usually combine router, switch, Wi-Fi access point, and NAT.

## Question 019

### Question
What is DHCP?

### Answer
The Dynamic Host Configuration Protocol automatically assigns devices an IP address, subnet mask, default gateway, and DNS servers when they join a network. Leases expire and are renewed. Without DHCP, each device needs manual configuration.

## Question 020

### Question
What is latency, and how does it differ from bandwidth?

### Answer
Latency is the time for data to travel from sender to receiver, often measured as round-trip time. Bandwidth is the maximum data rate. A satellite link can have high bandwidth but high latency; many small sequential requests suffer more from latency than from limited bandwidth.

## Question 021

### Question
What do `ping` and `traceroute` show?

### Answer
`ping` sends ICMP echo requests and reports reachability and round-trip time. `traceroute` (`tracert` on Windows) shows the routers along the path by increasing TTL values. Firewalls may block ICMP, so a failed ping does not always mean the host is down.

## Question 022

### Question
What is a firewall?

### Answer
A system that allows or blocks traffic based on rules such as addresses, ports, protocols, and connection state. Host firewalls protect a single machine; network firewalls protect segments. Default-deny rules that allow only needed traffic are safer.

## Question 023

### Question
What is a proxy server?

### Answer
An intermediary that forwards requests on behalf of clients. A forward proxy serves clients reaching the internet, for filtering or caching. A reverse proxy sits in front of servers and handles TLS termination, load balancing, and caching, like Nginx.

## Question 024

### Question
What is a load balancer?

### Answer
A component that distributes incoming requests across multiple servers to increase capacity and availability. It performs health checks and stops sending traffic to failed instances. Common algorithms are round robin, least connections, and hashing.

## Question 025

### Question
What is the localhost address?

### Answer
`127.0.0.1` in IPv4 and `::1` in IPv6, referring to the local machine through the loopback interface. Traffic never leaves the host. A server bound only to localhost cannot be reached from other machines or, often, from containers.
