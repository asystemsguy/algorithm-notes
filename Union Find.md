- Tier: advanced

- ***What changed from Graph***
	- The problem changed:
		- a graph question is one-shot: walk it once and report a path, an order, a distance
		- here edges keep arriving and the SAME question is asked again after each batch
		- the question never needs the path — only "same group?", "how many groups?", "how big?"
		- re-running DFS/BFS per query re-explores edges that never changed
	- The solution changed:
		- drop the adjacency list, the `visited` set and the queue — there is no traversal at all
		- keep one flat array: `parent[i]`, and the root of a tree IS the group
		- two operations replace the walk: `find` climbs to a root, `union` links two roots
		- the query collapses to an equality → `find(x) == find(y)`
		- an arriving edge is one union, not a new traversal → compression plus rank keep it near O(1)
	- One-line delta: **you swap the edge list for one parent array — queries drop to near O(1), and paths and distances vanish.**

- ***The One Template***
	- Every pattern in this note uses the same skeleton
	- A group = a tree of nodes, stored in one flat array
		- every node points at a parent
		- the root IS the group → same root = same group
	- Two operations only:
		- find(x) → walk parents up to the root
		- union(x, y) → link one root under the other → two groups become one
			```python
			parent = list(range(n))            # parent[i] = i → i is its own root

			def find(x):                       # who leads x's group?
			    while parent[x] != x:          # not at the root yet
			        x = parent[x]              # climb one level
			    return x

			def union(x, y):                   # merge two groups
			    rx, ry = find(x), find(y)      # the ROOTS, never x and y raw
			    if rx == ry:
			        return False               # already one group → no-op
			    parent[rx] = ry                # one root under the other
			    return True
			```
	- The knobs per pattern:
		- count components → start count = n → decrement per successful union
		- islands → cell = node, id = r * cols + c → union up/left on land
		- group size → keep `size` at the root → the root's entry answers for the group
		- merge accounts → union each email onto the first email → group by root
		- deletions → run the queries backwards → union instead of delete
		- labels not known ahead → dict parent, `setdefault` on first sight
	- Trace: parent = [0, 0, 1, 3], find(2)
		- 2 → parent[2] = 1 → climb
		- 1 → parent[1] = 0 → climb
		- 0 → parent[0] = 0 → root → return 0 ✅
	- Same group? → `find(x) == find(y)` — that's the whole query API

- ***Optimizations: Path Compression + Union by Rank***
	- Solves: keep `find` and `union` fast when the parent chains get long
	- Problem: given a union-find whose parent chain can grow to length `n`, keep `find` and `union` fast.
		- without help, every call walks the whole chain
	- Sample: chain `3 → 2 → 1 → 0`, `find(3)` → `0`, and `parent` becomes `[0, 0, 0, 0]` ✅.
	- Code — `find` with path compression:
		```python
		def find(x):
		    if parent[x] == x:
		        return x
		    parent[x] = find(parent[x])   # re-point straight to the root
		    return parent[x]
		```
	- Code — `union` by rank:
		```python
		def union(x, y):
		    rx, ry = find(x), find(y)
		    if rx == ry:
		        return False
		    if rank[rx] < rank[ry]:      # smaller tree goes under
		        rx, ry = ry, rx
		    parent[ry] = rx
		    if rank[rx] == rank[ry]:     # equal heights → one deeper now
		        rank[rx] += 1
		    return True
		```
	- Why: a long chain makes every `find` O(n), while flattening plus a height bound keeps the trees short.
	- How:
		- `find` re-points every node it visits straight at the root
		- `union` hangs the shorter tree under the taller one
		- rank grows only on height ties → stays ≤ log n
	- Trace: parent and rank after each union:
		```text
		start        parent [0,1,2,3]   rank [0,0,0,0]
		union(0,1)   parent [0,0,2,3]   rank [1,0,0,0]   ← tie → 1 goes under 0
		union(2,3)   parent [0,0,2,2]   rank [1,0,1,0]   ← tie → 3 goes under 2
		union(0,2)   parent [0,0,0,2]   rank [2,0,1,0]   ← tie → root 2 under root 0
		find(3)      parent [0,0,0,0]   rank [2,0,1,0]   ← compression skips level 2
		```
	- Naive worst case: one long chain → every find walks O(n).
	- Recursive `find` is fine for interviews → watch Python's recursion limit on huge chains.
	- Union by size: same idea, rank = real node count → see Size of Connected Components.
	- Both on → amortized near O(1) per op.
		- the bound is the inverse Ackermann α(n)
		- grows slower than log log n → treat as constant, no proof needed

