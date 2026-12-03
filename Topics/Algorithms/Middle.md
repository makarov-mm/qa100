# Algorithms Middle Interview Questions

Compare algorithms under real constraints: memory hierarchy, numeric limits, input shape, and harder graph and string problems.

## Question 001

### Question
Why can an `O(n log n)` algorithm beat an `O(n)` one in practice?

### Answer
Asymptotic notation hides constants, memory access patterns, and branch behavior. A linear-time algorithm over a linked structure can incur a cache miss per element, while a sort over a contiguous array streams through memory. For realistic `n`, `log n` is often below 30, so constants dominate. Measure with representative data.

## Question 002

### Question
How do library sorts such as introsort and Timsort work?

### Answer
Introsort starts with quicksort, switches to heapsort if recursion depth exceeds about `2 log n` to guarantee `O(n log n)`, and uses insertion sort for small partitions. Timsort, used by Python and for Java objects, finds existing runs, extends short ones with insertion sort, and merges them stably, so nearly sorted data is fast.

## Question 003

### Question
When does the Bellman-Ford algorithm apply instead of Dijkstra?

### Answer
Bellman-Ford handles negative edge weights by relaxing all edges `V - 1` times, in `O(VE)`. A further relaxation that still improves a distance proves a negative cycle reachable from the source. Use it for currency arbitrage detection or as a step in Johnson's all-pairs algorithm.

## Question 004

### Question
What is A* search, and when is it optimal?

### Answer
A* orders vertices by `g(n) + h(n)`, the known cost plus a heuristic estimate to the goal. With an admissible heuristic (never overestimating), it returns an optimal path; with a consistent heuristic, it never needs to reopen settled vertices. On a grid, Manhattan distance is admissible for four-direction movement.

## Question 005

### Question
How would you find strongly connected components?

### Answer
Tarjan's algorithm uses one DFS with discovery indices and low-link values, popping a component off a stack when a vertex's low-link equals its index. Kosaraju's algorithm runs DFS on the graph, then on the reversed graph in decreasing finish order. Both are `O(V + E)`.

## Question 006

### Question
How does the Floyd–Warshall algorithm work?

### Answer
It computes all-pairs shortest paths by allowing intermediate vertices `0..k` one at a time: `d[i][j] = min(d[i][j], d[i][k] + d[k][j])`. It is `O(V^3)` time and `O(V^2)` space, simple and suitable for dense graphs of a few hundred vertices. A negative `d[i][i]` indicates a negative cycle.

## Question 007

### Question
How does the KMP string search algorithm avoid rescanning text?

### Answer
It precomputes, for each pattern prefix, the length of the longest proper prefix that is also a suffix. On a mismatch it shifts the pattern using that table instead of moving back in the text. Search is `O(n + m)` in the worst case, unlike the naive `O(nm)`.

## Question 008

### Question
What is the Rabin–Karp algorithm, and where does it fail?

### Answer
It compares rolling hashes of text windows with the pattern hash and verifies candidates character by character. Expected time is `O(n + m)`, and it extends naturally to many patterns of the same length. Adversarial inputs can force many collisions, so use a random base or modulus when inputs are untrusted.

## Question 009

### Question
How do you find the longest increasing subsequence in `O(n log n)`?

### Answer
Maintain `tails[k]`, the smallest possible tail of an increasing subsequence of length `k + 1`. For each element, binary-search the first tail greater than or equal to it and replace it, or append if none exists. The length of `tails` is the answer; storing parent indices reconstructs a subsequence.

## Question 010

### Question
How do you solve the 0/1 knapsack problem, and why is it called pseudo-polynomial?

### Answer
`dp[w]` holds the best value with capacity `w`; for each item iterate `w` downward so each item is used once. The time is `O(n W)`, polynomial in the numeric value `W` but exponential in the number of bits used to write `W`. With huge capacities use branch and bound, meet-in-the-middle, or approximation.

## Question 011

### Question
What are P, NP, and NP-complete problems in practical terms?

### Answer
P problems are solvable in polynomial time; NP problems have solutions verifiable in polynomial time. NP-complete problems, such as SAT and the decision version of the travelling salesman problem, are the hardest in NP. Recognizing one tells you to look for heuristics, approximations, special structure, or solvers rather than an exact fast algorithm.

## Question 012

### Question
What is an approximation algorithm? Give an example.

### Answer
It runs in polynomial time and guarantees a solution within a known factor of optimal. Taking both endpoints of every edge in a maximal matching gives a vertex cover at most twice the minimum. For metric TSP, Christofides guarantees at most 1.5 times optimal.

