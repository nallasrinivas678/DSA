# DSA Patterns Cheat Sheet

Must-know patterns in study order. For each pattern: core invariant, must-know problems, important variations to deep-dive later, and Byte Sized Algorithms visual lessons.

Study rule: breadth first — cover every pattern and its must-know problems, list variations, then deep-dive variations.

## 1. Arrays & Hashing

Invariant: as you scan, the map holds what you have already seen in exactly the form the question needs (count, index, or canonical key).

Must-know: Contains Duplicate, Valid Anagram, Two Sum, Group Anagrams, Top K Frequent Elements, Product of Array Except Self, Longest Consecutive Sequence.

Variations: frequency counter, canonical key grouping, prefix/suffix products, bucket sort by frequency, sequence-start trick.

Visualize: [Hash Tables](https://bytesizedalgorithms.com/?lesson=hash-tables&step=1), [Sets & Maps](https://bytesizedalgorithms.com/?lesson=sets-and-maps&step=1), [Arrays](https://bytesizedalgorithms.com/?lesson=arrays&step=1)

## 2. Two Pointers

Invariant: pointers fence off the region that can still contain the answer; every move discards provably dead candidates.

Must-know: Valid Palindrome, Two Sum II, 3Sum, Container With Most Water, Trapping Rain Water.

Variations: opposite ends, same-direction read/write, two arrays merge, partition / Dutch National Flag, fast & slow pointers, fix-one + pair (3Sum).

Gotcha: check equality before moving pointers; Two Sum II answers are 1-indexed.

Visualize: [Two Pointers](https://bytesizedalgorithms.com/?lesson=two-pointers&step=1)

## 3. Sliding Window

Invariant: maintain a contiguous window; expand right, shrink left only when validity breaks. Each index enters and leaves once, so O(n).

Must-know: Best Time to Buy and Sell Stock, Longest Substring Without Repeating Characters, Longest Repeating Character Replacement, Permutation in String / Find All Anagrams, Minimum Window Substring.

Variations: fixed-size window, longest valid, shortest valid, at most K distinct, exactly K = atMost(K) - atMost(K-1), frequency-match window, monotonic deque for window max/min, prefix sum + hash map when negatives break sliding window.

Visualize: [Sliding Window](https://bytesizedalgorithms.com/?lesson=sliding-window&step=1), [Monotonic Queue](https://bytesizedalgorithms.com/?lesson=monotonic-queue&step=1)

## 4. Stack & Monotonic Stack

Invariant: stack holds items still waiting for a future event; monotonic order answers next greater/smaller for free.

Must-know: Valid Parentheses, Min Stack, Evaluate Reverse Polish Notation, Daily Temperatures, Largest Rectangle in Histogram.

Variations: plain stack, monotonic increasing/decreasing, next greater/smaller, histogram rectangle.

Visualize: [Stacks](https://bytesizedalgorithms.com/?lesson=stacks&step=1), [Monotonic Stack](https://bytesizedalgorithms.com/?lesson=monotonic-stack&step=1), [Balanced Brackets](https://bytesizedalgorithms.com/?lesson=balanced-brackets&step=1)

## 5. Binary Search

Invariant: keep the answer inside [lo, hi]; each probe discards half the space you can prove is ordered.

Must-know: Binary Search, Search a 2D Matrix, Koko Eating Bananas, Find Minimum in Rotated Sorted Array, Search in Rotated Sorted Array, Median of Two Sorted Arrays.

Variations: exact search, first/last boundary, rotated array, binary search on answer, peak finding.

Visualize: [Binary Search](https://bytesizedalgorithms.com/?lesson=binary-search&step=1), [Binary Search on the Answer](https://bytesizedalgorithms.com/?lesson=binary-search-on-answer&step=1)

## 6-7. Linked Lists

Invariant: never lose the next node; dummy node removes head edge cases; fast moves 2, slow moves 1.

Must-know: Reverse Linked List, Merge Two Sorted Lists, Linked List Cycle, Remove Nth Node From End, Reorder List, Merge K Sorted Lists.

Variations: dummy node, reversal, fast/slow, cycle detection, merge, k-group reversal.

Visualize: [Singly Linked Lists](https://bytesizedalgorithms.com/?lesson=linked-lists&step=1), [Reversing a List](https://bytesizedalgorithms.com/?lesson=reversing-a-list&step=1), [Merging Sorted Lists](https://bytesizedalgorithms.com/?lesson=merge-sorted-lists&step=1), [Fast & Slow Pointers](https://bytesizedalgorithms.com/?lesson=fast-slow&step=1)

## 8-9. Trees

Invariant: decide what each recursive call returns to its parent; BFS level = distance, snapshot queue length per level.

Must-know: Invert Binary Tree, Maximum Depth, Diameter, Balanced Binary Tree, Same Tree, Subtree of Another Tree, Level Order Traversal, Validate BST, Kth Smallest in BST, Lowest Common Ancestor.

Variations: DFS return-value, BFS levels, BST inorder/bounds, LCA, serialization.

Visualize: [Binary Trees](https://bytesizedalgorithms.com/?lesson=binary-trees&step=1), [Tree Traversals](https://bytesizedalgorithms.com/?lesson=tree-traversals&step=1), [Binary Search Trees](https://bytesizedalgorithms.com/?lesson=binary-search-trees&step=1), [Lowest Common Ancestor](https://bytesizedalgorithms.com/?lesson=lowest-common-ancestor&step=1)

## 10. Heap / Priority Queue

Invariant: keep only the extreme you need; heap push/pop O(log n), peek O(1).

Must-know: Kth Largest Element, Last Stone Weight, K Closest Points, Task Scheduler, Find Median from Data Stream.

Variations: top K, two heaps for median, merge K, scheduling by next available time.

Visualize: [Binary Heaps](https://bytesizedalgorithms.com/?lesson=binary-heaps&step=1), [Priority Queues](https://bytesizedalgorithms.com/?lesson=priority-queues&step=1), [Top-K Problems](https://bytesizedalgorithms.com/?lesson=top-k&step=1), [Median of a Stream](https://bytesizedalgorithms.com/?lesson=median-of-a-stream&step=1)

## 11. Backtracking

Invariant: choose, explore, undo the choice; prune branches that cannot become valid.

Must-know: Subsets, Combination Sum, Permutations, Word Search, Palindrome Partitioning, N-Queens.

Variations: subsets, combinations, permutations, grid search, partition, constraint placement.

Visualize: [Subsets](https://bytesizedalgorithms.com/?lesson=subsets&step=1), [Permutations](https://bytesizedalgorithms.com/?lesson=permutations&step=1), [N-Queens](https://bytesizedalgorithms.com/?lesson=n-queens&step=1)

## 12-13. Graphs

Invariant: model nodes and edges first; visited timing decides correctness; BFS first visit is shortest in unweighted graphs.

Must-know: Number of Islands, Clone Graph, Pacific Atlantic Water Flow, Course Schedule, Rotting Oranges, Union Find problems, Network Delay Time (Dijkstra).

Variations: grid DFS/BFS, components, topological sort, union-find, Dijkstra, bipartite, multi-source BFS.

Visualize: [Graph Representation](https://bytesizedalgorithms.com/?lesson=graph-representation&step=1), [Breadth-First Search](https://bytesizedalgorithms.com/?lesson=breadth-first-search&step=1), [Depth-First Search](https://bytesizedalgorithms.com/?lesson=depth-first-search&step=1), [Connected Components](https://bytesizedalgorithms.com/?lesson=connected-components&step=1), [Topological Sort](https://bytesizedalgorithms.com/?lesson=topological-sort&step=1), [Union-Find](https://bytesizedalgorithms.com/?lesson=union-find&step=1), [Shortest Paths](https://bytesizedalgorithms.com/?lesson=shortest-paths&step=1)

## 14. Dynamic Programming

Invariant: define the state in one sentence, then write the recurrence from the last decision.

Must-know: Climbing Stairs, House Robber, Coin Change, Longest Increasing Subsequence, Longest Common Subsequence, Word Break, Knapsack-style problems.

Variations: 1D DP, 2D grid DP, subsequence DP, knapsack, interval DP, state-machine DP.

Visualize: [Memoization](https://bytesizedalgorithms.com/?lesson=memoization&step=1), [Tabulation](https://bytesizedalgorithms.com/?lesson=tabulation&step=1), [Knapsack](https://bytesizedalgorithms.com/?lesson=knapsack&step=1), [Coin Change](https://bytesizedalgorithms.com/?lesson=coin-change&step=1)

## 15. Greedy & Intervals

Invariant: sort by the dimension that orders decisions; greedy needs a one-line exchange argument.

Must-know: Merge Intervals, Insert Interval, Non-overlapping Intervals, Meeting Rooms, Jump Game, Gas Station.

Variations: sort by start vs end, sweep line, heap for rooms, greedy exchange argument.

Visualize: [Merge Intervals](https://bytesizedalgorithms.com/?lesson=merge-intervals&step=1), [Interval Scheduling](https://bytesizedalgorithms.com/?lesson=interval-scheduling&step=1), [When Greedy Fails](https://bytesizedalgorithms.com/?lesson=when-greedy-fails&step=1)

## 16. Bit Manipulation + LRU Capstone

Invariant: x ^ x = 0, x ^ 0 = x; LRU needs O(1) get/put from hash map + doubly linked list.

Must-know: Single Number, Number of 1 Bits, Counting Bits, Reverse Bits, Missing Number, LRU Cache.

Variations: XOR cancellation, bit counting, masks/subsets, hash map + doubly linked list design.

Visualize: [Bits & Masks](https://bytesizedalgorithms.com/?lesson=bits-and-masks&step=1), [Bit Tricks](https://bytesizedalgorithms.com/?lesson=bit-tricks&step=1), [LRU Cache](https://bytesizedalgorithms.com/?lesson=lru-cache&step=1)
