# 🏆 FAANG Coding Patterns Preparation Roadmap

A complete **8-week self-study plan** to prepare for FAANG/MAANG interviews using **coding patterns**.  
Patterns make problem-solving easier by recognizing common approaches.

---

## 📖 Pattern Definitions (Easy to Understand)

Below are short and simple explanations of each pattern, with a small example.

---

### 1. Sliding Window  
**Idea:** Instead of checking all subarrays, use a "window" that slides across the array/string to keep track of current values.  
**When to use:** Subarray/substring problems where you need sum, max, or count in continuous segments.  
**Example:** Find the max sum of 3 consecutive elements in `[2,1,5,1,3,2]`.  
We slide the window of size 3 across and update the max.

---

### 2. Two Pointers  
**Idea:** Use two indexes moving towards each other (or same direction) to reduce complexity.  
**When to use:** Sorted arrays, pair sum problems, removing duplicates, reverse in-place.  
**Example:** In `[1,2,3,4,6]`, to find if sum = 6 exists, start left=0, right=end, move based on sum.

---

### 3. Fast & Slow Pointers (Cycle Detection)  
**Idea:** Move one pointer twice as fast as the other to detect cycles or middle points.  
**When to use:** Linked lists cycle check, middle element finding.  
**Example:** Tortoise-hare algorithm for detecting cycle in linked list.

---

### 4. Merge Intervals  
**Idea:** Sort intervals by start, then merge overlapping ones.  
**When to use:** Calendar booking, meeting schedules.  
**Example:** Merge `[1,3]` and `[2,6]` into `[1,6]`.

---

### 5. Binary Search  
**Idea:** Search by repeatedly halving the range in sorted data.  
**When to use:** Sorted arrays, search in range.  
**Example:** Find 5 in `[1,3,5,7]` → mid=3, move right, mid=5 found.

---

### 6. DFS (Depth First Search)  
**Idea:** Explore as far as possible in one direction before backtracking.  
**When to use:** Trees, graphs, backtracking problems.  
**Example:** In a maze, go deep until you can't, then backtrack.

---

### 7. BFS (Breadth First Search)  
**Idea:** Explore all nodes at current level before going deeper.  
**When to use:** Shortest path, level order traversal.  
**Example:** Printing tree level by level.

---

### 8. Topological Sort  
**Idea:** Linear ordering of tasks based on dependencies (DAG).  
**When to use:** Task scheduling.  
**Example:** Finish course A before B, find order.

---

### 9. Union Find (Disjoint Set)  
**Idea:** Keep track of connected components efficiently.  
**When to use:** Network connectivity, cycle detection in undirected graph.  
**Example:** Find if two computers are in same network.

---

### 10. Prefix Sum  
**Idea:** Store sum up to each index so range sums can be calculated quickly.  
**When to use:** Subarray sum queries.  
**Example:** For `[1,2,3,4]`, prefix `[1,3,6,10]` → sum of (1,3) is `prefix[3]-prefix[0]`.

---

### 11. Monotonic Stack/Queue  
**Idea:** Keep stack/queue where values are always increasing or decreasing.  
**When to use:** Next greater element, histogram area.  
**Example:** For `[2,1,2,4,3]` → next greater is `[4,2,4,-1,-1]`.

---

### 12. Dynamic Programming (DP)  
**Idea:** Solve complex problems by breaking into overlapping subproblems and storing results.  
**When to use:** Fibonacci, knapsack, grid paths.  
**Example:** `fib(5) = fib(4) + fib(3)`, store previous results.

---

### 13. Greedy  
**Idea:** Take the best choice at each step, hoping it leads to optimal solution.  
**When to use:** Activity selection, coin change.  
**Example:** For `₹6` with coins `[5,1]`, take `5` then `1`.

---

### 14. Heap/Priority Queue  
**Idea:** Special tree where root is min or max, useful for fast retrieval of extreme values.  
**When to use:** Kth largest/smallest, scheduling.  
**Example:** Get top 3 scores from list.

---

### 15. Bit Manipulation  
**Idea:** Use bitwise operations for efficient calculation.  
**When to use:** Find unique element, subset generation.  
**Example:** `x ^ x = 0` helps find single number in array.

---

## 📊 Problem Roadmap (By Pattern & Difficulty)

