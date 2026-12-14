- Tier: core

- ***What changed from Depth First Search***
	- The problem changed:
		- DFS is handed a tree; backtracking has to build one — edges are generated while recursing
		- a state is the path so far, a choice is an edge, and every leaf is a complete answer
		- the output is the list of all paths, not one aggregate value returned up
		- inputs stay small (n ≤ ~20) because the state tree grows as 2^n or n!
	- The solution changed:
		- the same recursion, wrapped in choose → explore → unchoose, with the undo in the same frame
		- one shared mutable `path` list rides along, plus a `start` index that only moves forward
		- the return is dropped: leaves do `res.append(path.copy())`, and nothing is combined on the way up
		- `is_valid(choice)` prunes before recursing, and a memo key must cover the FULL state
		- `used[]` is per-branch state — set before the call, cleared after it
	- One-line delta: **DFS folds the tree into one returned value; backtracking keeps one path and copies it at every leaf.**

- ***The One Template***
	- Solves: "generate all / list every way" problems — walk the state tree and record the leaves
	- Backtracking == DFS over a STATE TREE
		- each node = a state: the path built so far
		- each edge = one choice
		- leaves = complete answers
		- the tree is not given → edges and nodes are generated while recursing
		- AlgoMonster calls it the state-space tree
		- see [[Depth First Search]]
	- Every pattern in this note uses the same skeleton
	- Only 4 things change:
		- what a choice is → get_edges
		- when to stop → is_leaf
		- what state to carry → `path`, `start`, extras
		- what to do at a leaf → report, count, or best
	- Code:
		```python
		def dfs(start, path):
		    if is_leaf(start):             # base case
		        res.append(path.copy())   # record a COPY, not the live path
		        return
		    for choice in get_edges(start):
		        if not is_valid(choice):  # prune branches that can't succeed
		            continue
		        path.append(choice)        # choose
		        dfs(start + 1, path)       # explore (start can jump by len(choice))
		        path.pop()                # unchoose
		```
	- Example 1 — every subset of `[1, 2]`:
		- Problem: given distinct integers, return every possible subset, including the empty one.
		- Sample: `[1, 2]` → `[]`, `[1]`, `[1,2]`, `[2]` ✅.
		- Code: the shared template above — `get_edges` = the indices after `start`.
		- Why: every partial path is already a valid subset.
		- How: state = `path + start`; record on entry; nothing pruned.
		- Trace — every node is recorded:
			```text
			[] ✅
			├─ [1] ✅
			│  └─ [1,2] ✅
			└─ [2] ✅
			```
	- Example 2 — every balanced string for `n = 2`:
		- Problem: given `n` pairs of parentheses, generate every well-formed combination.
		- Sample: `n = 2` → `"(())"` and `"()()"` ✅.
		- Code: the shared template above — `path` is the list of brackets, plus the two counts.
		- Why: validity depends on counts of opens and closes, not just the path.
		- How: extra state = the two counts; open while `open < n`; close while `close < open`; record at leaves.
		- Trace — with `(open, close)` counts at each node:
			```text
			"" (0,0)     ← only open is legal
			├─ "(" (1,0)
			│  ├─ "((" (2,0)   ← open = n, must close
			│  │  └─ "(()" (2,1)
			│  │     └─ "(())" (2,2) ✅
			│  └─ "()" (1,1)
			│     └─ "()(" (2,1)
			│        └─ "()()" (2,2) ✅
			```
	- Both examples use one skeleton; only the state and the record point move.
	- Draw the tree on a tiny input first, and the code writes itself.

