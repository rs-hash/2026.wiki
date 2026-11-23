# Amazon Frontend: DSA Problems by Pattern (with P1 / P2 / P3 priority)

Every DSA problem from the earlier lists, grouped by the pattern that solves it. Each problem carries a priority tag: **P1** (must do first), **P2** (needed for the full loop), **P3** (polish and harder variants). LeetCode numbers are in brackets.

**How to use this**

1. **Sweep P1 across all patterns first** (about 55 problems). This gives you the full toolkit before depth.
2. Then sweep P2 across all patterns, then P3.
3. For each pattern, read the "Spot it" and "Core idea" lines, solve the first problem, then solve the rest without looking. The point is to recognize the pattern in a new problem within two minutes.
4. Log each problem: solved without hints (Y/N), time taken, and a revisit date 3-7 days later. Redo failures.

**Suggested pattern order:** 1 Hash map → 2 Prefix and running state → 3 Two pointers → 4 Sliding window → 5 Stack → 6 Linked list → 7 Binary search → 8-10 Trees → 11-12 Graphs → 13 Heap → 14 Backtracking → 15 DP → 16 Trie → 17 Intervals → 18 Greedy → 19-20 Union-Find and shortest path → 21 Matrix → 22 Design → 23 Frontend hybrids.

---

## 1. Hash map / set lookup and counting

**Spot it:** "have I seen this?", find a pair or complement, group equivalent items, count frequencies, need O(1) lookup. **Core idea:** store what you have seen (value to index, value to count, canonical key to list) so the search disappears.

- [ ] P1 · Two Sum (1)
- [ ] P1 · Contains Duplicate (217)
- [ ] P1 · Valid Anagram (242)
- [ ] P1 · Group Anagrams (49)
- [ ] P1 · Top K Frequent Elements (347), also heap pattern
- [ ] P1 · Longest Consecutive Sequence (128)
- [ ] P2 · Insert Delete GetRandom O(1) (380)
- [ ] P2 · Isomorphic Strings (205)
- [ ] P3 · Contiguous Array (525), prefix sum with a map

## 2. Prefix sum and running state (one pass)

**Spot it:** contiguous subarray, "best so far", cumulative sum, answer at position i depends on everything before or after it. **Core idea:** carry a small state (min so far, running sum, prefix and suffix products) so one pass replaces nested loops.

- [ ] P1 · Best Time to Buy and Sell Stock (121)
- [ ] P1 · Maximum Subarray (53), Kadane
- [ ] P1 · Product of Array Except Self (238)
- [ ] P1 · Subarray Sum Equals K (560), prefix sum plus map
- [ ] P2 · Maximum Product Subarray (152), track both min and max

## 3. Two pointers

**Spot it:** sorted input, pair or triplet conditions, in-place rearranging, palindrome or symmetric checks, merging two sorted sequences. **Core idea:** two indices move toward each other or in the same direction, and each move discards options safely.

- [ ] P1 · Valid Palindrome (125)
- [ ] P1 · Move Zeroes (283), read and write pointers
- [ ] P1 · 3Sum (15)
- [ ] P1 · Container With Most Water (11)
- [ ] P2 · Trapping Rain Water (42)
- [ ] P2 · Merge Sorted Array (88), fill from the back
- [ ] P2 · Longest Palindromic Substring (5), expand around center
- [ ] P2 · Palindromic Substrings (647)
- [ ] P2 · Longest Common Prefix (14)
- [ ] P3 · Rotate Array (189), reverse in three steps

## 4. Sliding window

**Spot it:** longest or shortest contiguous substring or subarray under a condition (all positive values, so a window can shrink). **Core idea:** expand the right edge, shrink the left edge while the window is invalid, track the best window. Use a map or counts for the window contents.

