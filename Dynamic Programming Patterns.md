- Tier: core

- ***What changed from Backtracking***
	- The problem changed:
		- the ask flips from "list every valid answer" to one number: how many, cheapest, longest (LC 70, LC 322)
		- the same decisions keep recurring → the tree has overlapping subtrees, not disjoint leaves
		- a state is now the parameters that reach it, `(i, cap)` or `(mask, last)`, not the path taken
		- no collector is needed: one value per state, so no `path[:]` copies
	- The solution changed:
		- drop the undo — a DP state is read, never mutated, so there is nothing to restore on the way out
		- drop the leaf append: each state RETURNS its value to the caller instead of recording a path
		- add a memo keyed by the full state → a repeat becomes a dict hit instead of a whole subtree (LC 329)
		- flatten that memo into a table read in dependency order, small states first (LC 62, LC 322)
	- One-line delta: **backtracking pays once per path; DP pays once per state, however many paths reach it.**

- ***The One Template***
	- Every DP problem is the same 3 moves:
		- define the state → parameters that fully identify a subproblem
		- write the transition → how a state combines smaller states
		- set the base cases → smallest states answered directly
	- Two ways to run one recurrence:
		- top-down → recursion + memo → order doesn't matter
		- bottom-up → tabulation → fill in dependency order
		- memoized recursion top-down == tabulation bottom-up → same table, different fill order
			```python
			def climb(n, memo):
			    if n in memo:                 # already solved → return cache
			        return memo[n]
			    if n <= 2:                    # base case
			        return n
			    memo[n] = climb(n - 1, memo) + climb(n - 2, memo)   # transition
			    return memo[n]
			```
	- The knobs per family:
		- warmup → `dp[i]` from 1-2 fixed priors
		- constant transition → take or skip, fixed lookback
		- grid → `dp[r][c]` from top/left
		- dual-sequence → `dp[i][j]`, match takes the diagonal
		- non-constant → `dp[i]` scans ALL priors
		- knapsack 0/1 → `(i, cap)`, take or skip, cap backwards
		- unbounded knapsack → same state, cap forwards
		- weight+value → same state, max value under cap
		- interval → `dp[i][j]` over subarrays, by length
		- tree → post-order (take, skip) per node
		- topological → memo over a DAG, dependencies first
		- bitmask → `dp[mask]` over visited sets
	- Backtracking + memo on repeated states = DP (see [[Backtracking]])
		- brute-force tree repeats states → cache them → tree collapses
	- The hard part is the recurrence → the code is bookkeeping

- ***Warmup***
	- Solves: count ways or values where each state depends on 1-2 fixed priors
	- Problem: Climbing Stairs (LC 70) — given `n` steps and moves of 1 or 2, return the number of ways to reach the top.
	- Sample: `n = 5` → 8 ✅.
	- Code:
		```python
		def climb_stairs(n):
		    if n <= 2:
		        return n
		    dp = [0] * (n + 1)
		    dp[1], dp[2] = 1, 2                 # base cases
		    for i in range(3, n + 1):
		        dp[i] = dp[i - 1] + dp[i - 2]  # transition
		    return dp[n]
		```
	- Why: each step count is the sum of the two counts below it — Fibonacci in disguise.
	- How: state `dp[i]` = ways to reach step i; transition `dp[i] = dp[i-1] + dp[i-2]`; fill 3..n so both priors exist.
	- Trace — every cell reads two finished priors:
		```text
		i     1  2  3  4  5
		dp[i] 1  2  3  5  8 ✅
		```
	- Tribonacci (LC 1137): same shape, three priors → `dp[i] = dp[i-1] + dp[i-2] + dp[i-3]`.
	- Space: only 2 priors → keep two variables, O(1).

