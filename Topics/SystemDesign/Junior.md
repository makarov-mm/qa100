# System Design Junior Interview Questions

Learn the building blocks of web systems and how they work together to serve users.

## Question 001

### Question
What is system design?

### Answer
The process of defining the components of a system, how they interact, and how data flows between them to meet functional requirements and qualities such as scalability, availability, and latency. In interviews it means designing something like a URL shortener and explaining trade-offs.

## Question 002

### Question
What is the difference between functional and non-functional requirements?

### Answer
Functional requirements describe what the system does, such as "users can upload photos". Non-functional requirements describe how well it does it: latency, availability, throughput, durability, security, and cost. Non-functional requirements usually drive architecture choices.

## Question 003

### Question
What is the difference between vertical and horizontal scaling?

### Answer
Vertical scaling adds more CPU, memory, or disk to one machine; it is simple but limited and creates a single point of failure. Horizontal scaling adds more machines behind a load balancer; it scales further but requires stateless services or distributed data.

## Question 004

### Question
What does a typical three-tier web architecture look like?

### Answer
A presentation tier (browser or mobile app), an application tier (web servers running business logic), and a data tier (databases and storage). A load balancer distributes traffic to application servers. Each tier can be scaled independently.

## Question 005

### Question
Why should application servers be stateless?

### Answer
If servers keep no user-specific state between requests, any server can handle any request. This makes horizontal scaling, deployments, and failure recovery simple. Session data moves to a shared store such as Redis or into signed tokens.

## Question 006

### Question
What is a cache, and where can it be placed?

### Answer
A fast storage layer holding copies of frequently used data. Caches exist in the browser, CDN, reverse proxy, application memory, and dedicated services like Redis. Caching reduces latency and database load but introduces stale data.

## Question 007

### Question
What is a cache hit ratio?

### Answer
The fraction of requests served from the cache. A 95% hit ratio means only 5% of requests reach the backend. Small changes matter: going from 90% to 95% halves backend load.

## Question 008

### Question
What is a CDN used for in system design?

### Answer
Serving static assets such as images, scripts, and videos from edge servers near users. It reduces latency, offloads the origin, and absorbs traffic spikes. Assets should use versioned file names so they can be cached for a long time.

## Question 009

### Question
What is a message queue?

### Answer
A component that stores messages from producers until consumers process them, such as RabbitMQ, Azure Service Bus, or Amazon SQS. It decouples services, smooths traffic spikes, and lets slow work happen asynchronously, for example sending emails after registration.

## Question 010

### Question
What is availability, and what does "four nines" mean?

### Answer
Availability is the percentage of time a system works correctly. 99.99% ("four nines") allows about 52.6 minutes of downtime per year; 99.9% allows about 8.8 hours. Each additional nine costs significantly more redundancy and operational effort.

## Question 011

### Question
What is a single point of failure?

### Answer
A component whose failure stops the whole system, such as one database server or one load balancer. Remove it with redundancy: multiple instances, replicas, and failover. Also consider shared dependencies like DNS or a configuration service.

## Question 012

### Question
What is latency versus throughput in system design?

### Answer
Latency is the time to handle one request; throughput is how many requests the system handles per unit time. Batching can raise throughput while increasing latency. Report latency as percentiles, such as p50 and p99, not just averages.

## Question 013

### Question
What is database replication used for?

### Answer
Copying data from a primary database to replicas for read scaling and high availability. Reads go to replicas, writes go to the primary. If the primary fails, a replica can be promoted. Asynchronous replicas may return slightly old data.

## Question 014

### Question
What is sharding?

### Answer
Splitting data across multiple databases by a key, such as user ID, so each shard holds part of the data. It scales storage and write throughput beyond one machine. It complicates queries across shards and rebalancing when shards grow.

## Question 015

### Question
What is an API, and why do systems use them?

### Answer
An Application Programming Interface defines how clients interact with a service: endpoints, request and response formats, and errors. A clear API lets teams change implementations independently and lets many clients use the same backend. REST over HTTP with JSON is the most common style.

## Question 016

### Question
What is object storage, and when do you use it?

### Answer
Storage for unstructured files accessed by key over HTTP, such as Amazon S3 or Azure Blob Storage. It is cheap, durable, and scales almost without limit. Store images, videos, backups, and logs there, and keep only metadata and references in the database.

## Question 017

### Question
How do you estimate storage needs for a system?

### Answer
Multiply the number of items by item size and growth. If 1 million users upload 2 photos per day at 500 KB each, that is about 1 TB per day, or roughly 365 TB per year before replication. Back-of-the-envelope estimates guide component choices.

## Question 018

### Question
What is rate limiting?

### Answer
Restricting how many requests a client can make in a period, such as 100 per minute. It protects services from overload and abuse and ensures fair use. Exceeded limits typically return HTTP 429 with a `Retry-After` header.

## Question 019

### Question
What is the difference between synchronous and asynchronous communication between services?

### Answer
In synchronous communication, the caller waits for a response, as in an HTTP call. In asynchronous communication, the caller sends a message and continues, and the result arrives later, if at all. Asynchronous designs decouple availability but make flows harder to trace.

## Question 020

### Question
What is a reverse proxy?

### Answer
A server in front of application servers that receives client requests and forwards them. It handles TLS termination, compression, caching, routing, and load balancing. Nginx, HAProxy, Envoy, and YARP are common reverse proxies.

## Question 021

### Question
What is monitoring, and what should a basic system monitor?

### Answer
Collecting metrics, logs, and alerts about system health. Start with the four golden signals: latency, traffic, errors, and saturation. Alert on user-visible symptoms such as high error rates, not on every resource fluctuation.

## Question 022

### Question
What is a URL shortener, and what are its key components?

### Answer
A service that maps short codes to long URLs. Components include an API to create codes, a key-value store mapping code to URL, a code generator (counter with Base62 encoding or random strings with collision checks), and a redirect endpoint with heavy caching because reads far outnumber writes.

## Question 023

### Question
What is the difference between SQL and NoSQL in system design choices?

### Answer
Relational databases fit structured data with relationships and transactions, such as orders and payments. NoSQL stores fit specific needs: key-value for caching and sessions, document stores for flexible records, wide-column for huge write volumes. Start with SQL unless a requirement points elsewhere.

## Question 024

### Question
What is eventual consistency?

### Answer
After an update, replicas may temporarily return old values, but if no new updates occur, all replicas eventually converge. Social media like counts can be eventually consistent; bank balances usually cannot. Users may notice it as data appearing with a delay.

## Question 025

### Question
How should you approach a system design interview question?

### Answer
Clarify requirements and scale, estimate traffic and storage, sketch a high-level design, then dive into key components such as the data model, APIs, and scaling. Discuss bottlenecks, failure modes, and trade-offs. Communicate your reasoning throughout rather than presenting a final diagram.