- [ ] P1 · Longest Substring Without Repeating Characters (3)
- [ ] P2 · Longest Repeating Character Replacement (424)
- [ ] P2 · Minimum Window Substring (76)
- [ ] P2 · Permutation in String (567)
- [ ] P2 · Find All Anagrams in a String (438)
- [ ] P2 · Minimum Size Subarray Sum (209)
- [ ] P2 · Sliding Window Maximum (239), monotonic deque

## 5. Stack and monotonic stack

**Spot it:** matching or nesting (brackets), "next greater / smaller element", undo behavior, evaluating expressions, nested structures like decode string. **Core idea:** push until you can resolve, pop when the current item resolves earlier ones. A monotonic stack keeps items in sorted order so each element is pushed and popped once (O(n)).

- [ ] P1 · Valid Parentheses (20)
- [ ] P1 · Min Stack (155)
- [ ] P1 · Daily Temperatures (739)
- [ ] P1 · Decode String (394)
- [ ] P2 · Largest Rectangle in Histogram (84)
- [ ] P2 · Basic Calculator II (227)
- [ ] P2 · Evaluate Reverse Polish Notation (150)
- [ ] P2 · Next Greater Element I and II (496, 503)
- [ ] P3 · Car Fleet (853)

## 6. Linked list pointer manipulation

**Spot it:** reverse, merge, reorder, detect a cycle, find the middle or the nth from the end. **Core idea:** use a dummy head for edge cases, fast and slow pointers for cycles and middles, and a prev / curr / next dance for reversal. Draw the pointers before coding.

- [ ] P1 · Reverse Linked List (206)
- [ ] P1 · Merge Two Sorted Lists (21)
- [ ] P1 · Linked List Cycle (141)
- [ ] P1 · Remove Nth Node From End (19)
- [ ] P1 · Add Two Numbers (2)
- [ ] P2 · Reorder List (143), find middle + reverse + merge
- [ ] P2 · Linked List Cycle II (142)
- [ ] P2 · Copy List with Random Pointer (138)
- [ ] P2 · Intersection of Two Linked Lists (160)
- [ ] P2 · Palindrome Linked List (234)
- [ ] P3 · Reverse Nodes in k-Group (25)

## 7. Binary search

**Spot it:** sorted or rotated sorted input, "minimum value such that...", O(log n) required, or a monotonic yes/no condition over a range. **Core idea:** keep a range where the answer lives and halve it. Binary search on the answer: guess a value, test feasibility, move left or right.

- [ ] P1 · Binary Search (704)
- [ ] P1 · Search in Rotated Sorted Array (33)
- [ ] P1 · Find Minimum in Rotated Sorted Array (153)
- [ ] P1 · Koko Eating Bananas (875), binary search on the answer
- [ ] P2 · Search a 2D Matrix (74)
- [ ] P2 · Find First and Last Position (34)
- [ ] P2 · Capacity to Ship Packages (1011), binary search on the answer
- [ ] P2 · Time Based Key-Value Store (981)
- [ ] P2 · Median of Two Sorted Arrays (4)

## 8. Tree DFS (recursion)

**Spot it:** depth, paths, subtree properties, comparing trees, anything defined in terms of left and right children. **Core idea:** solve for a node using the answers from its children (post-order), or pass state down (pre-order). Decide what the function returns, and whether the "answer" differs from what is returned (diameter, max path sum).

- [ ] P1 · Maximum Depth of Binary Tree (104)
- [ ] P1 · Invert Binary Tree (226)
- [ ] P1 · Diameter of Binary Tree (543)
- [ ] P1 · Lowest Common Ancestor of a Binary Tree (236)
- [ ] P2 · Same Tree (100)
- [ ] P2 · Subtree of Another Tree (572)
- [ ] P2 · Symmetric Tree (101)
- [ ] P2 · Balanced Binary Tree (110)
- [ ] P2 · Construct from Preorder and Inorder (105)
- [ ] P2 · Binary Tree Maximum Path Sum (124)
- [ ] P2 · Serialize and Deserialize Binary Tree (297)
- [ ] P2 · Path Sum II (113)
- [ ] P2 · Count Good Nodes (1448)
- [ ] P2 · Flatten Binary Tree to Linked List (114)
- [ ] P3 · Binary Tree Cameras (968)

