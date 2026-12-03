# Data Structures Junior Interview Questions

Know how common structures store data and what each operation costs.

## Question 001

### Question
What is a data structure?

### Answer
A data structure is a way of organizing data in memory so that certain operations are efficient. Choosing one means choosing which operations are cheap: an array gives fast indexed access, a hash table gives fast lookup by key, and a queue gives fast insertion at one end and removal at the other.

## Question 002

### Question
What is an array, and what are its access costs?

### Answer
An array stores elements contiguously, so element `i` is at a computable address. Indexed read and write are `O(1)`. Searching unsorted data is `O(n)`, and inserting or deleting in the middle is `O(n)` because later elements must shift.

## Question 003

### Question
How does a dynamic array grow?

### Answer
When it is full, it allocates a larger buffer, commonly 1.5 or 2 times the capacity, and copies existing elements. A single append can therefore cost `O(n)`, but appends are amortized `O(1)`. Examples are `List<T>` in C#, `std::vector` in C++, and `ArrayList` in Java.

## Question 004

### Question
What is a linked list?

### Answer
Each node holds a value and a reference to the next node; a doubly linked list also references the previous one. Inserting or removing at a known node is `O(1)`, but reaching the `i`-th element is `O(n)`. Nodes are scattered in memory, so traversal is cache-unfriendly.

## Question 005

### Question
When would you choose a linked list over a dynamic array?

### Answer
Rarely in modern code. It helps when you hold references to nodes and frequently insert or remove at those positions, as in an LRU cache, or need stable element addresses. For most sequences, a dynamic array is faster even for middle insertions of moderate size because of locality.

## Question 006

### Question
What is a stack?

### Answer
A stack is last in, first out (LIFO). `push` adds to the top and `pop` removes from the top, both `O(1)`. It is used for function calls, undo history, expression evaluation, and depth-first search.

## Question 007

### Question
What is a queue?

### Answer
A queue is first in, first out (FIFO). `enqueue` adds at the back and `dequeue` removes from the front, both `O(1)` with a linked list or circular buffer. Queues are used for task scheduling, breadth-first search, and buffering between producers and consumers.

## Question 008

### Question
Why should you not implement a queue by removing from the front of an array?

### Answer
Removing index 0 shifts all remaining elements, making each dequeue `O(n)`. A circular buffer keeps head and tail indices that wrap around, giving `O(1)` operations. Most languages provide a deque or queue type that already does this.

## Question 009

### Question
What is a deque?

### Answer
A double-ended queue supports insertion and removal at both ends in `O(1)`. It can act as a stack or a queue and is used for sliding-window maximum algorithms and work-stealing schedulers. Examples include `collections.deque` and `std::deque`.

## Question 010

### Question
What is a hash table?

### Answer
It maps keys to values by computing a hash of the key to choose a bucket. Insert, lookup, and delete are expected `O(1)` with a good hash function and a bounded load factor. Iteration order is generally not sorted and may not be insertion order unless the implementation guarantees it.

## Question 011

### Question
What is a hash collision, and how is it handled?

### Answer
Two different keys mapping to the same bucket. Separate chaining stores colliding entries in a list or small tree per bucket; open addressing probes other slots, for example the next slot in linear probing. Collisions are unavoidable, so tables resize when the load factor gets too high.

## Question 012

### Question
What must be true of a type used as a hash table key?

### Answer
Equal keys must produce equal hashes, and the hash must not change while the key is in the table. Mutating a field used in `Equals` or `GetHashCode` after insertion makes the entry unreachable. Use immutable keys or never modify them while stored.

## Question 013

### Question
What is a set, and how does it differ from a list?

### Answer
A set stores unique elements and is optimized for membership checks. A hash set offers expected `O(1)` `contains`, compared with `O(n)` for an unsorted list. Lists keep duplicates and order; sets usually do not keep order unless they are sorted or ordered sets.

## Question 014

### Question
What is a tree in data structures?

### Answer
A hierarchical structure of nodes with one root, where each node has children and every non-root node has exactly one parent. There are no cycles. File systems, DOM documents, and organization charts are trees.

## Question 015

### Question
What is a binary search tree?

### Answer
A binary tree where every node's left subtree contains smaller keys and the right subtree contains larger keys. Search, insert, and delete take `O(h)`, where `h` is the height. An in-order traversal visits keys in sorted order.

## Question 016

### Question
Why can a plain binary search tree become slow?

### Answer
Inserting keys in sorted order makes every node a right child, so the tree degenerates into a linked list of height `n`. Operations become `O(n)`. Self-balancing trees such as AVL or red-black trees keep height `O(log n)`.

## Question 017

### Question
What are pre-order, in-order, and post-order traversals?

### Answer
They differ in when the node is visited relative to its subtrees: pre-order visits node, left, right; in-order visits left, node, right; post-order visits left, right, node. Pre-order suits copying a tree, in-order yields sorted output of a BST, and post-order suits deleting or evaluating expression trees.

## Question 018

### Question
What is a heap?

### Answer
A binary heap is a complete binary tree stored in an array where each parent is no greater (min-heap) or no less (max-heap) than its children. The minimum or maximum is at the root. Insert and remove-top take `O(log n)`, peek takes `O(1)`.

## Question 019

### Question
What is a priority queue?

### Answer
An abstract type that returns the highest-priority element first rather than the oldest. It is usually implemented with a binary heap. Task schedulers, Dijkstra's algorithm, and event simulations use priority queues.

## Question 020

### Question
What is a graph, and how can it be represented?

### Answer
A graph is a set of vertices connected by edges, which may be directed or weighted. An adjacency matrix uses `O(V^2)` space and checks an edge in `O(1)`. An adjacency list uses `O(V + E)` space and is better for sparse graphs such as road or social networks.

## Question 021

### Question
What is the difference between an abstract data type and a data structure?

### Answer
An abstract data type defines behavior: a stack supports push and pop in LIFO order. A data structure is a concrete implementation, such as an array-backed or linked-list-backed stack. Separating them lets you change implementation without changing callers.

## Question 022

### Question
What is a string in memory, and why can concatenation in a loop be slow?

### Answer
Many languages store strings as immutable character arrays. Concatenating in a loop creates a new string each time and copies the previous content, giving `O(n^2)` total work. Use a builder such as `StringBuilder` or join a list of parts.

## Question 023

### Question
What is a two-dimensional array, and how is it stored?

### Answer
A grid of elements accessed by row and column. In row-major order (C, C#, Python NumPy default) rows are contiguous, so iterating row by row is cache-friendly. Iterating column by column over a large row-major array can be several times slower.

## Question 024

### Question
How does a dictionary differ from a sorted map?

### Answer
A hash-based dictionary offers expected `O(1)` lookup with no ordering. A sorted map, typically a balanced tree, offers `O(log n)` lookup and keeps keys ordered, enabling range queries and finding the next larger key. Examples are `SortedDictionary` in C# and `std::map` in C++.

## Question 025

### Question
How would you choose a structure to check whether a word was already seen?

### Answer
A hash set gives expected `O(1)` insert and check. If you need words in alphabetical order or prefix searches, a sorted set or trie is better. For billions of words where occasional false positives are acceptable, a Bloom filter uses much less memory.