- ***Number of Connected Components***
	- Solves: count the groups left after every edge lands (LC 323)
	- Problem: given `n` nodes and an undirected edge list, return how many separate groups remain after every edge lands (LC 323).
	- Sample: `n = 4`, edges `(1,2) (2,3) (1,3)` → `2` ✅.
	- Code:
		```python
		count = n
		for a, b in edges:
		    if union(a, b):                # True → two groups became one
		        count -= 1
		return count
		```
	- Why: a union only merges two groups, never splits one, so one decrement per successful union tracks the total.
	- How:
		- count starts at `n` → every node its own group
		- every SUCCESSFUL union merges two groups → `count -= 1`
		- a failed union hits the same root → count untouched
		- leftover count = the answer
	- Trace: n = 4, parent after each edge:
		```text
		start        [0, 1, 2, 3]   count = 4
		union(1,2)   [0, 2, 2, 3]   count = 3   ✅ 1 under 2
		union(2,3)   [0, 2, 3, 3]   count = 2   ✅ 2 under 3
		union(1,3)   [0, 2, 3, 3]   count = 2   ❌ find(1) climbs 1 → 2 → 3, same root
		                                        answer 2 ✅
		```
	- Alternative: DFS/BFS from each unvisited node also counts components (see [[Graph]]).
		- fine for a static graph
		- union find wins when edges keep arriving between queries
	- Cost: n decrements + near O(1) per union → effectively linear.

- ***Number of Islands***
	- Solves: count connected land regions in a grid (LC 200)
	- Problem: given a grid of `'1'` land and `'0'` water, return the number of islands (LC 200).
	- Sample: `[["1","1","0"],["0","1","0"],["0","0","1"]]` → `2` ✅.
	- Code:
		```python
		def id(r, c):                       # grid → flat id
		    return r * cols + c

		for r in range(rows):
		    for c in range(cols):
		        if grid[r][c] == '1':
		            if r > 0 and grid[r-1][c] == '1':
		                union(id(r, c), id(r-1, c))    # up
		            if c > 0 and grid[r][c-1] == '1':
		                union(id(r, c), id(r, c-1))    # left

		roots = {find(id(r, c)) for r in range(rows) for c in range(cols)
		         if grid[r][c] == '1'}                  # one entry per island
		return len(roots)
		```
	- Why: an island is exactly one group of land cells joined up/down/left/right, so distinct roots = islands.
	- How:
		- each land cell = a node
		- flatten `(r, c)` → `id = r * cols + c`
		- union each land cell with its up/left neighbor on land
		- answer = distinct roots among land cells at the end
	- Trace: 3×3 grid, `cols = 3`, land at ids 0, 1, 4, 8:
		```text
		ids          (0,0)=0  (0,1)=1  (1,1)=4  (2,2)=8
		start        [0,1,2,3,4,5,6,7,8]
		union(1,0)   [0,0,2,3,4,5,6,7,8]   ← (0,1) joins left (0,0)
		union(4,1)   [0,0,2,3,0,5,6,7,8]   ← (1,1) joins up (0,1), same root 0
		(2,2)        [0,0,2,3,0,5,6,7,8]   ← no land up or left → own root
		roots        {0, 8} → 2 islands ✅
		```
	- Up/left is enough → each adjacent pair gets unioned exactly once.
	- DFS flood fill is the more common interview answer (see [[Graph]]).
		- but union find generalizes → land added one query at a time (LC 305)
		- the streaming version = this + the components count knob

- ***Size of Connected Components***
	- Solves: answer "how big is x's group right now?" in O(1)
	- Problem: given a union-find over `n` nodes, return how many nodes sit in `x`'s group right now.
	- Sample: `n = 4`, edges `(0,1) (2,3) (1,3)`, `size[find(1)]` → `4` ✅.
	- Code:
		```python
		size = [1] * n                      # every group starts alone

		def union(x, y):
		    rx, ry = find(x), find(y)
		    if rx == ry:
		        return False
		    if size[rx] < size[ry]:          # union by size:
		        rx, ry = ry, rx              # smaller tree goes under
		    parent[ry] = rx
		    size[rx] += size[ry]            # new root owns both groups
		    return True
		```
	- Why: the size is a fact about the whole group, so keeping one copy at the root answers every query in O(1).
	- How:
		- keep a `size` array alongside `parent`
		- size lives at the ROOT → the root's entry speaks for the whole group
		- on union → winner's size += loser's size
		- query → `size[find(x)]` → O(1)
	- Trace: n = 4, parent and size after each union:
		```text
		start        parent [0,1,2,3]   size [1,1,1,1]
		union(0,1)   parent [0,0,2,3]   size [2,1,1,1]   ← root 0 absorbs 1
		union(2,3)   parent [0,0,2,2]   size [2,1,2,1]   ← root 2 absorbs 3
		union(1,3)   parent [0,0,0,2]   size [4,1,2,1]   ← root 0 absorbs root 2
		query        size[find(1)] = size[0] = 4 ✅
		```
	- Stale entries at non-roots (size[2] = 2) are never read → only the root's entry counts.
	- Bonus: picking the bigger root IS union by size → optimization for free.

