# Algorithms Senior Interview Questions

Select and defend algorithms in production systems: scale, adversarial input, approximation, parallelism, and verification.

## Question 001

### Question
How do you decide whether an algorithmic optimization is worth doing?

### Answer
Profile first and confirm the code is on the critical path with realistic inputs. Estimate the gain against complexity, maintenance risk, and correctness risk. A 10x faster routine that consumes 2% of the request time is not worth a fragile rewrite; a quadratic loop that grows with customer data usually is.

## Question 002

### Question
What is an algorithmic complexity attack, and how do you defend against it?

### Answer
An attacker supplies inputs that trigger worst-case behavior, such as hash collisions that turn a hash table into `O(n)` lists, or regular expressions with catastrophic backtracking. Defenses include keyed hashes like SipHash, linear-time regex engines, input size limits, timeouts, and balanced-tree fallbacks in hash buckets.

## Question 003

### Question
When would you choose a probabilistic data structure, and what do you trade?

### Answer
When exact answers need too much memory or communication. A Bloom filter answers set membership with false positives but no false negatives; HyperLogLog estimates distinct counts with about 1–2% error in kilobytes; Count-Min Sketch overestimates frequencies. You trade exactness for fixed memory and mergeability across shards.

## Question 004

### Question
How does consistent hashing work, and what problem does it solve?

### Answer
Nodes and keys map onto a hash ring, and each key belongs to the next node clockwise. Adding or removing a node moves only about `1/n` of the keys instead of remapping almost all of them as `hash mod n` does. Virtual nodes smooth the load; rendezvous hashing is an alternative with similar properties.

## Question 005

### Question
How would you rank pages or influence in a large graph?

### Answer
PageRank models a random surfer with a damping factor around 0.85 and computes the stationary distribution by power iteration. Each iteration is a sparse matrix-vector product, `O(E)`, and dozens of iterations usually converge. At scale it runs in frameworks like Pregel or Spark with careful handling of dangling nodes.

## Question 006

### Question
How do you parallelize a reduction or a prefix sum?

### Answer
Associative operations allow tree-shaped reductions in `O(log n)` depth with `O(n)` work. Parallel prefix sum (scan) uses up-sweep and down-sweep phases, as in Blelloch's algorithm. Floating-point addition is not associative, so parallel results can differ in the last bits from sequential ones.

## Question 007

### Question
What are work and span in parallel algorithm analysis?

### Answer
Work `T1` is total operations; span `T∞` is the longest dependency chain. Parallelism is `T1/T∞`, and a greedy scheduler achieves about `T1/p + T∞` on `p` processors. A parallel merge sort with a sequential merge has span `O(n)`, so parallelizing the merge is required for good speedup.

## Question 008

### Question
How does the cache-oblivious approach differ from cache-aware tuning?

### Answer
Cache-aware algorithms use explicit block sizes, such as tiled matrix multiplication with tiles fitted to L1 or L2. Cache-oblivious algorithms use recursive divide and conquer that is efficient at every level of the memory hierarchy without knowing sizes. In practice tuned libraries often combine both.

## Question 009

### Question
How would you compute similarity between millions of documents without comparing all pairs?

### Answer
Use locality-sensitive hashing. MinHash signatures estimate Jaccard similarity, and banding groups signatures so similar documents collide in some bucket with high probability. Candidate pairs are then verified exactly. For dense embeddings, approximate nearest-neighbor indexes such as HNSW or IVF serve a similar purpose.

## Question 010

### Question
How do approximate nearest neighbor indexes trade accuracy and latency?

### Answer
HNSW builds a layered proximity graph; parameters like `efSearch` raise recall at higher latency. IVF partitions vectors into clusters and probes `nprobe` of them, often with product quantization to compress vectors. Measure recall@k against exact search on representative queries, not just average latency.

## Question 011

### Question
What is an online algorithm, and how is it evaluated?

### Answer
An online algorithm makes decisions without knowing future input, such as cache eviction or ski rental. It is evaluated by its competitive ratio against an optimal offline algorithm. LRU is `k`-competitive for a cache of size `k`; no deterministic paging algorithm does better in the worst case.

## Question 012

### Question
How would you choose a cache eviction policy?

### Answer
Analyze the access pattern. LRU handles recency but is polluted by large scans; LFU favors stable hot keys but adapts slowly. Policies such as ARC, 2Q, and W-TinyLFU combine recency and frequency. Replay a production trace and compare hit rates before changing the policy.