| Pattern | Problem 1 | Problem 2 | Problem 3 | Problem 4 | Problem 5 |
|---------|-----------|-----------|-----------|-----------|-----------|
| Sliding Window | [Max Sum Subarray of Size K](https://leetcode.com/problems/maximum-average-subarray-i/) | [Longest Substring Without Repeating](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) |
| Two Pointers | [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) | [3Sum](https://leetcode.com/problems/3sum/) | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) |
| Fast/Slow Pointers | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | [Cycle Detection in Linked List II](https://leetcode.com/problems/linked-list-cycle-ii/) | [Happy Number](https://leetcode.com/problems/happy-number/) |
| Merge Intervals | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | [Insert Interval](https://leetcode.com/problems/insert-interval/) | [Meeting Rooms](https://leetcode.com/problems/meeting-rooms/) | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) | [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) |
| Binary Search | [Binary Search](https://leetcode.com/problems/binary-search/) | [Search Insert Position](https://leetcode.com/problems/search-insert-position/) | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) |
| DFS | [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | [Flood Fill](https://leetcode.com/problems/flood-fill/) | [Word Search](https://leetcode.com/problems/word-search/) | [N-Queens](https://leetcode.com/problems/n-queens/) |
| BFS | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | [Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/) | [Word Ladder](https://leetcode.com/problems/word-ladder/) | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) |
| Topological Sort | [Course Schedule](https://leetcode.com/problems/course-schedule/) | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) | [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/) | [Sequence Reconstruction](https://leetcode.com/problems/sequence-reconstruction/) |
| Union Find | [Number of Connected Components](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | [Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) | [Accounts Merge](https://leetcode.com/problems/accounts-merge/) | [Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/) |
| Prefix Sum | [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) | [Maximum Size Subarray Sum Equals k](https://leetcode.com/problems/maximum-size-subarray-sum-equals-k/) | [Matrix Block Sum](https://leetcode.com/problems/matrix-block-sum/) |
| Monotonic Stack | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | [Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) |
| DP | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | [House Robber](https://leetcode.com/problems/house-robber/) | [Coin Change](https://leetcode.com/problems/coin-change/) | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | [Edit Distance](https://leetcode.com/problems/edit-distance/) |
| Greedy | [Assign Cookies](https://leetcode.com/problems/assign-cookies/) | [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | [Jump Game](https://leetcode.com/problems/jump-game/) | [Gas Station](https://leetcode.com/problems/gas-station/) | [Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) |
| Heap | [Kth Largest Element in Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | [Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) |
| Bit Manipulation | [Single Number](https://leetcode.com/problems/single-number/) | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | [Counting Bits](https://leetcode.com/problems/counting-bits/) | [Missing Number](https://leetcode.com/problems/missing-number/) | [Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) |

---

## 📅 8-Week FAANG Prep Plan

> **Daily Time Commitment**: 2–3 hrs

### Week 1 – Warmup & Fundamentals
**Focus:** Sliding Window + Two Pointers + Binary Search  
- Day 1: Sliding Window – Problems 1–3  
- Day 2: Sliding Window – Problems 4–5  
- Day 3: Two Pointers – Problems 1–3  
- Day 4: Two Pointers – Problems 4–5  
- Day 5: Binary Search – Problems 1–3  
- Day 6: Binary Search – Problems 4–5  
- Day 7: Review + Re-solve mistakes  

---

### Week 2 – Linked Lists & Interval Logic
**Focus:** Fast/Slow Pointers + Merge Intervals  
- Day 8: Fast/Slow Pointers – Problems 1–3  
- Day 9: Fast/Slow Pointers – Problems 4–5  
- Day 10: Merge Intervals – Problems 1–2  
- Day 11: Merge Intervals – Problems 3–5  
- Day 12: Mixed Revision  
- Day 13: Binary Search review  
- Day 14: Mock test (3 problems from Week 1–2)  

---

### Week 3 – DFS, BFS, and Graph Basics
**Focus:** DFS + BFS  
- Day 15: DFS – Problems 1–2  
- Day 16: DFS – Problems 3–4  
- Day 17: DFS – Problem 5 + BFS – Problem 1  
- Day 18: BFS – Problems 2–3  
- Day 19: BFS – Problems 4–5  
- Day 20: Mixed DFS/BFS revision  
- Day 21: Mock test – Graph search problems  

---

### Week 4 – Advanced Graphs
**Focus:** Topological Sort + Union Find  
- Day 22: Topological Sort – Problems 1–2  
- Day 23: Topological Sort – Problems 3–4  
- Day 24: Topological Sort – Problem 5 + Union Find – Problem 1  
- Day 25: Union Find – Problems 2–3  
- Day 26: Union Find – Problems 4–5  
- Day 27: Graph theory revision  
- Day 28: Mock test – Graph heavy problems  

---

### Week 5 – Prefix Sum & Stack Tricks
**Focus:** Prefix Sum + Monotonic Stack/Queue  
- Day 29: Prefix Sum – Problems 1–3  
- Day 30: Prefix Sum – Problems 4–5  
- Day 31: Monotonic Stack – Problems 1–3  
- Day 32: Monotonic Stack – Problems 4–5  
- Day 33: Mixed Prefix/Stack practice  
- Day 34: Revision of all Medium problems  
- Day 35: Mock test – Stack & Range queries  

---

### Week 6 – DP Foundations
**Focus:** 1D DP + 2D DP  
- Day 36: DP 1D – Problems 1–2  
- Day 37: DP 1D – Problem 3 + DP 2D – Problem 4  
- Day 38: DP 2D – Problems 5–6  
- Day 39: DP practice – mix Easy/Medium  
- Day 40: DP practice – hard problems  
- Day 41: Mixed DP practice  
- Day 42: Mock test – DP focus  

---

### Week 7 – Greedy & Heap
**Focus:** Greedy + Priority Queue  
- Day 43: Greedy – Problems 1–3  
- Day 44: Greedy – Problems 4–5  
- Day 45: Heap – Problems 1–2  
- Day 46: Heap – Problems 3–4  
- Day 47: Heap – Problem 5 + Greedy recap  
- Day 48: Mixed Heap & Greedy practice  
- Day 49: Mock test – Greedy/Heap  

---

### Week 8 – Bit Manipulation & Final Review
**Focus:** Bit manipulation + Full mocks  
- Day 50: Bit – Problems 1–3  
- Day 51: Bit – Problems 4–5  
- Day 52: Mixed Bit + Prefix Sum problems  
- Day 53: Mixed Graph + Heap problems  
- Day 54: Mixed DP + Greedy problems  
- Day 55: Full-length mock (4 problems, 90 mins)  
- Day 56: Final Review – all starred 🔥 problems  

---

## 🔗 Problem Lists by Pattern (LeetCode)
> For each pattern, start with Easy → Medium → Hard.

---

## ✅ Tips for Success
- **Focus on patterns**, not memorizing problems.
- **Revisit wrong problems** after 3–4 days.
- After Week 8, spend 1–2 weeks on **mock interviews**.

---