- ***DFS with States***
	- Solves: recursion that must carry the route so far — tree paths, keypad strings (LC 17)
	- Problem: given a binary tree, return every root-to-leaf path.
	- Sample: root `1` with kids `2` and `3`, and child `4` under `3` → `1->2`, `1->3->4` ✅.
	- Code:
		```python
		def dfs(node, path, res):
		    if is_leaf(node):
		        res.append("->".join(path))   # record the path state
		        return
		    for child in node.children:
		        path.append(str(child.val))   # choose
		        dfs(child, path, res)         # explore
		        path.pop()                   # unchoose
		```
	- Why: the answer is the route, so each call must remember the path from the root.
	- How: append the child before recursing and pop after — the pop is the undo.
		- seed the first call with the root: `dfs(root, [str(root.val)], res)`
		- fresh copy → `path + [str(val)]` in the call → no undo, O(n) copy per node
		- shared list → push before, pop after → O(1), the pop is the backtrack
	- Trace — with state = the path so far:
		```text
		1
		├─ 2 → "1->2" ✅
		└─ 3
		   └─ 4 → "1->3->4" ✅
		```
	- A state = info a parent call passes to a child call:
		- simplest state: the path from the root to the current node
		- carry it correctly → most backtracking is this exact pattern
	- Rule: every push has exactly one matching pop in the same frame
	- Same pattern without a tree: phone number combinations (LC 17):
		- Problem: given a string of digits 2-9, return every letter string they can spell.
		- Sample: `23` → nine strings, from `ad` through `cf` ✅.
		- Code:
			```python
			def letter_combinations(digits):
			    res = []
			    def dfs(start, path):
			        if start == len(digits):
			            res.append("".join(path))   # leaf = full combination
			            return
			        for letter in KEYS[digits[start]]:   # the digit's letters
			            path.append(letter)          # choose
			            dfs(start + 1, path)         # explore
			            path.pop()                  # unchoose
			    if digits:
			        dfs(0, [])
			    return res
			```
		- Why: it is a Cartesian product — one independent choice set per level, depth = digits count.
		- How: level = digit position; edges = that digit's letters; state = the letters chosen so far.
			- keypad: `2=abc 3=def 4=ghi 5=jkl 6=mno 7=pqrs 8=tuv 9=wxyz` — 7 and 9 carry four letters
		- Trace — every leaf is an answer:
			```text
			""
			├─ a
			│  ├─ "ad" ✅
			│  ├─ "ae" ✅
			│  └─ "af" ✅
			├─ b
			│  ├─ "bd" ✅
			│  ├─ "be" ✅
			│  └─ "bf" ✅
			└─ c
			   ├─ "cd" ✅
			   ├─ "ce" ✅
			   └─ "cf" ✅
			```
		- Edge case: empty digits return `[]`, never `[""]`.
	- Beyond phone: subsets, combinations, permutations reuse this skeleton — each adds one rule (see Subsets)

- ***Pruning***
	- Solves: kill a branch the moment it can't succeed (LC 131 palindrome partitioning)
	- Palindrome partitioning (LC 131):
		- Problem: given a string `s`, cut it into substrings so every piece is a palindrome, and return all possible partitions.
		- Sample: `s = "aab"` → `[["a","a","b"], ["aa","b"]]` ✅.
		- Code:
			```python
			def partition(s):
			    res = []
			    def dfs(start, path):
			        if start == len(s):
			            res.append(path.copy())
			            return
			        for end in range(start + 1, len(s) + 1):
			            cut = s[start:end]
			            if cut != cut[::-1]:        # prune non-palindromes
			                continue
			            path.append(cut)            # choose a cut
			            dfs(end, path)              # explore past it
			            path.pop()                  # unchoose
			    dfs(0, [])
			    return res
			```
		- Why: a non-palindromic piece can never be repaired later, so exploring it only wastes work.
		- How:
			- choices = every possible next cut
			- only cut where the prefix is a palindrome
			- start jumps by the length of the cut
		- Trace — each cut tested in order, non-palindromes pruned on the spot:
			```text
			s = "aab", start 0
			├─ cut "a" → start 1
			│  ├─ cut "a" → start 2
			│  │  └─ cut "b" → start 3 → [a,a,b] ✅
			│  └─ cut "ab" ✗ not a palindrome → branch dies
			├─ cut "aa" → start 2
			│  └─ cut "b" → start 3 → [aa,b] ✅
			└─ cut "aab" ✗ not a palindrome → branch dies
			```
		- Two cuts die before recursing, so two wrong partitions are never built.
	- Prune = cut branches off the state tree:
		- fewer branches → faster search
		- trigger: the choice violates a constraint → skip it, don't recurse
	- A sound prune is cheap, tests the CURRENT choice, and never kills a valid answer.