## Question 013

### Question
How do randomized algorithms differ: Las Vegas versus Monte Carlo?

### Answer
A Las Vegas algorithm always returns a correct result but its running time is random, like randomized quicksort. A Monte Carlo algorithm has bounded running time but may err with bounded probability, like Miller–Rabin primality testing. Repeating a Monte Carlo test reduces the error probability exponentially.

## Question 014

### Question
How do you sample `k` items uniformly from a stream of unknown length?

### Answer
Use reservoir sampling. Keep the first `k` items, then for the `i`-th item (1-based, `i > k`) choose a random integer in `[1, i]` and replace a reservoir slot if it is at most `k`. Each item ends up in the sample with probability `k/n` while using `O(k)` memory.

## Question 015

### Question
How do you shuffle an array fairly?

### Answer
Use Fisher–Yates: for `i` from `n - 1` down to 1, swap `a[i]` with `a[j]` where `j` is uniform in `[0, i]`. Every permutation has probability `1/n!`. Choosing `j` from the whole array each time, or sorting by a random comparator, produces biased results.

## Question 016

### Question
How would you sort data that does not fit in memory?

### Answer
Use external merge sort: read chunks that fit in memory, sort them, write sorted runs to disk, then perform a `k`-way merge with a heap and buffered I/O. Large sequential reads matter more than comparison count. With enough memory for many buffers, one merge pass is often sufficient.

## Question 017

### Question
Why does integer overflow matter in algorithm implementations?

### Answer
Fixed-width arithmetic wraps or is undefined depending on the language. Summing large values, computing midpoints, or multiplying in hashing can overflow silently. Use wider types, checked arithmetic, or modular arithmetic deliberately, and test values near the limits.

## Question 018

### Question
Why is comparing floating-point results with `==` risky in algorithms?

### Answer
Floating-point values are rounded, and operation order changes results: `0.1 + 0.2 != 0.3` in IEEE double. Geometry predicates and convergence checks need tolerances chosen relative to magnitude, or exact arithmetic for robust predicates. Summing many values benefits from pairwise or Kahan summation.

## Question 019

### Question
How does a segment tree support range queries with updates?

### Answer
It stores an aggregate such as a sum or minimum for each node's interval in a binary tree over the array. Point updates and range queries take `O(log n)`, and lazy propagation supports range updates in `O(log n)`. A Fenwick tree is smaller and simpler for invertible operations like prefix sums.

## Question 020

### Question
How would you find the median of a stream of numbers?

### Answer
Keep a max-heap for the lower half and a min-heap for the upper half, rebalancing so their sizes differ by at most one. Insertion is `O(log n)` and reading the median `O(1)`. For approximate quantiles over huge streams, use sketches such as t-digest or KLL.

## Question 021

### Question
What is a bitmask dynamic programming problem?

### Answer
The state includes a set encoded as bits, such as visited cities in the travelling salesman problem. Held–Karp uses `dp[mask][last]` and runs in `O(2^n n^2)`, feasible for about 20 vertices instead of `n!` permutations. Memory is `O(2^n n)`, which often becomes the real limit.

## Question 022

### Question
How do you find articulation points and bridges in a graph?

### Answer
Run DFS recording discovery time and the lowest discovery time reachable through back edges (`low`). An edge `(u, v)` to a child is a bridge if `low[v] > disc[u]`. A non-root vertex `u` is an articulation point if some child has `low[v] ≥ disc[u]`. It is `O(V + E)`.

## Question 023

### Question
How does maximum flow work, and what does it solve?

### Answer
Augmenting-path algorithms push flow along paths in the residual graph until none remain. Edmonds–Karp uses BFS paths and runs in `O(V E^2)`; Dinic's algorithm is faster in practice. Max-flow min-cut also solves bipartite matching, project selection, and image segmentation.

## Question 024

### Question
What is the difference between stable matching and maximum matching?

### Answer
Maximum bipartite matching maximizes the number of pairs, found with augmenting paths or Hopcroft–Karp. Stable matching, solved by Gale–Shapley, finds a complete matching with no pair preferring each other over their assignments. The proposing side gets its best stable outcome.

## Question 025

### Question
How do you choose between a hash-based and a sort-based approach for joins or grouping?

### Answer
Hash-based grouping is expected `O(n)` but needs memory for the table and has random access patterns. Sorting costs `O(n log n)` but streams well, spills to disk gracefully, and yields ordered output. Databases choose between hash and merge joins on similar grounds.
