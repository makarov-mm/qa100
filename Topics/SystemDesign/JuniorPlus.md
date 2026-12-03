# System Design JuniorPlus Interview Questions

Design common features end to end and justify caching, data, and messaging choices with estimates.

## Question 001

### Question
How do you estimate requests per second from daily active users?

### Answer
Multiply daily users by actions per user and divide by 86,400 seconds, then apply a peak factor. 10 million users making 20 requests per day give about 2,300 requests per second on average; with a peak factor of 3, plan for about 7,000.

## Question 002

### Question
What caching strategies exist for reads and writes?

### Answer
Cache-aside: the application reads the cache, loads from the database on a miss, and fills the cache. Read-through: the cache loads data itself. Write-through: writes go to cache and database together. Write-behind: writes go to cache and are flushed later, risking loss. Cache-aside is the most common.

## Question 003

### Question
How do you invalidate cached data?

### Answer
Use TTLs for data that can be slightly stale, delete or update cache entries when the source changes, or include a version in the key so new data uses new keys. Invalidation across many caches is hard, so keep TTLs as a safety net even with explicit invalidation.

## Question 004

### Question
What is a cache stampede, and how do you prevent it?

### Answer
When a popular entry expires, many requests miss at once and hit the database simultaneously. Prevent it with request coalescing so one request recomputes, early probabilistic refresh, locks around recomputation, and jittered TTLs.

## Question 005

### Question
What are common cache eviction policies?

### Answer
LRU evicts the least recently used item, LFU the least frequently used, FIFO the oldest inserted, and TTL-based eviction removes expired items. Redis supports several policies, such as `allkeys-lru`. Choose by access pattern and test with real traffic.

## Question 006

### Question
How would you design a news feed at a basic level?

### Answer
Store posts and follow relationships. Fan-out on write pushes each new post ID into followers' feed lists, making reads fast but writes expensive for popular users. Fan-out on read assembles feeds when requested. Hybrid systems push for normal users and pull for celebrities.

## Question 007

### Question
How do you generate unique IDs in a distributed system?

### Answer
Options include UUIDs, which need no coordination but are large and unordered; database sequences, which are simple but centralized; and Snowflake-style IDs combining timestamp, machine ID, and sequence, which are roughly time-ordered 64-bit integers. UUIDv7 offers time ordering in standard UUID format.

## Question 008

### Question
What is consistent hashing used for in system design?

### Answer
Distributing keys across cache or storage nodes so adding or removing a node moves only a small fraction of keys. With `hash mod N`, changing `N` remaps almost everything and causes a cache miss storm. Virtual nodes even out the distribution.

## Question 009

### Question
How do you design an API for pagination?

### Answer
Offset pagination (`?page=5`) is simple but slow for deep pages and unstable when data changes. Cursor pagination returns an opaque token encoding the last seen key, giving stable, efficient paging. Include a limit with a maximum value.

## Question 010

### Question
What is idempotency, and why does it matter for APIs?

### Answer
An idempotent operation produces the same result when repeated. Clients retry after timeouts, so a payment API should accept an idempotency key and return the original result for duplicates instead of charging twice. Store keys with results for a defined period.

## Question 011

### Question
How do you choose between a queue and a publish-subscribe topic?

### Answer
A queue delivers each message to one consumer among competitors, suiting work distribution. Pub-sub delivers each message to every subscriber, suiting events that several services react to. Kafka topics with consumer groups support both patterns.

## Question 012

### Question
What are delivery guarantees in messaging systems?

### Answer
At-most-once may lose messages but never duplicates them. At-least-once never loses them but may duplicate. Exactly-once processing requires idempotent consumers or transactional coordination. Most systems use at-least-once with idempotent consumers.

## Question 013

### Question
What is a dead-letter queue?

### Answer
A queue where messages go after failing processing a configured number of times. It prevents poison messages from blocking or endlessly retrying. Monitor it, inspect failures, and provide tools to replay fixed messages.

## Question 014

### Question
How would you design a rate limiter service?

### Answer
Use a token bucket or sliding window counter per client key stored in a fast shared store like Redis with atomic operations or Lua scripts. Place it at the API gateway. Decide whether to fail open or closed if the store is unavailable, and return rate limit headers.

## Question 015

### Question
How do you design file uploads for large files?

### Answer
Let clients upload directly to object storage using pre-signed URLs, with multipart or resumable uploads for large files. The backend stores metadata and processes files asynchronously after an upload event, for example generating thumbnails. This keeps large transfers off application servers.

## Question 016

### Question
What is the difference between push and pull models for notifications?

### Answer
Push sends updates to clients when they occur, using WebSockets, server-sent events, or mobile push services. Pull has clients poll periodically, which is simpler but wasteful and delayed. Long polling is a middle ground. Push needs connection management at scale.

## Question 017

### Question
What is a write-heavy versus read-heavy system, and how does it change design?

### Answer
Read-heavy systems, like content sites, benefit from caching, replicas, and denormalized views. Write-heavy systems, like logging or IoT ingestion, need append-optimized storage, partitioning, batching, and queues to absorb bursts. Identify the read/write ratio early.

## Question 018

### Question
How do you handle database connection limits when scaling application servers?

### Answer
Each server's connection pool multiplies by the number of instances, which can exceed the database's connection limit. Use smaller pools, a connection pooler like PgBouncer, or read replicas. Autoscaling application servers must account for database capacity.

## Question 019

### Question
How would you design a basic search feature?

### Answer
Use a search engine such as Elasticsearch or OpenSearch with an inverted index, fed from the primary database through events or CDC. The database remains the source of truth. Handle indexing delay and provide a reindexing process for schema changes.

## Question 020

### Question
What is a heartbeat, and how is it used?

### Answer
A periodic signal from a component proving it is alive. Load balancers, cluster managers, and leader election use missed heartbeats to detect failures. Timeouts must balance fast detection against false positives from temporary delays.

## Question 021

### Question
What is data partitioning by range versus by hash?

### Answer
Range partitioning keeps keys in order, which enables efficient range scans but creates hot spots when new keys, like timestamps, all land in one partition. Hash partitioning spreads load evenly but makes range queries scatter across partitions.

## Question 022

### Question
How do you design for graceful degradation?

### Answer
Identify non-critical features and let them fail without breaking core functions. If the recommendation service is down, show popular items or nothing instead of failing the product page. Use timeouts, fallbacks, and feature flags to disable expensive features under load.

## Question 023

### Question
How do you keep a cache consistent with a database on writes?

### Answer
The common approach updates the database first, then deletes the cache entry so the next read reloads fresh data. Updating the cache directly risks race conditions where an older value overwrites a newer one. Short TTLs limit the damage of missed invalidations.

## Question 024

### Question
What is a hot key, and how do you handle it?

### Answer
One key receiving a disproportionate share of traffic, such as a viral post, overloading one cache node or shard. Mitigate with local in-process caches, replicating the key under several suffixes, or request coalescing.

## Question 025

### Question
How would you design a simple chat system?

### Answer
Clients keep WebSocket connections to gateway servers. Messages are persisted in a store partitioned by conversation and delivered to online recipients through a pub-sub layer that knows which gateway each user is connected to. Offline users receive push notifications and fetch history on reconnect.