## 9. Tree BFS (level order)

**Spot it:** level by level, right or left side view, shortest depth, zigzag. **Core idea:** queue; process one level at a time by taking the queue length at the start of each loop.

- [ ] P1 · Binary Tree Level Order Traversal (102)
- [ ] P1 · Binary Tree Right Side View (199)
- [ ] P2 · Binary Tree Zigzag Level Order (103)

## 10. Binary search tree

**Spot it:** the input is a BST, or ordering matters. **Core idea:** in-order traversal gives sorted order; pass min and max bounds down to validate; use ordering to go left or right.

- [ ] P1 · Validate Binary Search Tree (98)
- [ ] P1 · Kth Smallest Element in a BST (230)
- [ ] P2 · Lowest Common Ancestor of a BST (235)

## 11. Graph BFS / DFS (grids and adjacency lists)

**Spot it:** connected regions, islands, shortest path in an unweighted grid, spreading or infection over time, copying a graph. **Core idea:** visited set; DFS for "explore the region", BFS for "shortest steps" or "minutes". Multi-source BFS starts with all sources in the queue.

- [ ] P1 · Number of Islands (200)
- [ ] P1 · Clone Graph (133)
- [ ] P1 · Rotting Oranges (994), multi-source BFS
- [ ] P2 · Max Area of Island (695)
- [ ] P2 · Pacific Atlantic Water Flow (417)
- [ ] P2 · Surrounded Regions (130)
- [ ] P2 · Walls and Gates (286)
- [ ] P2 · Word Ladder (127)
- [ ] P2 · Shortest Path in Binary Matrix (1091)

## 12. Topological sort (dependencies)

**Spot it:** prerequisites, ordering with dependencies, "can all tasks finish", build order, detect a cycle in a directed graph. **Core idea:** compute in-degrees, start with nodes of in-degree 0, remove them and reduce their neighbors. If not all nodes are processed, there is a cycle.

- [ ] P1 · Course Schedule (207)
- [ ] P2 · Course Schedule II (210)
- [ ] P2 · Alien Dictionary (269)

## 13. Heap / priority queue (top K and streaming)

**Spot it:** top K, Kth largest or smallest, merging sorted streams, running median, always process the best item next. **Core idea:** a min-heap of size K keeps the K largest (O(n log k)); two heaps give a running median; a heap merges K sorted lists.

- [ ] P1 · Kth Largest Element in an Array (215)
- [ ] P1 · K Closest Points to Origin (973)
- [ ] P2 · Find Median from Data Stream (295)
- [ ] P2 · Task Scheduler (621)
- [ ] P2 · Top K Frequent Words (692)
- [ ] P2 · Merge k Sorted Lists (23)
- [ ] P3 · Reorganize String (767)
- [ ] P3 · Last Stone Weight (1046)
- [ ] P3 · Kth Largest Element in a Stream (703)
- [ ] P3 · Minimum Cost to Connect Sticks

## 14. Backtracking

**Spot it:** generate all combinations, subsets, permutations, or arrangements; "all possible"; constraints that prune choices. **Core idea:** choose, explore, un-choose. Define the state, the choices at each step, and the stopping condition. Sort and skip duplicates when the input has repeats.

- [ ] P1 · Subsets (78)
- [ ] P1 · Permutations (46)
- [ ] P1 · Combination Sum (39)
- [ ] P2 · Word Search (79)
- [ ] P2 · Generate Parentheses (22)
- [ ] P2 · N-Queens (51)
- [ ] P2 · Letter Combinations of a Phone Number (17)
- [ ] P2 · Subsets II (90)
- [ ] P2 · Permutations II (47)
- [ ] P2 · Combination Sum II (40)
- [ ] P2 · Palindrome Partitioning (131)
- [ ] P3 · Restore IP Addresses (93)

