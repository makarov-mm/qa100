# Algorithms Junior Interview Questions

Describe what an algorithm does, estimate its cost, and trace it on a small input.

## Question 001

### Question
What is an algorithm, and what makes one correct?

### Answer
An algorithm is a finite sequence of well-defined steps that transforms an input into an output. It is correct if it terminates on every valid input and produces the specified result. Testing a few inputs can expose bugs, but correctness is argued with invariants, induction, or proof.

## Question 002

### Question
What does Big-O notation describe?

### Answer
Big-O gives an asymptotic upper bound on how a cost, usually time or memory, grows with input size `n`. `O(n)` means the cost grows at most linearly for large `n`, ignoring constant factors and lower-order terms. It says nothing about the exact runtime for small inputs.

## Question 003

### Question
How do best, average, and worst case differ?

### Answer
They describe the cost over different inputs of the same size. Linear search finds the first element in `O(1)` (best case), but a missing key takes `O(n)` (worst case). The average case requires an assumption about the input distribution, so state that assumption when you quote it.

## Question 004

### Question
Order these complexities from fastest to slowest growth: `O(n log n)`, `O(1)`, `O(n^2)`, `O(log n)`, `O(2^n)`, `O(n)`.

### Answer
`O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, `O(n^2)`, `O(2^n)`. For `n = 1,000,000`, `log2 n` is about 20, `n log n` about 20 million, and `n^2` about 10^12, which is why a quadratic algorithm is often unusable at that size.

## Question 005

### Question
How does linear search work, and when is it the right choice?

### Answer
It checks elements one by one until it finds the key or reaches the end, in `O(n)` time and `O(1)` extra space. It works on unsorted data and is often fastest for small arrays because it is simple and cache-friendly. For repeated lookups on large data, sort once or use a hash table.

## Question 006

### Question
How does binary search work, and what does it require?

### Answer
It requires a sorted random-access sequence. Compare the key with the middle element and discard the half that cannot contain it, giving `O(log n)` comparisons. A common bug is computing `(low + high) / 2` with fixed-size integers, which can overflow; use `low + (high - low) / 2`.

## Question 007

### Question
Trace binary search for 7 in `[1, 3, 5, 7, 9, 11]`.

### Answer
With indices 0..5, mid = 2 holds 5 < 7, so search 3..5. Mid = 4 holds 9 > 7, so search 3..3. Mid = 3 holds 7, found at index 3. Three comparisons were needed instead of up to six for linear search.

## Question 008

### Question
What is recursion, and what does every recursive function need?

### Answer
A recursive function solves a problem by calling itself on smaller subproblems. It needs a base case that returns without recursing and a recursive step that moves toward that base case. Without both, the calls never stop and the program eventually overflows the call stack.

## Question 009

### Question
Why can a naive recursive Fibonacci be slow?

### Answer
`fib(n) = fib(n-1) + fib(n-2)` recomputes the same values repeatedly, giving roughly `O(φ^n)` calls (about `1.618^n`). Caching results (memoization) or iterating from the bottom up computes each value once, giving `O(n)` time.

## Question 010

### Question
How does bubble sort work, and why is it rarely used?

### Answer
It repeatedly swaps adjacent out-of-order elements, so large values "bubble" to the end each pass. It takes `O(n^2)` comparisons in the average and worst case. With an early exit when a pass makes no swaps, it is `O(n)` on already sorted input, but insertion sort is usually better among simple sorts.

## Question 011

### Question
How does insertion sort work, and when is it a good choice?

### Answer
It grows a sorted prefix by inserting each next element into its place, shifting larger elements right. It is `O(n^2)` in the worst case but `O(n + inversions)`, so it is fast on small or nearly sorted arrays. Many library sorts switch to insertion sort for short subarrays.

## Question 012

### Question
How does selection sort differ from insertion sort?

### Answer
Selection sort repeatedly finds the minimum of the unsorted part and swaps it into place. It always does about `n^2/2` comparisons, even on sorted input, but at most `n - 1` swaps. Insertion sort adapts to existing order; selection sort does not, and the standard version is not stable.

## Question 013

### Question
What does it mean for a sorting algorithm to be stable?

### Answer
A stable sort keeps elements with equal keys in their original relative order. If you sort orders by date and then stably by customer, orders for each customer stay in date order. Merge sort and insertion sort are stable; typical quicksort and heapsort are not.

## Question 014

### Question
What is the idea behind merge sort?

### Answer
Split the array in half, sort each half recursively, and merge the two sorted halves in linear time. The recursion has `log n` levels with `O(n)` work per level, so it is `O(n log n)` in every case. The usual array version needs `O(n)` extra memory for merging.

## Question 015

### Question
What is the idea behind quicksort?

### Answer
Pick a pivot, partition elements into those less than and greater than it, then sort the partitions recursively. It averages `O(n log n)` and sorts in place, but degrades to `O(n^2)` when pivots are consistently extreme, for example the first element on sorted input. Random or median-of-three pivots make that unlikely.

## Question 016

### Question
What does "in-place" mean for an algorithm?

### Answer
It uses only a small amount of extra memory, typically `O(1)` or `O(log n)` for recursion, and modifies the input directly. Heapsort is in-place; standard array merge sort is not. In-place algorithms save memory but destroy the original order unless you copy it first.

## Question 017

### Question
What is space complexity, and does it include the input?

### Answer
Space complexity measures memory used as a function of input size. Interviewers usually mean auxiliary space, the extra memory beyond the input. Recursive algorithms count the call stack: recursive binary search uses `O(log n)` stack space, while the iterative version uses `O(1)`.

## Question 018

### Question
What does `O(n^2)` look like in code?

### Answer
Typically two nested loops over the input, such as comparing every pair of elements to find duplicates. For `n = 10,000` that is about 50 million pair checks. A hash set reduces the duplicate check to expected `O(n)` by recording seen values in one pass.

## Question 019

### Question
How would you find whether two numbers in an array sum to a target?

### Answer
Scan once with a hash set: for each value `x`, check whether `target - x` is already in the set, then add `x`. This takes expected `O(n)` time and `O(n)` space. If the array is sorted, two pointers moving inward from both ends need only `O(1)` extra space.

## Question 020

### Question
What is the two-pointer technique?

### Answer
It moves two indices through a sequence based on a condition, avoiding nested loops. Examples include reversing an array in place, finding a pair sum in a sorted array, and removing duplicates from a sorted array. Each pointer moves monotonically, so the total work is `O(n)`.

## Question 021

### Question
How do you reverse a string or array in place?

### Answer
Swap elements at `left` and `right`, then move `left` forward and `right` backward until they meet. This takes `O(n)` time and `O(1)` extra space. For Unicode strings, reversing code units can break characters made of several code units or combining marks.

## Question 022

### Question
What is a greedy algorithm?

### Answer
A greedy algorithm makes the locally best choice at each step and never reconsiders it. It is correct only when the problem has a greedy-choice property. Making change with coins 25, 10, 5, 1 works greedily, but with coins 4, 3, 1 greedy gives 4+1+1 for 6 instead of the optimal 3+3.

## Question 023

### Question
Why is `O(2n)` the same as `O(n)`?

### Answer
Big-O ignores constant factors because they do not change the growth rate. Two passes over an array are still linear. Constants still matter in practice: an `O(n)` algorithm with a large constant can lose to an `O(n log n)` algorithm on realistic input sizes.

## Question 024

### Question
What is the complexity of a loop that halves `n` each iteration?

### Answer
`O(log n)`, because the number of iterations is how many times you can halve `n` before reaching 1. For `n = 1024` that is 10 iterations. The same reasoning explains why balanced tree height and binary search are logarithmic.

## Question 025

### Question
How do you count the number of occurrences of each word in a text?

### Answer
Iterate over the words and increment a counter in a hash map keyed by word, which is expected `O(n)` for `n` words. Normalize case and punctuation first if "The" and "the" should match. To get the top `k` words, sort the entries by count or use a heap of size `k`.