- ***Additional States***
	- Solves: choices depend on extra context beyond the path (LC 22, LC 46)
	- Generate parentheses (LC 22):
		- Problem: given `n` pairs of parentheses, generate all well-formed strings of length `2n`.
		- Sample: `n = 2` → `(())`, `()()` ✅.
		- Code:
			```python
			def generate_parenthesis(n):
			    res = []
			    def dfs(open_n, close_n, path):
			        if len(path) == 2 * n:
			            res.append("".join(path))
			            return
			        if open_n < n:             # can still open
			            path.append("(")
			            dfs(open_n + 1, close_n, path)
			            path.pop()
			        if close_n < open_n:       # close only after open
			            path.append(")")
			            dfs(open_n, close_n + 1, path)
			            path.pop()
			    dfs(0, 0, [])
			    return res
			```
		- Why: a prefix is only valid if it never closed more than it opened.
		- How: extra state = open/close counts; open while `open < n`, close while `close < open`; record at length `2n`.
		- Trace — `n = 2`, with `(open, close)` counts:
			```text
			"" (0,0)
			├─ "(" (1,0)
			│  ├─ "((" (2,0) → "(()" → "(())" ✅
			│  └─ "()" (1,1) → "()(" → "()()" ✅
			```
	- Permutations (LC 46):
		- Problem: given distinct integers, return every possible ordering.
		- Sample: `[1, 2]` → `[1,2]`, `[2,1]` ✅.
		- Code:
			```python
			def permute(nums):
			    res = []
			    used = [False] * len(nums)
			    def dfs(path):
			        if len(path) == len(nums):
			            res.append(path.copy())
			            return
			        for i in range(len(nums)):
			            if used[i]:             # prune taken slots
			                continue
			            used[i] = True
			            path.append(nums[i])
			            dfs(path)
			            path.pop()
			            used[i] = False
			    dfs([])
			    return res
			```
		- Why: a permutation is a re-ordering of the same elements, so each element appears exactly once.
			- reuse would instead give sequences with repetition (n^n), not permutations (n!)
			- a start index forces indices UP, so `[2,1]` can never appear — that's combinations
		- How: extra state = `used[]`; at each level pick an UNUSED index; two states mutated → two unchooses.
		- Alternative: swap position `i` with each `j ≥ i` — same n! answers, no `used[]` array.
		- Trace — `[1, 2]`, with the used set:
			```text
			[]
			├─ 1 (used {1}) → [1] → 2 → [1,2] ✅
			└─ 2 (used {2}) → [2] → 1 → [2,1] ✅
			```

- ***Aggregation***
	- Solves: return a count or a best, not the list of every answer (LC 322)
	- Same tree, different leaf behavior:
		- counting → leaf returns 1, parents sum the children
		- best → leaf returns a value, parents take min/max
		- nothing collected → no path copy needed
	- Word break counting:
		- Problem: given a string and a word list, count the ways to split it entirely into those words.
		- Sample: `s = "aaa"`, words `["a", "aa"]` → `a+a+a`, `a+aa`, `aa+a` ✅.
		- Code:
			```python
			def count_word_breaks(s, word_set):
			    def dfs(start):
			        if start == len(s):
			            return 1                # one full split found
			        total = 0
			        for end in range(start + 1, len(s) + 1):
			            if s[start:end] in word_set:
			                total += dfs(end)
			        return total
			    return dfs(0)
			```
		- Why: the answer is a count, so nothing is collected — numbers flow back up the tree.
		- How: leaf returns 1; parents sum the branches that matched a dictionary word.
		- Trace — `s = "aaa"`, words `["a", "aa"]`:
			```text
			"aaa" (start 0)
			├─ "a" → "aa" (start 1)
			│  ├─ "a" → "a" (start 2) → "a" → 1 ✅   (a+a+a)
			│  └─ "aa" → 1 ✅                        (a+aa)
			└─ "aa" → "a" (start 2) → "a" → 1 ✅      (aa+a)
			```
	- Min coins (LC 322) as backtracking:
		- Problem: given coin denominations and an amount, return the fewest coins that make it, or -1 if impossible.
		- Sample: coins `[1, 2, 5]`, amount `11` → 3 coins (`5+5+1`) ✅.
		- Code:
			```python
			def coin_change(coins, amount):
			    def dfs(rem):
			        if rem == 0:
			            return 0
			        if rem < 0:
			            return float("inf")     # dead branch
			        return min(1 + dfs(rem - c) for c in coins)
			    res = dfs(amount)
			    return res if res != float("inf") else -1
			```
		- Why: "fewest" is a best-at-leaves problem — each coin costs 1.
		- How: state = remaining amount; `rem < 0` is a dead branch returning inf; `rem == 0` returns 0.
		- Trace — the best branch explored for `11`:
			```text
			rem 11
			└─ −5 → rem 6
			   └─ −5 → rem 1
			      └─ −1 → rem 0 ✅   → 5+5+1 = 3 coins
			```
		- Other branches (11→10→…, 11→9→…) return more coins, so min keeps this one.
	- Without memo this search is exponential, which is why the next section adds a cache.

