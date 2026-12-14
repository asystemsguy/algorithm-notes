- Tier: advanced

- ***What changed from Prefix Sums***
	- The problem changed:
		- prefix sums assume the array never moves; one write invalidates every prefix after it
		- the operations now interleave range queries with point writes, in any order
		- a rebuild per write costs O(n), so n operations turn into O(n²)
		- the read must stop being free without the write turning into a rebuild
	- The solution changed:
		- one flat prefix array becomes a binary tree of cached intervals
		- subtract two prefixes becomes descend and stop at a fully covered node
		- recompute the tail becomes repair one root-to-leaf path
		- cost moves from O(1) query + O(n) write to O(log n) for both
	- One-line delta: **prefix sums buy O(1) reads by freezing the array; the tree buys the writes back at O(log n).**

- ***Segment Tree***
	- Solves: range queries plus point updates on one mutable array, both O(log n)
	- A binary tree of cached intervals:
		- every node owns `[cur_left, cur_right]` and caches that interval's aggregate
		- a parent's value is the merge of its two children
		- a query is covered by O(log n) cached nodes → no full scan
		- an update repairs one root-to-leaf path → no rebuild
	- Stored in a flat array with heap indexing:
		- root at 1 → children at `2 * cur` and `2 * cur + 1`
		- allocate `4 * n` slots → always safe, the tree needs fewer than `2n` real nodes
	- Three operations: build, query, update
		- build → `n` calls to `update` → O(n log n), or fill the leaves then merge upward → O(n)
		- query → descend, stop early on a fully covered node
		- update → descend to one leaf, recompute on the way back up
	- Cost: O(log n) per query, O(log n) per update, O(n) space

- ***The One Template***
	- Solves: sum over a range, with single-element writes in between
	- Problem: given an array, support `update(idx, val)` and `query(left, right)` for the inclusive sum.
	- Sample: `arr = [2, 1, 5, 3]`, `query(1, 3)` → `9` ✅.
	- Code:
		```python
		class SegmentTree:
		    def __init__(self, arr):
		        # 4n is a safe upper bound for the flat tree array
		        self.tree = [0] * (4 * len(arr))
		        for i in range(len(arr)):
		            self.update(1, 0, len(arr) - 1, i, arr[i])

		    # walk down to the leaf for idx, then recompute sums on the way up
		    def update(self, cur, cur_left, cur_right, idx, val):
		        if cur_left == cur_right:
		            self.tree[cur] = val
		            return
		        cur_mid = (cur_left + cur_right) // 2
		        if idx <= cur_mid:
		            self.update(cur * 2, cur_left, cur_mid, idx, val)
		        else:
		            self.update(cur * 2 + 1, cur_mid + 1, cur_right, idx, val)
		        self.tree[cur] = self.tree[cur * 2] + self.tree[cur * 2 + 1]

		    # sum of arr[query_left..query_right]
		    def query(self, cur, cur_left, cur_right, query_left, query_right):
		        # current interval sits entirely outside the query
		        if cur_left > query_right or cur_right < query_left:
		            return 0
		        # current interval sits entirely inside the query
		        if query_left <= cur_left and cur_right <= query_right:
		            return self.tree[cur]
		        # partial overlap: recurse into both children
		        cur_mid = (cur_left + cur_right) // 2
		        return (self.query(cur * 2, cur_left, cur_mid, query_left, query_right)
		                + self.query(cur * 2 + 1, cur_mid + 1, cur_right, query_left, query_right))
		```
	- Why: one cached tree covers any range in O(log n) nodes, so a query never rescans the array.
	- How:
		- state = `(cur, cur_left, cur_right)` → the slot in `tree[]` and the slice of `arr` it speaks for
		- `update` descends one path: `idx <= cur_mid` → left child, else right child
		- at the leaf it writes the value, then every parent on the way up recomputes from its two children
		- `query` has three cases: outside → 0, fully inside → `tree[cur]`, partial → add both children
		- the first call always starts at the root: `query(1, 0, n - 1, left, right)`
		- `update(1, 0, 3, 2, 0)` walks 1 → 3 → 6, writes the leaf, then node 6 → 3 and node 1 → 6
	- Trace:
		```text
		build [2,1,5,3] → tree[1..7] = 11, 3, 8, 2, 1, 5, 3
		query(1, 0, 3, 1, 3)          target [1,3]
		├─ node 1 [0,3]   partial → both children
		│  ├─ node 2 [0,1]   partial → both children
		│  │  ├─ node 4 [0,0]   outside (1 > 0) → 0
		│  │  └─ node 5 [1,1]   inside → 1
		│  └─ node 3 [2,3]   inside → 8
		└─ 0 + 1 + 8 = 9 ✅
		```

