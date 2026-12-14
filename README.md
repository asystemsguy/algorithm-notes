# Algorithm Patterns

Study notes for coding-interview patterns, organized one note per AlgoMonster section and split into **core** and **advanced** tiers.

Each problem block follows the same six-part format:

| Part | What it holds |
| --- | --- |
| **Problem** | one sentence — given …, return … |
| **Sample** | a tiny input → expected output |
| **Code** | the implementation, one construct per fence |
| **Why** | why this pattern applies here |
| **How** | the mechanics — state, move rule, prune/memo key |
| **Trace** | a hand-verified ASCII tree or step log |

Concept sections around the blocks cover recognition triggers, gotchas, a quick-reference table, and the invariants that never change.

**Tiers.** Core = the patterns AlgoMonster's own stats put at the top of interview frequency (its Core Patterns course, plus sorting as a foundation). Advanced = its Advanced Data Structures and Miscellaneous buckets — lower frequency, higher setup cost.

## Core patterns

| Note | Covers |
| --- | --- |
| Binary Search | vanilla, first/last occurrence, boundary search, rotated min/target, real-valued, exponential, peak of mountain, newspapers (split-minimax) |
| Two Pointers | same direction, opposite direction, two sorted arrays (teleporter), cycle finding |
| Sliding Window | fixed size, longest, shortest, anagrams, consecutive cards, minimum window substring |
| Prefix Sums | prefix array, range-sum queries, subarray sum = k, product except self, 2D rectangle sums |
| Depth First Search | tree recursion, carry-down vs return-up, BST operations, reconstruct, serialize, LCA |
| Breadth First Search | level order, zigzag, right side view, min depth, graph/grid BFS |
| Backtracking | state-space template, pruning, extra state, aggregation, memoization, dedup, subsets |
| Graph | shortest path, clone, matrix-as-graph, implicit graphs, topological sort (unique order, parallel tasks), Dijkstra |
| Heap | bounded top-k heap, k-way merge, two heaps, heap mechanics |
| Dynamic Programming Patterns | warmup, constant transition, grid, dual-sequence, knapsack, interval, tree, topological, bitmask |
| Intervals | merge, insert, meeting rooms, removals, arrows, partition labels |
| Monotonic Stack | next greater, daily temperatures, window maximum, largest rectangle |
| Sorting | merge sort, quick sort, custom comparators |

## Advanced patterns

| Note | Covers |
| --- | --- |
| Union Find | find/union, path compression + rank, components, islands, accounts, reverse union find |
| Trie | insert/search, prefix count, autocomplete, wildcard search, word search II |
| Segment Tree | build / query / update, range max |
| Data Structure Design | LRU cache (hashmap + doubly linked list) |
| Stack | min stack, basic calculator |
| Tree Traversal Without Recursion | iterative inorder / preorder / postorder, closest BST values II |
| Divide and Conquer | skyline, count of smaller numbers after self |
| Line Sweep | event sweep, rectangle union area |
| Math | sieve of Eratosthenes, nth prime |
| Matrix | sparse multiplication, row compression |
| Greedy | gas station, jump games, assign cookies, earliest-end interval greedy |

## Reading

- Each note opens with **What changed from <previous pattern>**: the problem delta, the solution delta, and one line naming the trade.
- Plain Markdown; written for Obsidian, where fences fold with their parent bullets.
- Traces are ASCII diagrams inside `text` fences — trees for branching state spaces, step logs for linear scans.
- Code is pseudocode-adjacent (AlgoMonster style): it favors the shape of the algorithm over language boilerplate.

## Coverage

Covers AlgoMonster's core-pattern sections plus the advanced data structures (union-find, trie, segment tree, LRU) and the miscellaneous pattern sections (intervals, stacks, divide & conquer, line sweep, math, matrix, sorting, greedy). Excludes company OA lists, speedruns, and the "academic" algorithms AlgoMonster itself flags as near-zero interview ROI (minimum spanning tree, Bellman-Ford).
