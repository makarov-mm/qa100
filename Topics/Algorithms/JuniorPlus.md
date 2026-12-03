# Algorithms JuniorPlus Interview Questions

Choose a technique for a problem, reason about correctness, and analyze recursive and amortized costs.

## Question 001

### Question
What is the master theorem used for?

### Answer
It gives the asymptotic solution of recurrences of the form `T(n) = a T(n/b) + f(n)`. Compare `f(n)` with `n^(log_b a)`. Merge sort has `a = 2`, `b = 2`, `f(n) = Θ(n)`, which equals `n^(log_2 2) = n`, so `T(n) = Θ(n log n)`.

## Question 002

### Question
What do Θ and Ω mean compared with O?

### Answer
`O` is an upper bound, `Ω` a lower bound, and `Θ` a tight bound meaning both. Saying binary search is `O(n)` is true but uninformative; it is `Θ(log n)` in the worst case. Comparison-based sorting has an `Ω(n log n)` worst-case lower bound.

## Question 003

### Question
Why can no comparison sort beat `O(n log n)` in the worst case?

### Answer
A comparison sort can be modeled as a binary decision tree whose leaves are the `n!` possible orderings. A binary tree with `n!` leaves has height at least `log2(n!)`, which is `Θ(n log n)`. Counting sort and radix sort avoid this bound because they use key values, not only comparisons.

## Question 004

### Question
When would you use counting sort or radix sort?

### Answer
Counting sort works for integer keys in a small range `k`, in `O(n + k)` time and space. Radix sort applies a stable sort digit by digit, taking `O(d (n + b))` for `d` digits in base `b`. They suit fixed-width integers or short strings, not arbitrary objects with a comparison function.

## Question 005

### Question
What is a loop invariant, and how does it prove correctness?

### Answer
It is a statement true before and after each loop iteration. Show it holds initially, is maintained by each iteration, and together with the exit condition implies the result. For insertion sort, the invariant is "the first `i` elements are sorted"; at exit `i = n`, so the array is sorted.

## Question 006

### Question
What is dynamic programming?

### Answer
It solves problems with overlapping subproblems and optimal substructure by computing each subproblem once and storing the result. Top-down memoization caches recursive calls; bottom-up tabulation fills a table in dependency order. Define the state, the transition, the base cases, and the evaluation order.

## Question 007

### Question
Solve the coin-change minimum-coins problem with dynamic programming.

### Answer
Let `dp[x]` be the fewest coins making amount `x`, with `dp[0] = 0`. Then `dp[x] = 1 + min(dp[x - c])` over coins `c ≤ x` where `dp[x - c]` is reachable. This takes `O(amount × coins)` time. Unlike greedy, it is correct for any coin set, such as 4, 3, 1 for amount 6.

## Question 008

### Question
How does memoization differ from tabulation in practice?

### Answer
Memoization computes only subproblems that are reached and follows the natural recursion, but adds call overhead and risks stack overflow on deep recursion. Tabulation iterates without recursion and often allows reducing memory, for example keeping only the last row. Both have the same asymptotic time.

## Question 009

### Question
What is the sliding window technique?

### Answer
It keeps a contiguous range `[left, right]` and updates an aggregate as the window moves instead of recomputing it. For the longest substring without repeated characters, extend `right` and advance `left` past the previous occurrence of a duplicate. Each index enters and leaves once, so it is `O(n)`.

## Question 010

### Question
How do prefix sums speed up range-sum queries?

### Answer
Precompute `prefix[i] = a[0] + ... + a[i-1]` in `O(n)`. Then the sum of `a[l..r]` is `prefix[r+1] - prefix[l]` in `O(1)`. Prefix sums also count subarrays with a given sum when combined with a hash map of earlier prefix values.

## Question 011

### Question
How does breadth-first search work, and what does it find?

### Answer
BFS visits vertices in order of distance from the source using a FIFO queue and a visited set. It runs in `O(V + E)` with an adjacency list. In an unweighted graph it finds shortest paths by edge count; record each vertex's parent to reconstruct the path.

## Question 012

### Question
How does depth-first search differ from BFS?

### Answer
DFS follows one branch as deep as possible before backtracking, using recursion or an explicit stack. It also runs in `O(V + E)`. It does not find shortest paths, but it is the basis for cycle detection, topological sorting, connected components, and strongly connected components.