## 15. Dynamic programming

**Spot it:** count the ways, minimum or maximum cost, "can you reach / form", choices at each step that overlap in subproblems. **Core idea:** define dp\[i\] in words, write the recurrence, set base cases, then optimize space. Families: 1D linear (climb, rob), unbounded knapsack (coin change), 0/1 knapsack (partition subset), string DP (LCS, edit distance), grid DP (paths).

- [ ] P1 · Climbing Stairs (70)
- [ ] P1 · House Robber (198)
- [ ] P1 · Coin Change (322)
- [ ] P1 · Word Break (139)
- [ ] P2 · Longest Increasing Subsequence (300)
- [ ] P2 · House Robber II (213)
- [ ] P2 · Unique Paths (62)
- [ ] P2 · Minimum Path Sum (64)
- [ ] P2 · Longest Common Subsequence (1143)
- [ ] P2 · Edit Distance (72)
- [ ] P2 · Partition Equal Subset Sum (416)
- [ ] P2 · Decode Ways (91)
- [ ] P2 · Maximal Square (221)
- [ ] P3 · Coin Change II (518)
- [ ] P3 · Target Sum (494)
- [ ] P3 · Best Time to Buy and Sell Stock with Cooldown (309)
- [ ] P3 · Unique Paths II (63)

## 16. Trie (prefix tree)

**Spot it:** prefix search, autocomplete, dictionary of words, many words searched in a grid. **Core idea:** each node maps a character to a child and has an end-of-word flag. Prefix queries walk down in O(length). Store a list of top suggestions or use DFS from the prefix node.

- [ ] P1 · Implement Trie (208)
- [ ] P1 · Search Suggestions System (1268)
- [ ] P2 · Design Add and Search Words (211)
- [ ] P2 · Word Search II (212)
- [ ] P3 · Replace Words (648)

## 17. Intervals

**Spot it:** ranges, meetings, overlaps, merging or scheduling. **Core idea:** sort by start (or end for greedy selection), then sweep, comparing the current interval with the last one. For room counts, use a min-heap of end times or a sweep line over start and end events.

- [ ] P1 · Merge Intervals (56)
- [ ] P2 · Insert Interval (57)
- [ ] P2 · Non-overlapping Intervals (435)
- [ ] P2 · Meeting Rooms (252)
- [ ] P2 · Meeting Rooms II (253)
- [ ] P3 · Minimum Number of Arrows to Burst Balloons (452)
- [ ] P3 · Employee Free Time (759)

## 18. Greedy

**Spot it:** a local best choice that never needs to be undone, "minimum number of...", reach or cover problems. **Core idea:** prove (or convince yourself with an exchange argument) that the locally best choice is safe, then make it every step. If you can find a counterexample, use DP.

- [ ] P2 · Jump Game (55)
- [ ] P2 · Partition Labels (763)
- [ ] P3 · Jump Game II (45)

## 19. Union-Find (disjoint sets)

**Spot it:** group items into connected components, detect a cycle in an undirected graph, merge groups dynamically. **Core idea:** `find` with path compression and `union` by rank. If two nodes already share a root when you try to join them, there is a cycle.

- [ ] P2 · Number of Connected Components in an Undirected Graph (323)
- [ ] P2 · Redundant Connection (684)
- [ ] P2 · Graph Valid Tree (261)
- [ ] P3 · Accounts Merge (721)

## 20. Shortest path in weighted graphs

**Spot it:** edges have weights or costs; "minimum time or cost to reach". **Core idea:** Dijkstra with a min-heap for non-negative weights; limit the number of stops by tracking the state (node, stops used).

- [ ] P2 · Network Delay Time (743)
- [ ] P3 · Cheapest Flights Within K Stops (787)

## 21. Matrix and in-place array manipulation