- ***Constant Transition***
	- Solves: take-or-skip chains where each state looks back a fixed few
	- House Robber (LC 198):
		- Problem: given non-negative amounts in a row, return the max sum you can rob without taking two adjacent houses.
		- Sample: `v = [2,7,9,3,1]` → 12 ✅ (`2 + 9 + 1`).
		- Code:
			```python
			def rob(v):
			    n = len(v)
			    if n == 1:
			        return v[0]
			    dp = [0] * n
			    dp[0], dp[1] = v[0], max(v[0], v[1])
			    for i in range(2, n):
			        dp[i] = max(dp[i - 1], dp[i - 2] + v[i])   # skip or take
			    return dp[-1]
			```
		- Why: each house only cares about the previous two decisions — take it or skip it.
		- How: state `dp[i]` = best loot up to house i; transition `max(dp[i-1], dp[i-2] + v[i])`; fill left to right.
		- Trace:
			```text
			v     2   7   9   3   1
			dp    2   7  11  11  12 ✅
			```
	- Min Cost Climbing Stairs (LC 746):
		- Problem: given a cost per step, return the min cost to reach the top, starting at step 0 or 1.
		- Sample: `cost = [10,15,20]` → 15 ✅.
		- Code:
			```python
			def min_cost_climbing_stairs(cost):
			    n = len(cost)
			    dp = [0] * n
			    dp[0], dp[1] = cost[0], cost[1]            # base cases
			    for i in range(2, n):
			        dp[i] = cost[i] + min(dp[i - 1], dp[i - 2])   # pay + cheaper prior
			    return min(dp[n - 1], dp[n - 2])           # top = past the last step
			```
		- Why: the cost of reaching a step depends on the two steps below it.
		- How: `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`; answer `min(dp[n-1], dp[n-2])`.
		- Trace:
			```text
			cost  10  15  20
			dp    10  15  30
			answer min(dp[1], dp[2]) = 15 ✅
			```
	- Min Cost For Tickets (LC 983):
		- Problem: given travel days and the costs of 1-, 7-, and 30-day passes, return the min cost to cover every travel day.
		- Sample: `days = [1,4,6,7,8]`, `costs = [2,7,15]` → 9 ✅.
		- Code:
			```python
			def min_cost_tickets(days, costs):
			    last = days[-1]
			    travel = set(days)
			    dp = [0] * (last + 1)
			    for d in range(1, last + 1):
			        if d not in travel:
			            dp[d] = dp[d - 1]                  # no trip → copy yesterday
			            continue
			        dp[d] = min(dp[max(0, d - 1)] + costs[0],   # clamp to 0
			                    dp[max(0, d - 7)] + costs[1],
			                    dp[max(0, d - 30)] + costs[2])
			    return dp[last]
			```
		- Why: one pass covers a fixed window, so each travel day looks back 1, 7, or 30 days.
		- How:
			- `dp[d] = min(dp[d-1] + c1, dp[d-7] + c7, dp[d-30] + c30)`
			- fill days forward; non-travel days copy the day before
			- clamp a negative index to 0
		- Trace:
			```text
			d      1  2  3  4  5  6  7  8
			dp[d]  2  2  2  4  4  6  7  9 ✅
			```
	- Constant lookback → O(1) per state → O(n) total.

- ***Grid***
	- Solves: best value or count over a path through a matrix
	- Problem: Min Path Sum (LC 64) — given an m×n grid of costs, return the min sum from top-left to bottom-right.
		- moves: right or down only
	- Sample: `g = [[1,3],[2,4]]` → 7 ✅ (`1 → 2 → 4`).
	- Code:
		```python
		def min_path_sum(g):
		    rows, cols = len(g), len(g[0])
		    dp = [[0] * cols for _ in range(rows)]
		    dp[0][0] = g[0][0]
		    for c in range(1, cols):          # first row: only a left parent
		        dp[0][c] = dp[0][c - 1] + g[0][c]
		    for r in range(1, rows):          # first col: only a top parent
		        dp[r][0] = dp[r - 1][0] + g[r][0]
		    for r in range(1, rows):
		        for c in range(1, cols):
		            dp[r][c] = g[r][c] + min(dp[r - 1][c], dp[r][c - 1])
		    return dp[-1][-1]
		```
	- Why: every cell's best path arrives from either the top or the left, so one pass fills the table.
	- How:
		- state `dp[r][c]` = answer for the subgrid ending at (r, c)
		- transition: cell + best of top/left
		- fill row 0 and col 0 first (they have ONE parent), then row-major
	- Trace:
		```text
		g = [[1,3],
		     [2,4]]

		dp:
		1  4
		3  7 ✅
		```
	- Space: row r needs only row r-1 → roll to one row.
	- Variants:
		- Unique Paths (LC 62) → `dp[r][c] = dp[r-1][c] + dp[r][c-1]` count ways
		- with obstacles (LC 63) → obstacle cell → 0 ways
		- Min Path Sum (LC 64) → `+ min(top, left)`
		- Maximal Square (LC 221) → `1 + min(top, left, diag)` side length
		- Triangle (LC 120) → bottom-up → `t[i][j] + min(dp[j], dp[j+1])`
		- Dungeon Game (LC 174) → forward DP fails → go from the END
			- needed health per cell → `max(1, min(right, down) - cell)`
			- BOTH children + a sign flip → trips people
	- Deep dive: [[GridDP]] in the vault's DP folder

