# Data Structures Senior Interview Questions

Design and justify structures for large-scale, concurrent, and persistent systems, and evaluate them with evidence.

## Question 001

### Question
How do you choose a data structure for a new performance-critical component?

### Answer
Enumerate operations with their frequencies, data size, latency targets, and concurrency. Map them to candidate structures, then prototype and benchmark with production-like distributions. Consider memory footprint, allocation behavior, and how the structure fails under skew, not just average complexity.

## Question 002

### Question
What are read, write, and space amplification, and why do they matter for storage engines?

### Answer
Read amplification is how much data is read per logical read, write amplification is bytes written to storage per byte written by the user, and space amplification is stored size over live data size. You cannot minimize all three at once; B-trees, leveled LSM, and tiered LSM choose different points. SSD endurance makes write amplification a cost.

## Question 003

### Question
How would you design an in-memory index for billions of keys?

### Answer
Minimize per-key overhead: avoid object-per-entry designs, use compact open-addressing tables or sorted arrays with succinct encodings, and store keys as fixed-width integers or offsets into an arena. Shard by key hash to parallelize and limit rehash pauses. Estimate bytes per key before choosing the design.

## Question 004

### Question
How do you avoid long pauses when a huge hash table resizes?

### Answer
Use incremental rehashing: keep old and new tables and move a few buckets on each operation, as Redis does, so lookups check both during migration. Alternatively shard into many smaller tables that resize independently, or use extendible or linear hashing that splits one bucket at a time.

## Question 005

### Question
What are the trade-offs of lock-free data structures compared with fine-grained locking?

### Answer
Lock-free structures avoid blocking and priority inversion and can scale under contention, but they are hard to prove correct, need safe memory reclamation, and can suffer from CAS retry storms. Fine-grained locks are simpler and often equally fast. Choose lock-free only after contention is measured.

## Question 006

### Question
How do hazard pointers and epoch-based reclamation differ?

### Answer
Hazard pointers let each thread publish pointers it is about to use, and memory is freed only when no hazard references it; this bounds unreclaimed memory but adds per-access cost. Epoch-based reclamation frees memory after all threads have passed a grace period; it is cheaper per access but a stalled thread can block reclamation indefinitely.

## Question 007

### Question
How do CRDTs work as data structures?

### Answer
Conflict-free replicated data types define states or operations that merge commutatively, associatively, and idempotently, so replicas converge without coordination. Examples are G-Counters, OR-Sets, and sequence CRDTs for collaborative text. Costs include metadata growth, tombstones, and the need for garbage collection protocols.

## Question 008

### Question
What is a Merkle tree, and where is it used?

### Answer
A tree where each leaf holds a hash of a data block and each internal node holds the hash of its children. Comparing roots detects any difference, and descending only into mismatched subtrees locates it in `O(log n)` hashes. Git, Cassandra anti-entropy repair, certificate transparency, and blockchains use it.

## Question 009

### Question
How would you index geospatial data for nearby-place queries at scale?

### Answer
Use a spatial index such as an R-tree, or map coordinates to cells with geohash, S2, or H3 and index cell IDs in an ordinary B-tree or key-value store. A query covers the search region with cells, fetches candidates, and filters by exact distance. Cell size trades candidate count against index size.

## Question 010

### Question
What are succinct data structures?

### Answer
Structures that use space close to the information-theoretic minimum while still supporting fast queries. Rank and select over bit vectors are building blocks for compressed tries, wavelet trees, and FM-indexes used in genome search. They trade some constant-factor speed for large memory savings.

## Question 011

### Question
How do you evaluate a custom data structure against a library one?

### Answer
Write microbenchmarks with realistic key distributions, sizes, and operation mixes, warm up and pin CPU frequency, and report percentiles rather than means. Then run an end-to-end benchmark, because microbenchmark wins can vanish under cache pressure from the rest of the system. Include memory and maintenance cost in the decision.

## Question 012

### Question
What problems arise when a data structure is shared between processes?

### Answer
Pointers are not valid across address spaces, so use offsets into a shared region. Synchronization needs process-shared primitives, and crash safety becomes an issue if a process dies holding a lock. Versioned layouts are needed so that different binary versions can read the same memory.

## Question 013