**Spot it:** rotate, spiral, zero out rows and columns, transform a grid with O(1) extra space. **Core idea:** use boundaries (top, bottom, left, right), transpose plus reverse for rotation, and reuse the first row and column as markers.

- [ ] P2 · Spiral Matrix (54)
- [ ] P2 · Rotate Image (48)
- [ ] P2 · Set Matrix Zeroes (73)

## 22. Design / data structure design

**Spot it:** "design a cache, counter, limiter, iterator", operations that must each be O(1) or O(log n). **Core idea:** combine structures: hash map + doubly linked list (LRU), hash map + frequency lists (LFU), hash map + array (random access), queue or deque with timestamps (rate limiting).

- [ ] P1 · LRU Cache (146)
- [ ] P2 · LFU Cache (460)
- [ ] P2 · Design Hit Counter (362)
- [ ] P2 · Logger Rate Limiter (359)
- [ ] P2 · Flatten Nested List Iterator (341)
- [ ] P3 · Design Twitter (355)
- [ ] P3 · Design Underground System (1396)
- [ ] P3 · Snapshot Array (1146)

## 23. Frontend + DSA hybrids

**Spot it:** a UI task where the data shape decides the solution: nested data, DOM traversal, search, ordering, grids. **Core idea:** pick the data structure first (map by id, stack, Trie, queue), build the data, then render. Keep data logic separate from rendering and state the complexity of each step.

- [ ] P1 · Flat array with `parentId` to nested tree to rendered nested list (recursive)
- [ ] P1 · Same tree render with an explicit stack (no recursion)
- [ ] P1 · `getElementsByClassName` by DOM traversal
- [ ] P1 · Lowest common ancestor of two DOM nodes
- [ ] P1 · Build DOM from JSON and serialize DOM to JSON
- [ ] P1 · Autocomplete backed by a Trie with top-K suggestions
- [ ] P1 · Group, count, and sort product data in one pass (facets)
- [ ] P1 · Undo and redo with two stacks
- [ ] P1 · Format a minified HTML string with a stack
- [ ] P2 · File explorer search that keeps ancestors of matches
- [ ] P2 · Checkbox tree with tri-state parents
- [ ] P2 · Virtual DOM diff and patch (basic)
- [ ] P2 · Masonry layout with a min-heap of column heights
- [ ] P2 · Virtualized list with variable heights (prefix sums + binary search)
- [ ] P2 · Calendar day view with overlapping events (interval sweep)
- [ ] P2 · Minesweeper reveal with flood fill
- [ ] P2 · Task list with a valid order and cycle detection (topological sort)
- [ ] P2 · Tic-tac-toe win check generalized to N x N in O(1) per move
- [ ] P3 · Spreadsheet cells with a dependency graph and cycle detection
- [ ] P3 · Game of Life, Snake (deque), maze path finder with BFS
- [ ] P3 · Leaderboard with live rank updates
- [ ] P3 · Diff two lists and show added, removed, and moved items

---

## Quick pattern recognition cheat sheet

- Pair or complement lookup, grouping, counting → **hash map or set**
- Contiguous subarray with exact sum, negatives allowed → **prefix sum + map**
- Contiguous window under a condition, positives only → **sliding window**
- Sorted input, pairs, in place → **two pointers**
- Matching, nesting, next greater → **stack**
- Reverse, cycle, middle → **linked list pointers (fast and slow)**
- Sorted, or "minimum X such that..." → **binary search**
- Tree properties → **DFS**; levels → **BFS**
- Regions, shortest steps unweighted → **graph BFS / DFS**
- Prerequisites → **topological sort**
- Top K, streaming, merge sorted → **heap**
- All combinations, subsets, permutations → **backtracking**
- Count ways, min or max with overlapping subproblems → **DP**
- Prefix search → **trie**
- Ranges and overlaps → **sort + sweep**
- Connected groups, cycle in undirected graph → **union-find**
- Weighted shortest path → **Dijkstra**