- ***Memoization***
	- Solves: the same state is reached twice → cache it (LC 139, LC 91, LC 322)
	- Cache on the FULL state → backtracking + memo = DP
	- Memo caches STATES (speed); dedup removes duplicate VALUES (correctness) → see Deduplication
	- Word break (LC 139):
		- Problem: given a string and a word list, decide whether the whole string can be split into those words.
		- Sample: `leetcode` with `["leet", "code"]` → True ✅.
		- Code:
			```python
			def word_break(s, word_set):
			    memo = {len(s): True}           # empty suffix → success
			    def dfs(start):
			        if start in memo:
			            return memo[start]
			        for end in range(start + 1, len(s) + 1):
			            if s[start:end] in word_set and dfs(end):
			                memo[start] = True
			                return True
			        memo[start] = False
			        return False
			    return dfs(0)
			```
		- Why: many paths reach the same `start`, so its answer is recomputed without a cache.
		- How: memo key = `start` alone (the path is irrelevant); return `memo[start]` on a hit.
		- Trace — only `leet` and `code` match:
			```text
			"leetcode" (start 0)
			└─ "leet" → "code" (start 4)
			   └─ "code" → start 8 ✅ True
			```
	- Decode ways (LC 91):
		- Problem: given a digit string, count how many ways it decodes into letters, where 1-26 map to A-Z.
		- Sample: `226` → 3 (`B B F`, `V F`, `B Z`) ✅.
		- Code:
			```python
			def num_decodings(s):
			    memo = {len(s): 1}              # empty suffix = one way
			    def dfs(i):
			        if i in memo:
			            return memo[i]
			        if s[i] == "0":
			            return 0                # dead branch
			        ways = dfs(i + 1)           # take one digit
			        if i + 1 < len(s) and int(s[i:i+2]) <= 26:
			            ways += dfs(i + 2)     # take two digits
			        memo[i] = ways
			        return ways
			    return dfs(0)
			```
		- Why: same shape as word break, but leaves count instead of answer yes/no.
		- How: memo key = index `i`; choices = take one digit, or two if they parse ≤ 26.
		- Trace — `"226"`:
			```text
			i 0: "226"
			├─ 1 digit "2" → i 1: "26"
			│  ├─ 1 digit "2" → i 2: "6" → 1 way ✅   (B B F)
			│  └─ 2 digits "26" → i 3 → 1 way ✅        (B Z)
			└─ 2 digits "22" → i 2: "6" → 1 way ✅      (V F)
			```
	- Min coins (LC 322) memoized:
		- Problem: given coin denominations and an amount, return the fewest coins that make it, caching each remainder.
		- Sample: `11` from `[1,2,5]` → 3 coins, and each state is solved once ✅.
		- Code:
			```python
			def coin_change(coins, amount):
			    memo = {}
			    def dfs(rem):
			        if rem in memo:
			            return memo[rem]
			        if rem == 0:
			            return 0
			        if rem < 0:
			            return float("inf")
			        memo[rem] = min(1 + dfs(rem - c) for c in coins)
			        return memo[rem]
			    res = dfs(amount)
			    return res if res != float("inf") else -1
			```
		- Why: `rem` repeats across branches → backtracking + memo = DP.
		- How: it is identical to the DP coin change (see [[Dynamic Programming Patterns]]).
		- Trace — `rem 5` arrives by two different coin orders:
			```text
			rem 11 → −1 → rem 10 → −5 → rem 5   (solve once, cache = 1)
			rem 11 → −5 → rem 6  → −1 → rem 5   (memo hit → return 1, no re-expansion)
			```