- ***Dual-Sequence***
	- Solves: problems over TWO strings at once
	- LCS (LC 1143):
		- Problem: given two strings, return the length of their longest common subsequence.
		- Sample: `s = "abc"`, `t = "ac"` → 2 ✅.
		- Code:
			```python
			def lcs(s, t):
			    m, n = len(s), len(t)
			    dp = [[0] * (n + 1) for _ in range(m + 1)]
			    for i in range(1, m + 1):
			        for j in range(1, n + 1):
			            if s[i - 1] == t[j - 1]:        # match → diagonal
			                dp[i][j] = dp[i - 1][j - 1] + 1
			            else:                           # else → neighbors
			                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
			    return dp[m][n]
			```
		- Why: the answer for two prefixes depends only on their last characters and the prefixes before them.
		- How:
			- state `dp[i][j]` = LCS of `s[:i]` and `t[:j]`
			- match → take the diagonal `dp[i-1][j-1] + 1`
			- else → `max(top, left)`
			- fill row-major; row/col 0 stay 0 (empty prefix)
		- Trace:
			```text
			        ""   a   c
			""       0   0   0
			a        0   1   1
			b        0   1   1
			c        0   1   2 ✅
			```
	- Variants:
		- Edit Distance (LC 72) → `min(diag, top, left) + 1`
		- Distinct Subsequences (LC 115) → count → match adds diag
		- Delete String / Shortest Common Supersequence → same state
	- O(mn) states × O(1) each → O(mn) time, O(mn) space.

- ***Non-constant Transition***
	- Solves: each state scans a VARIABLE number of priors, not a fixed few
	- LIS (LC 300):
		- Problem: given an integer array, return the length of the longest strictly increasing subsequence.
		- Sample: `a = [3,1,2,4]` → 3 ✅ (`1,2,4`).
		- Code:
			```python
			def lis(a):
			    n = len(a)
			    dp = [1] * n                  # alone → run of length 1
			    for i in range(1, n):
			        for j in range(i):        # scan ALL priors
			            if a[j] < a[i]:
			                dp[i] = max(dp[i], dp[j] + 1)
			    return max(dp)
			```
		- Why: the best run ending at `i` can extend any earlier smaller value, so the lookback length varies.
		- How: state `dp[i]` = longest run ending at i; transition `1 + max(dp[j])` over `j < i` with `a[j] < a[i]`; fill left to right.
		- Trace:
			```text
			a     3  1  2  4
			dp    1  1  2  3 ✅
			```
		- No valid prior → `dp[i] = 1` → start a new run.
	- O(n) work per state → O(n²) total.
	- Speedup: patience trick → O(n log n) (see [[Binary Search]])
		- keep a tails array → binary search where each card lands
	- Same family: Partition Array for Maximum Sum, Largest Divisible Subset, Divisor Game
	- Deep dive: [[Dynamic Number of Subproblems]] in the vault's DP folder