### Question
How do you make an on-disk structure crash-consistent?

### Answer
Use write-ahead logging, copy-on-write pages with an atomic root pointer switch, or shadow paging. Order writes with `fsync` or barriers, and checksum pages to detect torn writes. Test by injecting crashes at every write point and verifying recovery.

## Question 014

### Question
What is the role of Bloom filters in LSM-based databases, and how are they tuned?

### Answer
Each sorted file carries a Bloom filter so point lookups skip files that cannot contain the key. About 10 bits per key gives roughly a 1% false-positive rate. Range queries cannot use ordinary Bloom filters, so systems add prefix filters or range filters for those.

## Question 015

### Question
How would you design an LRU cache for a highly concurrent service?

### Answer
A global linked list protected by one lock becomes a bottleneck. Shard the cache by key, use approximate recency such as CLOCK or sampled eviction, or buffer access events and apply them asynchronously as Caffeine does. Admission policies like TinyLFU also prevent one-time keys from evicting hot entries.

## Question 016

### Question
How do columnar formats such as Parquet structure data?

### Answer
Data is split into row groups, and within each group stored column by column with per-page encodings such as dictionary, run-length, and bit-packing, plus min/max statistics. Queries read only needed columns and skip row groups using statistics. Small files or poor sort order reduce these benefits.

## Question 017

### Question
How do you handle versioned data for snapshot reads?

### Answer
Multi-version structures keep several versions per key tagged with timestamps or transaction IDs, and readers choose the latest version not newer than their snapshot. Garbage collection removes versions no active snapshot can see. Long-running readers prevent cleanup and cause bloat.

## Question 018

### Question
What is the difference between a probabilistic skip list and a deterministic balanced tree in concurrent settings?

### Answer
Skip lists can insert and delete with localized CAS operations on a few links, making lock-free implementations practical, as in Java's `ConcurrentSkipListMap`. Balanced trees need rotations touching several nodes, which are harder to make lock-free. Trees usually have better cache locality in single-threaded use.

## Question 019

### Question
How would you store and query a graph with billions of edges?

### Answer
Partition by vertex using hash or community-aware partitioning, store adjacency in compressed sorted lists, and keep high-degree vertices split across partitions. Precompute indexes for common traversals. For deep traversals, batch frontier expansion to reduce network round trips.

## Question 020

### Question
How do you migrate a persisted data structure format without downtime?

### Answer
Version the format, make readers accept old and new versions, then deploy writers that produce the new version. Migrate data lazily on access or with a background job, and remove old-format support after verification. Keep a rollback path until no old-version writer remains.

## Question 021

### Question
What is false sharing, and how does it affect data structure design?

### Answer
Two threads write different variables on the same cache line, forcing the line to bounce between cores. Per-thread counters in an array can therefore scale worse than expected. Pad or align hot per-thread fields to cache-line size, typically 64 bytes, or use striped counters like `LongAdder`.

## Question 022

### Question
How would you design a priority queue for timers with millions of entries?

### Answer
A binary heap gives `O(log n)` operations but scatters memory. Hierarchical timing wheels bucket timers by expiry time, giving `O(1)` insert and cancel with coarse precision, as in the Linux kernel and Netty. Choose based on the required precision and cancellation rate.

## Question 023

### Question
When should a data structure expose iteration guarantees such as snapshot or weakly consistent iteration?

### Answer
Callers need to know whether concurrent modifications throw, are visible, or are ignored. Snapshot iteration is predictable but costs a copy or versioning. Weakly consistent iteration is cheap but may miss or include concurrent changes. Document the guarantee in the API contract.

## Question 024

### Question
How do you reason about memory overhead per element in managed runtimes?

### Answer
Each object in .NET or Java carries a header and alignment, about 16 bytes or more on 64-bit, plus references. A `Dictionary<int, int>` entry costs far more than 8 bytes. Use memory profilers, consider structs or primitive collections, and measure retained size, not just allocated size.

## Question 025

### Question
What would you review in a design that introduces a new shared data structure?

### Answer
Its invariants, complexity under expected and adversarial load, concurrency model, memory bounds, persistence and versioning, failure and recovery behavior, and observability metrics. Ask for benchmarks against simpler alternatives and an ownership plan for long-term maintenance.