- ***Deduplication***
	- Solves: duplicate values spawn identical subtrees (LC 40, LC 39)
	- Sort first → duplicates become neighbors
	- Memo does NOT replace this:
		- the same value at two indices → two different states → two identical answers
		- dedup prunes the branch before it is built; memo only caches what was built
	- Skip the same value at the SAME tree level:
		- condition: `i > start and arr[i] == arr[i-1]`
		- same level = sibling choice → its subtree was already covered
		- one level deeper → the value is legal again
	- Combination Sum II (LC 40):
		- Problem: given candidates that may repeat and a target, return every unique combination, each number used once.
		- Sample: `[1,1,2]`, target `3` → `[1,2]` (once, not twice) ✅.
		- Code:
			```python
			def combination_sum2(candidates, target):
			    candidates.sort()
			    res = []
			    def dfs(start, path, rem):
			        if rem == 0:
			            res.append(path.copy())
			            return
			        if rem < 0:
			            return
			        for i in range(start, len(candidates)):
			            if i > start and candidates[i] == candidates[i - 1]:
			                continue            # same-level dup → prune
			            path.append(candidates[i])
			            dfs(i + 1, path, rem - candidates[i])
			            path.pop()
			    dfs(0, [], target)
			    return res
			```
		- Why: identical values at the same level would produce identical answers.
		- How: sort first; skip `candidates[i] == candidates[i-1]` when `i > start`; recurse from `i + 1`.
		- Trace — `[1,1,2]`, target `3`:
			```text
			rem 3
			├─ 1 → rem 2
			│  ├─ 1 → rem 1 → 2 → rem −1 ✗
			│  └─ 2 → rem 0 ✅ [1,2]
			├─ 1 ✗ skipped — same value at the same level
			└─ 2 → rem 1 → no candidate fits (6, 7 > 1)
			```
	- Combination Sum (LC 39): reuse allowed
		- Problem: given distinct candidates and a target, return every combination that sums to it, reusing numbers freely.
		- Sample: `[2,3,6,7]`, target `7` → `[2,2,3]`, `[7]` ✅.
		- Code — the one line that differs from Combination Sum II:
			```python
			dfs(i, path, rem - candidates[i])   # reuse → i, NOT i + 1
			```
		- Why: reuse is legal, so the same element may serve again.
		- How: recurse from `i` instead of `i + 1`; the same-level skip still applies if the input has duplicates.
		- Trace — `[2,3,6,7]`, target `7`:
			```text
			rem 7
			├─ 2 → rem 5
			│  ├─ 2 → rem 3
			│  │  ├─ 2 → rem 1 ✗ (every coin > 1)
			│  │  └─ 3 → rem 0 ✅ [2,2,3]
			│  └─ 3 → rem 2 ✗ (every coin > 2)
			├─ 3 → rem 4 → 3 → rem 1 ✗
			├─ 6 → rem 1 ✗
			└─ 7 → rem 0 ✅ [7]
			```
	- Same rule transfers to the rest of the dedup family:
		- Subsets II (LC 90) → sort + same-level skip, record every node
			- Problem: given numbers that may repeat, return every distinct subset.
			- Sample: `[1,2,2]` → `[]`, `[1]`, `[1,2]`, `[1,2,2]`, `[2]`, `[2,2]` ✅.
			- Trace:
				```text
				[] ✅
				├─ 1 → [1] ✅
				│  ├─ 2 → [1,2] ✅
				│  │  └─ 2 → [1,2,2] ✅
				│  └─ 2 ✗ — same value as the previous sibling
				└─ 2 → [2] ✅
				   └─ 2 → [2,2] ✅
				```
		- Permutations II (LC 47) → sort + skip when `nums[i] == nums[i-1]` and `used[i-1]` is False
			- Problem: given numbers that may repeat, return every distinct ordering.
			- Sample: `[1,1,2]` → `[1,1,2]`, `[1,2,1]`, `[2,1,1]` ✅.
			- Trace:
				```text
				[]
				├─ 1 (i0) → [1]
				│  ├─ 1 (i1) → [1,1] → 2 → [1,1,2] ✅
				│  └─ 2 → [1,2] → 1 → [1,2,1] ✅
				├─ 1 (i1) ✗ — duplicate at the same level (i−1 unused)
				└─ 2 → [2] → 1 → [2,1] → 1 → [2,1,1] ✅
				```