- ***Knapsack 0/1***
	- Solves: pick items under a budget → each item used at most once
	- Subset Sum (LC 416):
		- Problem: given positive integers, return whether they can be split into two subsets of equal sum.
		- Sample: `a = [1,2,3]` → true ✅ (`1+2` vs `3`).
		- Code:
			```python
			def can_partition(a):                  # LC 416
			    total = sum(a)
			    if total % 2:
			        return False
			    target = total // 2
			    dp = [False] * (target + 1)
			    dp[0] = True                        # empty subset makes 0
			    for w in a:
			        for cap in range(target, w - 1, -1):   # BACKWARDS
			            dp[cap] = dp[cap] or dp[cap - w]
			    return dp[target]
			```
		- Why: each item is take-once-or-skip, and the only thing carried forward is which capacities are reachable.
		- How:
			- state `(i, cap)` → answer using items up to i with capacity cap
			- skip → keep `dp[i-1][cap]`; take → `dp[i-1][cap - w[i]]` plus the item's gain
			- one-D trick: keep `dp[cap]` and iterate cap BACKWARDS → reads pre-update values → no reuse
		- Trace — `a = [1,2,3]`, target 3:
			```text
			cap        0  1  2  3
			start      T  F  F  F
			after w=1  T  T  F  F
			after w=2  T  T  T  T
			after w=3  T  T  T  T ✅
			```
	- Variants:
		- weight-only knapsack → feasibility with a weight X
		- Target Sum (LC 494) → count ways → same loop, add counts

- ***Unbounded Knapsack***
	- Solves: reusable items → coins, squares, unlimited copies
	- Coin Change (LC 322):
		- Problem: given coin denominations and an amount, return the fewest coins that sum to it, or -1 if impossible.
		- Sample: `coins = [1,2,5]`, `amount = 4` → 2 ✅ (`2+2`).
		- Code:
			```python
			def coin_change(coins, amount):
			    dp = [float('inf')] * (amount + 1)
			    dp[0] = 0                            # nothing costs nothing
			    for a in range(1, amount + 1):
			        for c in coins:
			            if c <= a:
			                dp[a] = min(dp[a], dp[a - c] + 1)   # one coin + rest
			    return dp[amount] if dp[amount] != float('inf') else -1
			```
		- Why: coins can be reused, so a state may build on a smaller amount solved in the same pass.
		- How: state `dp[a]` = fewest coins for amount a; transition `1 + min(dp[a-c])`; iterate amounts FORWARDS so a coin can repeat.
		- Trace:
			```text
			a      0  1  2  3  4
			dp[a]  0  1  1  2  2 ✅
			```
	- One change from 0/1: iterate cap FORWARDS → smaller caps updated this round → reuse allowed.
	- Counting ways (LC 518): coins loop OUTER → combinations.
		- amount outer instead → counts permutations → wrong.
	- Perfect Squares (LC 279): coins are 1, 4, 9, ...

- ***Knapsack Weight+Value***
	- Solves: maximize VALUE under a weight cap → the classic knapsack
	- Problem: given `(weight, value)` items and a weight cap, return the max total value of a subset that fits.
	- Sample: `items = [(2,3),(3,4),(4,5)]`, `cap = 5` → 7 ✅ (`(2,3) + (3,4)`).
	- Code:
		```python
		for w, v in items:
		    for cap in range(cap_max, w - 1, -1):   # 0/1 → BACKWARDS
		        dp[cap] = max(dp[cap], dp[cap - w] + v)
		```
	- Why: each item is still take-once-or-skip; only the gain changes, from reachable to value.
	- How:
		- state `dp[cap]` = best value at that capacity
		- transition `dp[cap] = max(dp[cap], dp[cap-w] + v)`
		- 0/1 → cap BACKWARDS, so each item is used once
	- Trace:
		```text
		cap        0  1  2  3  4  5
		start      0  0  0  0  0  0
		w2 v3      0  0  3  3  3  3
		w3 v4      0  0  3  4  4  7
		w4 v5      0  0  3  4  5  7 ✅
		```
	- Bounded knapsack (limited copies) → one extra loop over copies.
		- per copy → still a backwards pass → no reuse across copies.