- ***Merge User Accounts***
	- Solves: merge records that share a key, even when the key isn't an integer (LC 721)
	- Problem: given accounts shaped `[name, email, …]`, merge accounts that share an email into one (LC 721).
	- Sample: `[["A", a, b, c], ["B", b, d]]` → `[["A", a, b, c, d]]` ✅.
	- Code — build the forest:
		```python
		for name, *emails in accounts:
		    for e in emails:
		        parent.setdefault(e, e)        # dict, not array
		    for e in emails[1:]:
		        union(emails[0], e)            # everything → first email
		```
	- Code — rebuild the accounts:
		```python
		groups = {}                            # root → [name, email set]
		for name, *emails in accounts:
		    r = find(emails[0])
		    if r not in groups:
		        groups[r] = [name, set()]
		    groups[r][1].update(emails)        # set → auto-dedupes

		return [[name] + sorted(emails)
		        for name, emails in groups.values()]
		```
	- Why: sharing an email means the same person, which is exactly "same root".
	- How:
		- nodes are emails, not integers → parent is a dict
		- labels show up whenever they want → no 0..n-1 array
		- first sight → `parent.setdefault(e, e)`
		- union every email of an account onto that account's FIRST email
		- rebuild: group emails by root → one merged account per root
		- the owner name rides along from the first account that reaches the root
	- Trace: A owns `[a, b, c]`, B owns `[b, d]` → parent dict after each union:
		```text
		start        {a: a, b: b, c: c, d: d}
		union(a,b)   {a: a, b: a, c: c, d: d}   ← A's emails → a
		union(a,c)   {a: a, b: a, c: a, d: d}
		union(b,d)   {a: a, b: a, c: a, d: a}   ← d under a (size 3 > 1)
		roots        find over {a, b, c, d} = a → ["A", a, b, c, d] ✅
		```
	- Balance by size/rank → the naive `parent[rx] = ry` would hang `a` under `d` and flip the root.
		- the merged account's name is whichever account reaches the root first
	- AlgoMonster's intro problem → same trick, `merge` + `is_same` over raw ids.

- ***Reverse Union Find (Umbristan)***
	- Solves: deletions in the queries → replay the queries backwards
	- Problem: given a graph and deletions applied one per query, return the component count after each deletion (Umbristan).
	- Sample: `n = 4`, edges `(1,2) (2,3) (3,4)`, deletions `(2,3)` then `(1,2)` → `2`, `3` ✅.
	- Code:
		```python
		doomed = set(dels)                   # edges the queries delete
		count = n
		for a, b in edges:
		    if (a, b) not in doomed:
		        count -= union(a, b)         # True counts as 1

		ans = [count]                        # state after the final deletion
		for a, b in reversed(dels):          # rewind one deletion at a time
		    count -= union(a, b)             # un-delete → edge goes back
		    ans.append(count)                # state one step earlier
		return ans[:-1][::-1]                # drop the restored state, flip
		```
	- Why: union find can add edges but never remove them, so replaying the queries backwards turns every deletion into a union.
	- How:
		- apply all deletions first → the end state is a plain graph → build it with unions
		- that state = the answer after the LAST query
		- rewind: each deletion becomes a union, played BACKWARDS
		- collect counts along the way → reverse them at the end
	- Trace: n = 4, parent for nodes 1..4 (index 0 unused):
		```text
		build        union(3,4) → [0,1,2,4,4]   count 3   ← answer after query 2 (the last one)
		rewind (1,2) union(1,2) → [0,2,2,4,4]   count 2   ← answer after query 1
		rewind (2,3) union(2,3) → [0,2,4,4,4]   count 1   ← the original graph
		ans          [3, 2, 1] → drop last → reverse → [2, 3] ✅
		```
	- careful: `doomed` must match the edge format → (a, b) vs (b, a)
	- Same idea → bricks falling (LC 803): hits remove bricks → re-add backwards

- ***When to reach for union find***
	- "Are X and Y connected / in the same group?" → compare roots
	- "Merge groups as edges arrive" → each edge is one union
	- "Count components while edges stream in" → count + decrement knob
	- Updates interleaved with queries → union find's home turf
	- Static graph, one-shot question → plain DFS/BFS is simpler (see [[Graph]])
	- Cycle test for Kruskal's MST → edge joins two already-joined roots → skip it
	- Deletions in the queries → don't panic → reverse time (Umbristan)

- ***Gotchas***
	- union must compare ROOTS before merging
		- merging raw nodes → a root can end up under its own tree → find never terminates
	- Path compression inside find, not after
		- the walk itself is where you re-point → separate cleanup passes get forgotten
	- Failed unions are no-ops
		- same root → nothing changed → don't decrement the count twice
	- Grid → flatten (r, c) to r * cols + c
		- cols, not rows → the classic wrong-axis bug
	- Labels not 0..n-1 (emails, strings, huge ids) → dict parent + `setdefault`

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Find + union | climb parents to the root, then link the two roots | parent array, merge winner | every problem |
| Compress + rank | flatten on every find; hang the short tree low | rank or size, one per root | every union-find |
| Count groups | start at n, drop one per successful union | node id: pair, or r * cols + c | LC 323, LC 200, LC 305 |
| Group size | size lives at the root; winner absorbs loser | size at the root | LC 952 |
| Rebuild groups | dict parent, union shared keys, group by root | key type: email or string | LC 721 |
| Reverse time | apply all deletes first, then rewind as unions | query order | Umbristan, LC 803 |

- Invariants that never change:
	- every node starts as its own root
	- find(x) = the group's identity → same root = same group
	- union merges roots, never raw nodes
	- a failed union changes nothing
	- compression happens inside find, on every walk