- ***Subsets***
	- Solves: every node in the state tree IS a subset (LC 78)
	- Pattern: combinations — the start-index family, taken for every k at once (the power set)
	- Skeleton: the same DFS-with-states recursion; the added rule is `start` + record on every entry
	- Problem: given distinct integers, return all possible subsets.
	- Sample: `[1, 2]` → `[]`, `[1]`, `[1,2]`, `[2]` ✅.
	- Code:
		```python
		def subsets(nums):
		    res = []
		    def dfs(start, path):
		        res.append(path.copy())     # record every node
		        for i in range(start, len(nums)):
		            path.append(nums[i])     # choose
		            dfs(i + 1, path)         # explore
		            path.pop()               # unchoose
		    dfs(0, [])
		    return res
		```
	- Why: every partial path is already a valid subset.
	- How:
		- record at EVERY node, not just leaves
		- no leaf check → the loop simply runs out of choices
		- start index kills reorder duplicates ([1,2] vs [2,1])
	- Trace — every node is recorded:
		```text
		[] ✅
		├─ [1] ✅
		│  └─ [1,2] ✅
		└─ [2] ✅
		```
	- Alternative: include/exclude per element → a 2^n tree with one subset per leaf (no start index).
	- With duplicates (LC 90), sort first and then skip the same value at the same level (see Deduplication).

- ***Complexity Families***
	- Solves: how big the state tree gets, before you commit
	- Cost = number of nodes in the state tree:
		- subsets → 2^n nodes, each element in or out
		- permutations → n! leaves, n choices then n-1 then...
		- combinations → C(n, k) leaves
	- Space = tree height → the call stack plus the path
	- 2^20 ≈ 10^6 → why backtracking inputs cap n around 20

- ***When to reach for backtracking***
	- "Generate ALL combinations / permutations / partitions"
	- "Does ANY arrangement satisfy…"
	- "Every way to split / build / assign"
	- "Return all valid…", "List every possible…"
	- Small n (≤ ~20) + the answer is enumerable
	- Two questions decide the code:
		- how do I know I hit a solution? → is_leaf
		- how do I branch? → get_edges
	- Checklist:
		- draw the state tree on a tiny input
		- name the state (`path + start + extras`)
		- write choose → explore → unchoose
		- add pruning where a choice can't succeed
		- add memo where states repeat

- ***Gotchas***
	- Forgot the unchoose step (`path.pop()`)
		- the path accumulates garbage → later branches see stale choices
	- Recorded the live path instead of a copy
		- every entry in res mutates into the same final list
	- Dedup with `i > 0` instead of `i > start`
		- kills legit deeper uses of a duplicate → missing answers
	- Memo key captures half the state
		- two different situations share a slot → wrong answer
		- e.g. key = start, but validity also depends on `used[]`
	- Skipped the sort before dedup
		- duplicates aren't neighbors → the skip never fires
	- Recursed from i + 1 when reuse is allowed
		- combination sum misses combos that reuse one element

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Skeleton | choose → explore → unchoose | edges, leaf, state, record | every problem |
| Path / Cartesian | carry the route; the pop is the undo | `path` (+ one set per level) | tree paths, LC 17 |
| Pruning | test the choice BEFORE recursing | `is_valid(choice)` | LC 131 |
| Extra state | counters or `used[]` ride along | counts, `used[]` | LC 22, LC 46 |
| Aggregation | leaf returns a number, not a list | `start` / `rem` | LC 322 |
| Memoization | same full state → cache it | full state + `memo` | LC 139, LC 91, LC 322 |
| Dedup | sort; skip the same value at the same level | `start` + sorted input | LC 39, LC 40, LC 90, LC 47 |
| Subsets / combos | every node is an answer; `start` only right | `path + start` | LC 78, LC 90 |
| Permutations | order matters → `used[]`; two unchooses | `path + used[]` | LC 46, LC 47 |

- Invariants that never change:
	- choose → explore → unchoose, in that order
	- record a COPY of the path, never the live list
	- every push has a matching pop in the same frame
	- `start` only moves forward
	- sort before any same-level dedup