- ***Interval***
	- Solves: answers over SUBARRAYS → palindromes, range games
	- Longest Palindromic Subsequence (LC 516):
		- Problem: given a string, return the length of its longest palindromic subsequence.
		- Sample: `s = "cbbd"` → 2 ✅ (`bb`).
		- Code:
			```python
			def lps(s):                              # LC 516
			    n = len(s)
			    dp = [[0] * n for _ in range(n)]
			    for i in range(n):
			        dp[i][i] = 1                        # single char
			    for length in range(2, n + 1):          # by LENGTH → small first
			        for i in range(n - length + 1):
			            j = i + length - 1
			            if s[i] == s[j]:                 # ends match → inner + 2
			                dp[i][j] = dp[i + 1][j - 1] + 2
			            else:                            # drop an end
			                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])
			    return dp[0][n - 1]
			```
		- Why: a palindrome's two ends decide the inner range, so the state is a range, not a prefix.
		- How:
			- state `dp[i][j]` = LPS length in `s[i..j]`
			- ends match → `dp[i+1][j-1] + 2`
			- else → `max(dp[i+1][j], dp[i][j-1])`
			- iterate by LENGTH → smaller intervals first
		- Trace:
			```text
			     0  1  2  3
			0    1  1  2  2 ✅
			1       1  2  2
			2          1  1
			3             1
			```
	- Palindromic Substrings (LC 647) → same recurrence → count trues.
	- Coin Game → take an end → opponent takes best → min-max flavor.

- ***Tree***
	- Solves: choices on tree nodes → children constrain the parent
	- Problem: House Robber III (LC 337) — given a tree of house values, return the max sum you can rob.
		- constraint: no node together with its direct child
	- Sample: root `3`, children `2` and `3`, and a child `3` under the right `3` → 6 ✅ (`3 + 3`).
	- Code:
		```python
		def rob_tree(root):
		    def dfs(node):                      # post-order
		        if not node:
		            return (0, 0)                # (take, skip)
		        left, right = dfs(node.left), dfs(node.right)
		        take = node.val + left[1] + right[1]   # children skipped
		        skip = max(left) + max(right)           # children free
		        return (take, skip)
		    return max(dfs(root))
		```
	- Why: a node's best depends on whether its children were robbed, so each subtree returns both options.
	- How: state per node = `(take, skip)`; `take = val + left.skip + right.skip`, `skip = max(left) + max(right)`; post-order.
	- Trace:
		```text
		        3
		       / \
		      2   3
		           \
		            3

		leaf 2   → (take 2, skip 0)
		leaf 3   → (take 3, skip 0)
		node 3   → take 3 + 0 = 3
		         → skip max(3, 0) = 3
		root 3   → take 3 + 0 + 3 = 6 ✅
		         → skip 2 + 3 = 5
		```
	- The pair IS the state → no extra memo needed.
	- `skip` lets each child still be taken → no adjacency pollution.

- ***Topological***
	- Solves: longest/shortest chains over an implicit DAG
	- Longest Increasing Path in a Matrix (LC 329):
		- Problem: given an m×n matrix, return the length of the longest strictly increasing path moving in 4 directions.
		- Sample: `m = [[1,2],[3,4]]` → 3 ✅ (`1 → 2 → 4`).
		- Code:
			```python
			def longest_path(m):
			    memo = {}
			    def dfs(r, c):
			        if (r, c) in memo:             # cell already solved
			            return memo[(r, c)]
			        best = 1
			        for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
			            nr, nc = r + dr, c + dc
			            ok = 0 <= nr < len(m) and 0 <= nc < len(m[0])
			            if ok and m[nr][nc] > m[r][c]:
			                best = max(best, 1 + dfs(nr, nc))
			        memo[(r, c)] = best
			        return best
			    return max(dfs(r, c) for r in range(len(m)) for c in range(len(m[0])))
			```
		- Why: strictly increasing edges can never cycle, so the grid is a DAG and each cell has one answer.
		- How:
			- state `memo[(r,c)]` = longest path starting there
			- transition `1 + best` over larger neighbors
			- recursion supplies the dependency order
		- Trace:
			```text
			1 → 2
			↓   ↓
			3 → 4

			dfs(4) = 1
			dfs(2) = 1 + dfs(4) = 2
			dfs(3) = 1 + dfs(4) = 2
			dfs(1) = 1 + max(2, 2) = 3 ✅
			```
	- Edges → strictly increasing neighbor cells.
	- Same trick: Longest String Chain → edge = add one char.

