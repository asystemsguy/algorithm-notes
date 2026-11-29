# Algorithm Patterns

Study notes for coding-interview patterns, organized one note per AlgoMonster core-pattern section.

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

## Notes

| Note | Covers |
| --- | --- |
| Binary Search | vanilla, first/last occurrence, boundary search, rotated min/target, real-valued, exponential |
| Two Pointers | same direction, opposite direction, sliding window, prefix sums, cycle finding |
| Depth First Search | tree recursion, carry-down vs return-up, BST operations, reconstruct, serialize, LCA |
| Breadth First Search | level order, zigzag, right side view, min depth, graph/grid BFS |
| Graph | shortest path, clone, matrix-as-graph, implicit graphs, topological sort, Dijkstra |
| Backtracking | the state-space template, pruning, extra state, aggregation, memoization, dedup, subsets |
| Heap | bounded top-k heap, k-way merge, two heaps, heap mechanics |
| Dynamic Programming Patterns | warmup, constant transition, grid, dual-sequence, knapsack, interval, tree, topological, bitmask |
| Union Find | find/union, path compression + rank, components, islands, accounts, reverse union find |
| Trie | insert/search, prefix count, autocomplete, wildcard search, word search II |
| Intervals | merge, insert, meeting rooms, removals, arrows, partition labels |
| Monotonic Stack | next greater, daily temperatures, window maximum, largest rectangle |
| Greedy | gas station, jump games, assign cookies, earliest-end interval greedy |

## Reading

- Plain Markdown; written for Obsidian, where fences fold with their parent bullets.
- Traces are ASCII diagrams inside `text` fences — trees for branching state spaces, step logs for linear scans.
- Code is pseudocode-adjacent (AlgoMonster style): it favors the shape of the algorithm over language boilerplate.

## Coverage

Covers AlgoMonster's core-pattern sections (plus arithmetic essentials each note needs). Not covered: company OA lists, segment trees, and the rare "academic" algorithms AlgoMonster itself flags as near-zero interview ROI.