## Question 013

### Question
How would you schedule jobs to minimize missed deadlines?

### Answer
For a single machine, earliest-deadline-first is optimal for feasibility, and Moore–Hodgson minimizes the number of late unit jobs. Many real scheduling problems with machines, resources, and dependencies are NP-hard. Use priority heuristics, list scheduling, or constraint solvers, and measure tail latency.

## Question 014

### Question
When would you use an integer linear programming or SAT solver instead of a handwritten algorithm?

### Answer
When the problem has many interacting constraints and changing business rules, such as rostering or resource allocation. Solvers handle large instances well in practice despite exponential worst cases. Set time limits, accept the best feasible solution, and monitor the optimality gap.

## Question 015

### Question
How do you verify that an optimized algorithm still matches the reference?

### Answer
Keep a simple reference implementation and compare outputs with property-based or differential tests over random and edge-case inputs. Check invariants such as sortedness and permutation equality. For numeric code, compare within documented tolerances and test ill-conditioned inputs.

## Question 016

### Question
How do you handle a graph too large for one machine's memory?

### Answer
Compress it, for example with CSR adjacency arrays and delta-encoded IDs, or process it out of core with streaming passes. Otherwise partition it across machines while minimizing edge cuts, and use vertex-centric frameworks. Communication across partitions usually dominates, so choose algorithms with few synchronous rounds.

## Question 017

### Question
How do you design a rate limiter algorithmically?

### Answer
Token bucket refills tokens at a fixed rate up to a burst capacity. Leaky bucket smooths output at a constant rate. A sliding-window counter approximates a sliding log with less memory. In a distributed system, use a shared store with atomic operations or accept approximate local limits.

## Question 018

### Question
What makes an algorithm numerically stable?

### Answer
Small input or rounding errors produce only small output errors. Solving linear systems by explicit matrix inversion is less stable than LU with partial pivoting, and least squares via normal equations squares the condition number compared with QR. Report the condition number when results look suspicious.

## Question 019

### Question
How would you detect anomalies in a high-volume metric stream?

### Answer
Use streaming estimates such as exponentially weighted moving averages and variances, robust statistics like the median absolute deviation, or seasonal decomposition. Each update should be `O(1)` per point. Tune thresholds against labeled incidents and account for seasonality to avoid alert fatigue.

## Question 020

### Question
What are the trade-offs between exact and approximate distinct counting across shards?

### Answer
Exact counting requires shipping or merging full sets, costing memory and network proportional to cardinality. HyperLogLog sketches merge by taking register-wise maxima and stay fixed in size. If billing or legal reporting depends on the number, approximation may be unacceptable.

## Question 021

### Question
How do you choose a diff algorithm for text or structured data?

### Answer
Myers' algorithm finds a shortest edit script in `O((n + m) D)`, fast when differences `D` are small. Patience diff anchors on unique lines and often aligns code better for humans. For trees such as JSON or ASTs, use tree diff algorithms or domain-specific keys rather than line diffs.

## Question 022

### Question
How would you explain the choice of a merge strategy in a collaborative editor?

### Answer
Operational transformation rewrites concurrent operations against each other and usually relies on a central server. CRDTs such as RGA or Yjs-style sequences converge without coordination by attaching unique identifiers to elements. CRDTs simplify offline editing but add metadata overhead that needs compaction.

## Question 023

### Question
How do you protect a search or ranking algorithm from feedback loops?

### Answer
Users click what is shown, so training on clicks reinforces existing rankings. Use exploration such as randomized interleaving or bandits, correct for position bias with inverse propensity weighting, and evaluate on holdout traffic. Monitor diversity and long-tail exposure as well as clicks.

## Question 024

### Question
How would you approach an interview problem you have never seen?

### Answer
Clarify input sizes, constraints, and edge cases, then state a brute-force solution and its complexity. Look for structure: sorting, hashing, monotonic properties, graph modeling, or overlapping subproblems. Improve step by step, explain trade-offs, and test the final code on small and boundary cases aloud.

## Question 025

### Question
What would you document when introducing a non-obvious algorithm into a codebase?

### Answer
Its purpose, invariants, complexity, input assumptions, and failure modes, plus a reference to the paper or source. Include benchmarks justifying the choice and tests covering edge cases. Future maintainers should be able to replace it without reverse-engineering why it exists.