- ***Bitmask***
	- Solves: order-dependent choices over a small set → TSP-style
	- Problem: given `n` items and the cost of adding each unvisited one, return the cheapest total cost to visit all of them.
	- Sample: `n = 2`, every `step_cost = 1` → total cost 2 ✅.
	- Code:
		```python
		dp = [float('inf')] * (1 << n)     # one state per visited-set
		dp[0] = 0
		for mask in range(1 << n):
		    for nxt in range(n):
		        if not mask & (1 << nxt):  # nxt unvisited → add it
		            new = mask | (1 << nxt)
		            dp[new] = min(dp[new], dp[mask] + step_cost)
		return dp[(1 << n) - 1]            # all bits set = all visited
		```
	- Why: only the visited SET matters, so order collapses into one bitmask state.
	- How:
		- state `dp[mask]` = best cost for that visited set
		- transition: add one unvisited bit → `dp[mask | (1 << nxt)]`
		- iterate masks in increasing order → any new mask comes later
	- Trace:
		```text
		n = 2, step_cost = 1

		mask 00 → add item 0 → 01 = 1
		        → add item 1 → 10 = 1
		mask 01 → add item 1 → 11 = 2 ✅
		mask 10 → add item 0 → 11 = 2 ✅
		```
	- State: set of visited items packed as bits → `dp[mask]`.
	- `n!` brute force → `2^n` states.
	- Only viable for n ≤ ~20 → states blow up past that.

- ***When to reach for DP***
	- "min/max/count ways" + a sequence of choices
	- "is it possible" + repeated decisions
	- brute force repeats the same states → memo them
	- greedy can't prove itself → counterexample → DP (see [[Greedy]])
	- budget/capacity + items → knapsack
	- two strings in the statement → dual-sequence
	- substring/subarray answer → interval
	- grid + move right/down → grid DP

- ***Gotchas***
	- memo key must capture the FULL state → a missing variable = wrong cache hits
	- knapsack loop direction: backwards = 0/1, forwards = unbounded
	- answer index: `dp[n]` vs `dp[n-1]` → check the fencepost
	- Dungeon-style: forward DP fails → from the end, both children, sign flip
	- initializing `dp[0]` wrong → poisons the whole table
	- counting combinations → coins outer, else you count permutations
	- interval: skip the length loop → reads unfinished states
	- unreachable base case → half the table stays garbage

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Fixed lookback | fill left to right; each state reads 1-2 priors | sum vs take-or-skip | 70, 198, 746, 983, 1137 |
| Grid | cell + best of top/left, row-major | which neighbors feed the cell | 62, 63, 64, 120, 174, 221 |
| Dual-sequence | match → diagonal, else neighbors | the two prefixes | 72, 115, 1143 |
| Non-constant lookback | 1 + best over every prior | the valid prior set | 300 |
| Knapsack | take or skip under a cap | cap loop: backwards 0/1, forwards reuse | 416, 494, 322, 518, 279, weight+value |
| Interval | grow by length; ends inward | the range [i, j] | 516, 647 |
| Tree | post-order returns (take, skip) | the child pair | 337 |
| Topological (DAG) | 1 + best successor; recursion orders it | the DAG edges | 329, Longest String Chain |
| Bitmask | add one unvisited bit; masks in order | the visited set as bits | TSP-style, n ≤ ~20 |

- Invariants that never change:
	- state → transition → base case, in that order
	- top-down and bottom-up are one recurrence
	- dependencies first → small states feed large ones
	- memo key covers the FULL state
	- a dp cell answers for exactly its state, nothing more
