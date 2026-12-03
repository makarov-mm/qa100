# Data Structures Middle Interview Questions

Reason about memory layout, concurrency, and specialized structures used in libraries, databases, and engines.

## Question 001

### Question
Why does memory layout often matter more than asymptotic complexity?

### Answer
A cache miss to main memory costs on the order of 100 ns, while an L1 hit costs about 1 ns. Arrays prefetch well; pointer-based structures cause a miss per node. A linear scan over 1,000 contiguous integers can beat a balanced tree lookup, so measure with realistic sizes.

## Question 002

### Question
What is the difference between array of structures and structure of arrays?

### Answer
AoS stores each record's fields together, which suits accessing whole records. SoA stores each field in its own array, so a loop over one field reads only that data and vectorizes well. Game engines and columnar databases favor SoA for bulk processing.

## Question 003

### Question
How do modern hash tables such as Swiss tables achieve high performance?

### Answer
They use open addressing with a separate array of one-byte control tags holding part of each hash. SIMD instructions compare 16 tags at once to find candidates before touching the full keys. This keeps probes within cache lines and allows high load factors.

## Question 004

### Question
What is Robin Hood hashing?

### Answer
An open addressing scheme where, on insert, an element that has probed farther from its ideal slot displaces one that is closer to its own. This lowers the variance of probe lengths and allows early termination of unsuccessful lookups. Deletion often uses backward shifting instead of tombstones.

## Question 005

### Question
How does a concurrent hash map avoid a single global lock?

### Answer
Implementations use lock striping (one lock per segment), per-bucket locks or CAS on bucket heads, and lock-free reads. Java's `ConcurrentHashMap` uses CAS for empty bins and synchronizes on the bin's first node otherwise. Resizing is cooperative so threads help migrate buckets.

## Question 006

### Question
What is the ABA problem in lock-free structures?

### Answer
A thread reads value A, another thread changes it to B and back to A, and the first thread's compare-and-swap succeeds although the structure changed. In a lock-free stack this can corrupt links when a node is freed and reused. Solutions include tagged pointers, hazard pointers, and epoch-based reclamation.

## Question 007

### Question
How does a log-structured merge tree work?

### Answer
Writes go to an in-memory sorted table and a write-ahead log, then are flushed as immutable sorted files. Background compaction merges files to remove obsolete versions. LSM trees give high write throughput at the cost of read amplification, mitigated by Bloom filters and caching, as in RocksDB and Cassandra.

## Question 008

### Question
How do B+ trees and LSM trees compare for workloads?

### Answer
B+ trees update pages in place and offer predictable reads, suiting read-heavy OLTP. LSM trees turn random writes into sequential writes and compress well, suiting write-heavy workloads. LSM trees have more variable read latency and compaction can cause I/O spikes.

## Question 009

### Question
What is a rope, and why do text editors use similar structures?

### Answer
A rope is a balanced tree whose leaves hold string fragments, making insertion and deletion in a large text `O(log n)` instead of copying. Editors also use gap buffers, which are fast for edits near the cursor, or piece tables, which reference original and added buffers and support undo naturally.

## Question 010

### Question
What is a Fenwick tree?

### Answer
A binary indexed tree stores partial sums so that prefix sums and point updates both take `O(log n)` using bit tricks on indices (`i & -i`). It uses `n + 1` integers, less than a segment tree, but supports only operations with inverses, such as sums.

## Question 011

### Question
What are quadtrees, octrees, and k-d trees used for?

### Answer
They partition space for spatial queries. Quadtrees and octrees subdivide 2D or 3D regions recursively, suiting collision detection and level-of-detail. K-d trees split along alternating axes and support nearest-neighbor search in low dimensions; above about 10–20 dimensions their benefit fades.

## Question 012

### Question
What is a bounding volume hierarchy?

### Answer
A tree of bounding boxes over geometric primitives, used in ray tracing and physics engines. A ray test skips any subtree whose box it misses, reducing intersection tests from `O(n)` to roughly `O(log n)`. Construction quality, for example using the surface area heuristic, strongly affects query speed.