## Question 013

### Question
How do you detect a cycle in a directed graph?

### Answer
Run DFS with three colors: unvisited, in progress, and finished. An edge to an in-progress vertex is a back edge, which means a cycle. Alternatively run Kahn's algorithm; if it cannot output all vertices, the remaining ones contain a cycle.

## Question 014

### Question
What is topological sorting?

### Answer
It orders the vertices of a directed acyclic graph so that every edge goes from earlier to later. Build systems and course prerequisites use it. Kahn's algorithm repeatedly removes vertices with in-degree zero; reverse DFS finish order gives another valid ordering.

## Question 015

### Question
How does Dijkstra's algorithm find shortest paths?

### Answer
It keeps tentative distances and repeatedly settles the unsettled vertex with the smallest distance, relaxing its outgoing edges. With a binary heap it runs in `O((V + E) log V)`. It requires non-negative edge weights; one negative edge can make a settled distance wrong.

## Question 016

### Question
What is backtracking?

### Answer
Backtracking builds a solution incrementally and abandons a partial candidate as soon as it cannot lead to a valid solution. N-Queens, Sudoku, and generating subsets or permutations use it. Pruning reduces the search, but the worst case usually remains exponential.

## Question 017

### Question
How do you generate all subsets of a set of `n` elements?

### Answer
Either recurse with an include-or-exclude choice for each element, or iterate over masks `0..2^n - 1` and include element `i` when bit `i` is set. There are `2^n` subsets, so output alone costs `O(n 2^n)`. For `n` above about 25 this becomes impractical.

## Question 018

### Question
What is amortized analysis?

### Answer
It bounds the average cost per operation over a worst-case sequence, without probability. Appending to a dynamic array occasionally costs `O(n)` to resize, but doubling capacity makes the total cost of `n` appends `O(n)`, so each append is amortized `O(1)`.

## Question 019

### Question
What is the difference between divide and conquer and dynamic programming?

### Answer
Both split a problem into subproblems. Divide and conquer, as in merge sort, has independent subproblems, so no caching is needed. Dynamic programming applies when subproblems overlap, as in Fibonacci or edit distance, and saving results prevents exponential recomputation.

## Question 020

### Question
How would you find the `k`-th smallest element of an unsorted array?

### Answer
Sorting costs `O(n log n)`. A max-heap of size `k` gives `O(n log k)`. Quickselect partitions like quicksort but recurses into one side, averaging `O(n)` with random pivots and degrading to `O(n^2)` in the worst case; median of medians guarantees `O(n)` with a larger constant.

## Question 021

### Question
How do you merge `k` sorted lists efficiently?

### Answer
Put the head of each list into a min-heap, repeatedly pop the smallest and push the next element from the same list. With `N` total elements this takes `O(N log k)`. Merging the lists pairwise in rounds achieves the same bound without a heap.

## Question 022

### Question
What does binary search on the answer mean?

### Answer
When a predicate over candidate answers is monotone, such as "can all packages ship within `D` days with capacity `C`", binary search over `C` finds the smallest feasible value. Each step runs the feasibility check, so the total cost is `O(check × log range)`.

## Question 023

### Question
How does the Union-Find (disjoint set) structure help algorithms?

### Answer
It maintains a partition of elements with `find` and `union` operations. With path compression and union by rank, operations take amortized `O(α(n))`, effectively constant. Kruskal's minimum spanning tree algorithm and dynamic connectivity checks use it.

## Question 024

### Question
What is the difference between Prim's and Kruskal's algorithms?

### Answer
Both build a minimum spanning tree of a connected weighted undirected graph. Kruskal sorts edges and adds the lightest one that does not form a cycle, using Union-Find, in `O(E log E)`. Prim grows one tree from a start vertex using a priority queue, in `O(E log V)` with a binary heap, and suits dense graphs well.

## Question 025

### Question
How do you compute the edit distance between two strings?

### Answer
Let `dp[i][j]` be the distance between the first `i` characters of `a` and the first `j` of `b`. If the characters match, `dp[i][j] = dp[i-1][j-1]`; otherwise take 1 plus the minimum of insert, delete, and substitute. It takes `O(mn)` time and can use `O(min(m, n))` space if only the distance is needed.
