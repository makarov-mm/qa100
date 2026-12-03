# Data Structures JuniorPlus Interview Questions

Explain how standard structures are implemented and pick the right one for a concrete task.

## Question 001

### Question
How does a binary heap insert and remove the top element?

### Answer
Insert appends the element at the end of the array and sifts it up while it beats its parent. Remove-top moves the last element to the root and sifts it down, swapping with the better child. Both take `O(log n)`. Children of index `i` are `2i + 1` and `2i + 2` in a zero-based array.

## Question 002

### Question
Why can you build a heap from `n` elements in `O(n)`?

### Answer
Bottom-up heapify sifts down each non-leaf from the last parent to the root. Most nodes are near the bottom and sift only a short distance, so the total work sums to `O(n)` rather than `O(n log n)` for `n` separate inserts.

## Question 003

### Question
What is a trie, and when is it useful?

### Answer
A trie stores strings by character along paths from the root, sharing common prefixes. Lookup and insert take `O(L)` for a key of length `L`, independent of the number of keys. It suits autocomplete, prefix counting, and IP routing; compressed tries (radix trees) save memory.

## Question 004

### Question
How does open addressing differ from separate chaining?

### Answer
Open addressing stores entries directly in the bucket array and probes for another slot on collision, using linear probing, quadratic probing, or double hashing. It is cache-friendly but degrades sharply as the load factor approaches 1, and deletion needs tombstones. Chaining tolerates higher load factors but follows pointers.

## Question 005

### Question
Why do hash tables resize, and what does resizing cost?

### Answer
As the load factor grows, collisions increase and operations slow down. Resizing allocates a larger array and rehashes every entry, costing `O(n)`, but geometric growth keeps inserts amortized `O(1)`. Pre-sizing a table when the final count is known avoids repeated rehashing.

## Question 006

### Question
How does an LRU cache achieve `O(1)` get and put?

### Answer
Combine a hash map from key to node with a doubly linked list ordered by recency. On access, move the node to the front; on insert beyond capacity, remove the tail node and its map entry. Both operations are `O(1)`.

## Question 007

### Question
What is an AVL tree?

### Answer
A self-balancing BST where the heights of each node's subtrees differ by at most one. After insert or delete, rotations restore balance. Height stays within about `1.44 log2 n`, so lookups are fast, but updates may rotate more often than in a red-black tree.

## Question 008

### Question
What is a red-black tree, and why is it widely used?

### Answer
A BST whose nodes are colored so that no red node has a red child and every root-to-leaf path has the same number of black nodes. Height is at most `2 log2(n + 1)`. Updates need at most a few rotations, which is why `std::map`, `TreeMap`, and `SortedDictionary` use it.

## Question 009

### Question
How do you implement a stack that returns the minimum in `O(1)`?

### Answer
Keep a second stack holding the current minimum at each level. On push, push `min(value, current minimum)` onto the second stack; on pop, pop both. The top of the second stack is always the minimum.

## Question 010

### Question
How do you implement a queue using two stacks?

### Answer
Push onto an input stack. To dequeue, if the output stack is empty, pop everything from the input stack onto it, then pop the output stack. Each element moves at most twice, so operations are amortized `O(1)`.

## Question 011

### Question
What is a circular buffer, and where is it used?

### Answer
A fixed-size array with head and tail indices that wrap around using modulo arithmetic. It provides `O(1)` enqueue and dequeue with no allocation. Audio processing, logging the last `N` events, and lock-free producer-consumer queues use it.

## Question 012

### Question
How do you detect a cycle in a linked list?

### Answer
Use Floyd's tortoise and hare: one pointer moves one step and the other two steps. If they meet, there is a cycle; if the fast pointer reaches the end, there is none. Resetting one pointer to the head and moving both one step finds the cycle's start, using `O(1)` memory.

## Question 013

### Question
How do you reverse a singly linked list?

### Answer
Walk the list with `prev`, `current`, and `next` pointers, redirecting `current.next` to `prev` each step. At the end `prev` is the new head. It takes `O(n)` time and `O(1)` space; the recursive version uses `O(n)` stack.

## Question 014

### Question
What is a balanced tree's height, and why does it matter?

### Answer
A balanced binary tree of `n` nodes has height `O(log n)`, so a million keys need about 20 levels. Operation cost is proportional to height. Unbalanced trees can reach height `n`, turning lookups linear.

## Question 015

### Question
What is a B-tree, and why do databases use it?

### Answer
A B-tree is a balanced search tree where each node holds many keys and children, sized to a disk or memory page. High fan-out keeps height small: a few levels index millions of rows. B+ trees store records only in leaves and link leaves for efficient range scans.

## Question 016

### Question
What is a sparse matrix, and how can it be stored?

### Answer
A matrix where most entries are zero. Coordinate format stores `(row, col, value)` triples and is easy to build. Compressed Sparse Row stores values, column indices, and row offsets, giving fast row access and matrix-vector multiplication in `O(nnz)`.

## Question 017

### Question
What is a Bloom filter?

### Answer
A bit array with `k` hash functions; inserting sets `k` bits, and a lookup checks them. If any bit is zero the element is definitely absent; if all are one it is probably present. It uses far less memory than a set, but standard Bloom filters do not support deletion.

## Question 018

### Question
What is the difference between a tree and a graph?

### Answer
A tree is a connected acyclic undirected graph with exactly `V - 1` edges, usually with a designated root. A general graph can have cycles, multiple components, and directed edges. Algorithms on graphs need visited tracking; tree traversals do not.

## Question 019

### Question
How does a skip list work?

### Answer
It is a sorted linked list with extra levels of express links; each node is promoted to a higher level with probability 1/2. Search, insert, and delete take expected `O(log n)`. It is simpler to make concurrent than a balanced tree, which is why Redis sorted sets and some concurrent maps use it.

## Question 020

### Question
What is the disjoint-set (Union-Find) structure?

### Answer
It tracks which elements belong to the same group using a parent array where each group has a root. `find` follows parents to the root and `union` links two roots. Path compression and union by rank make operations amortized almost constant.

## Question 021

### Question
How would you design a structure supporting insert, delete, and get-random in `O(1)`?

### Answer
Store elements in a dynamic array and a hash map from value to index. Insert appends and records the index. Delete swaps the element with the last one, updates the moved element's index, and pops. Get-random picks a random array index.

## Question 022

### Question
What is the difference between value-type and reference-type collections in memory?

### Answer
A collection of value types such as `List<int>` or a struct array stores data inline and contiguously. A collection of reference types stores pointers to separately allocated objects, adding indirection and cache misses. For large numeric data, arrays of primitives are much faster.

## Question 023

### Question
What is an immutable or persistent data structure?

### Answer
Its operations return a new version and leave the old one unchanged. Persistent structures share unchanged parts between versions, so an update to a balanced tree copies only `O(log n)` nodes. They simplify concurrency and undo but add allocation overhead.

## Question 024

### Question
What is an interval tree used for?

### Answer
It stores intervals and answers which intervals overlap a point or another interval in `O(log n + k)` for `k` results. Calendars detecting conflicting bookings and genome annotation tools use it. A simpler alternative for static data is sorting endpoints and sweeping.

## Question 025

### Question
How would you choose a structure for a leaderboard with frequent score updates and top-`k` queries?

### Answer
Use a balanced ordered structure keyed by score, such as a skip list or red-black tree, plus a hash map from player to current score. Updates remove and reinsert in `O(log n)`, and the top `k` is an `O(k)` walk. Redis sorted sets implement exactly this.