## Question 013

### Question
What is a suffix array, and what does it enable?

### Answer
A sorted array of all suffix start positions of a string. With an LCP array it supports substring search in `O(m log n)`, counting occurrences, and finding the longest repeated substring. It is far more memory-efficient than a suffix tree and can be built in `O(n log n)` or `O(n)`.

## Question 014

### Question
How does a hash table defend against hash flooding?

### Answer
Use a keyed hash function such as SipHash with a per-process random seed so attackers cannot precompute colliding keys. Some implementations, like Java's `HashMap`, also convert long chains into balanced trees, bounding the worst case to `O(log n)`.

## Question 015

### Question
What is a persistent vector, and how does it support efficient updates?

### Answer
Implementations such as Clojure's vector use a wide tree with branching factor 32. Updating one element copies only the path from root to leaf, about `log32 n` nodes, and shares the rest. Lookups are effectively constant for practical sizes.

## Question 016

### Question
What is a HyperLogLog sketch?

### Answer
It estimates the number of distinct elements by hashing each item and recording, per register, the maximum number of leading zeros observed. With 16,384 registers of 6 bits, about 12 KB, the standard error is around 0.8%. Sketches merge by taking the maximum per register.

## Question 017

### Question
What is a Count-Min Sketch?

### Answer
A 2D array of counters with one hash function per row. Increments update one counter per row, and a query returns the minimum across rows. It never underestimates and overestimates by a bounded amount with high probability, which suits finding heavy hitters in streams.

## Question 018

### Question
How do generational indexes or slot maps avoid dangling references?

### Answer
Objects live in a dense array; handles store an index plus a generation counter. Freeing a slot increments its generation, so stale handles fail validation instead of reading a new object. Entity-component systems use slot maps for stable, cache-friendly references.

## Question 019

### Question
What is a memory pool, and when do you use it?

### Answer
A preallocated block divided into fixed-size slots with a free list. Allocation and deallocation are `O(1)` without general allocator overhead or fragmentation. Use it for many short-lived objects of the same size, such as network packets or particles.

## Question 020

### Question
What is a radix tree, and how does it differ from a trie?

### Answer
A radix tree compresses chains of single-child trie nodes into edges labeled with strings. It uses less memory and fewer node visits. Routers use radix trees for longest prefix matching of IP addresses, and Linux uses them for page cache indexing.

## Question 021

### Question
When would you use a monotonic stack or queue?

### Answer
When you need the next greater element or the sliding-window maximum. A monotonic stack keeps elements in decreasing order and pops smaller ones when a larger element arrives, giving `O(n)` for all next-greater queries. A monotonic deque gives the window maximum in amortized `O(1)` per step.

## Question 022

### Question
What is copy-on-write, and where is it used in data structures?

### Answer
Data is shared until someone modifies it, and only then is a private copy made. Swift arrays, `fork()` memory pages, and `CopyOnWriteArrayList` use it. It favors read-mostly workloads; frequent writes to a large shared structure become expensive.

## Question 023

### Question
How do inverted indexes power full-text search?

### Answer
They map each term to a postings list of documents containing it, often with positions and frequencies. Queries intersect or union sorted postings lists. Compression such as delta encoding with variable-byte or bit-packing keeps them small, and skip pointers speed up intersection.

## Question 024

### Question
What are the trade-offs between adjacency lists and compressed sparse row for graphs?

### Answer
Adjacency lists of dynamic arrays allow cheap edge insertion. CSR stores all edges in one array with offsets per vertex, giving minimal memory and fast sequential traversal, but inserting edges requires rebuilding. Static analytics favor CSR; frequently changing graphs favor lists.

## Question 025

### Question
How would you design a structure for time-series data with fast range queries?

### Answer
Partition data by time into chunks, keep each chunk sorted and compressed, for example with delta-of-delta timestamps and XOR-encoded floats as in Gorilla. A small index maps time ranges to chunks. Precomputed downsampled aggregates serve long-range dashboards cheaply.