- ***Range Max***
	- Solves: max over a range while single values keep changing
	- Problem: given an array and a list of operations, return the max of each queried interval.
		- `1 l r` → query `[l, r]`; `2 i v` → set `arr[i]` to `v`.
	- Sample: `arr = [1, 3, 2, 7, 6, 5]`, update index 3 → 10, then query `[2, 5]` → `10` ✅.
	- Code — the merge line:
		```python
		tree[cur] = max(tree[cur * 2], tree[cur * 2 + 1])
		```
	- Code — the outside return:
		```python
		return float("-inf")        # neutral element for max
		```
	- Code — the partial return:
		```python
		return max(self.query(cur * 2, cur_left, cur_mid, query_left, query_right),
		           self.query(cur * 2 + 1, cur_mid + 1, cur_right, query_left, query_right))
		```
	- Why: max is associative with a neutral element, so the same shape answers it — only the merge and returns change.
	- How:
		- state and recursion are the template's → nothing else moves
		- merge → `max` instead of `+`
		- outside → `float("-inf")`, because 0 would beat every negative value
		- partial → `max` of the two children
		- `update(3, 10)` walks 1 → 3 → 6 → 12, writes 10, then recomputes 6, 3, 1 upward
		- tree after that update, node → range → max:
			```text
			node 1 [0,5] 10
			├─ node 2 [0,2] 3
			│  ├─ node 4 [0,1] 3
			│  │  ├─ node 8 [0,0] 1
			│  │  └─ node 9 [1,1] 3
			│  └─ node 5 [2,2] 2
			└─ node 3 [3,5] 10
			   ├─ node 6 [3,4] 10
			   │  ├─ node 12 [3,3] 10   ← updated from 7
			   │  └─ node 13 [4,4] 6
			   └─ node 7 [5,5] 5
			```
		- answer the operations in order → `1` → query, `2` → update
	- Trace:
		```text
		query(1, 0, 5, 2, 5)          target [2,5]
		├─ node 1 [0,5]   partial → both children
		│  ├─ node 2 [0,2]   partial (2 wanted, 0-1 not) → both children
		│  │  ├─ node 4 [0,1]   outside (1 < 2) → −∞
		│  │  └─ node 5 [2,2]   inside → 2
		│  └─ node 3 [3,5]   inside → 10   ← stops here, nodes 6 and 7 never visited
		└─ max(−∞, 2, 10) = 10 ✅
		```

- ***When to reach for a segment tree***
	- "Sum / min / max / gcd over a range" + "after each update" → segment tree
	- Queries and updates are interleaved → segment tree
	- Static array → prefix sums ([[Two Pointers]]): O(1) query, O(n) write; mutable → segment tree: O(log n) both
	- Range UPDATE instead of point update → plain segment tree is not enough → lazy propagation
	- Always the whole array → keep a running total, not a tree

- ***Gotchas***
	- Outside must return the NEUTRAL element
		- 0 is only right for sum → for max over negatives it beats every real value
	- Forgot to recompute the parent after the recursive call
		- the leaf is right, every ancestor is stale → silently wrong answers
	- Split at `cur_mid`: left ends at `cur_mid`, right starts at `cur_mid + 1`
		- overlap or a gap → duplicate or missing indices
	- Mixing 0-indexed and 1-indexed heap math
		- root at 1 → children `2i`, `2i + 1`; root at 0 → children `2i + 1`, `2i + 2`
	- `4 * n` slots with root at 1 → guard `n == 0` before indexing
	- Inside test needs BOTH sides: `query_left <= cur_left and cur_right <= query_right`
		- checking one side returns partial subtrees as if they were exact
	- Building with `n` updates is O(n log n) → fine once, slow if rebuilt per test case

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Flat tree layout | root at 1, kids at 2i and 2i + 1, size 4n | 0-indexed vs 1-indexed root | every problem |
| Build | fill the leaves, then merge upward | O(n) fill vs n updates | LC 307 |
| Point update | descend to the leaf, recompute on the way up | which child: idx vs cur_mid | LC 307 |
| Range query | outside → neutral, inside → cache, else both kids | the two stop tests | LC 307 |
| Merge family | swap merge and neutral: sum, max, min, gcd | the identity element | LC 307, AlgoMonster Range Max |
| Lazy propagation | park a pending tag, push it down on demand | the tag and its push | range-update problems |

- Invariants that never change:
	- node range splits at `cur_mid = (cur_left + cur_right) // 2`
	- left child covers `[cur_left, cur_mid]`, right covers `[cur_mid + 1, cur_right]`
	- every node equals the merge of its two children
	- a fully covered node returns its cache and stops descending
	- an outside node returns the neutral element
	- writes go leaf-ward, recomputes come back up
