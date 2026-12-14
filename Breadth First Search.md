- Tier: core

- ***What changed from Depth First Search***
	- The problem changed:
		- same tree, but the question is about DEPTH now — which level, how shallow, which nodes share a row
		- the answer is per level (one list per depth), not per subtree
		- "nearest" and "fewest steps" want the FIRST hit, so finishing the deep branch is wasted work
		- once graphs join in, the question becomes shortest path in an unweighted world
	- The solution changed:
		- the call stack and its frames are gone — recursion becomes a `while queue` loop
		- order flips: pop from the LEFT, append children to the RIGHT, so FIFO replaces LIFO
		- nothing is returned up and combined; answers are appended to `res` as nodes are popped
		- `len(queue)` read once per round replaces the recursion boundary between levels
		- early exit becomes possible: return at the first leaf, and deeper levels never run
	- One-line delta: **DFS spends O(h) stack to finish one branch; BFS spends O(width) queue to finish one level.**

- ***The One Template***
	- BFS: visit every node of one level before starting the next
	- Every pattern in this note uses the same skeleton
	- Only 3 things change:
		- what you collect from each node
		- what you do when a level ends
		- when you stop early
	- The skeleton:
		```python
		from collections import deque

		queue = deque([root])              # seed: at least one element to kick start
		while queue:
		    level = []
		    for _ in range(len(queue)):    # snapshot the size BEFORE processing
		        node = queue.popleft()     # dequeue from the left (FIFO)
		        <do the work for node>     # collect, test, or record
		        for child in (node.left, node.right):
		            if child:
		                queue.append(child)  # enqueue children right after
		    <finish the level>             # append, reverse, or check depth
		return <answer>
		```
	- The mantra: dequeue a node → enqueue its children
	- Why the snapshot:
		- the queue mutates while you process
		- `len(queue)` is read ONCE, before the loop starts
		- children enqueued mid-loop wait for the next round
		- no snapshot → next level's nodes bleed into this one
	- The knobs per pattern:
		- level order → collect each level into a list → return them all
		- zigzag → same loop, reverse every other level
		- right side view → keep only the LAST node of each level
		- min depth → return depth at the FIRST leaf → don't finish the tree
		- graphs / grids → neighbors + visited set → see [[Graph]]
	- Why `deque`: `popleft()` is O(1); `list.pop(0)` is O(n) → deque or nothing
	- Cost: O(n) time, O(n) space — the queue holds up to one full level

- ***BFS vs DFS***
	- Solves: which traversal order does the problem want?
	- BFS explores level by level (nearest first); DFS goes deep first — see [[Depth First Search]]
	- Bookkeeping: DFS → recursion/stack; BFS → a queue (FIFO)
	- Rule of thumb:
		- closest / shallowest / fewest steps → BFS
		- deepest / far from the root / path shape → DFS

- ***Level Order Traversal***
	- Solves: values level by level, left to right (LC 102)
	- Problem: given a binary tree, return its node values grouped by level, left to right.
	- Sample: root `1` with kids `2`, `3`, and `4`, `5` under `2` → `[[1],[2,3],[4,5]]` ✅.
	- Code:
		```python
		res = []
		queue = deque([root])
		while queue:
		    level = []
		    for _ in range(len(queue)):    # the loop gives level boundaries
		        node = queue.popleft()
		        level.append(node.val)
		        for child in (node.left, node.right):
		            if child:
		                queue.append(child)
		    res.append(level)
		return res
		```
	- Why: the output groups nodes by depth, and one snapshot round covers exactly one depth.
	- How: snapshot `len(queue)` before the inner loop; append `level` when the round ends.
		- the template's slots: fill `level`, `res.append(level)` per round, return `res`
		- output shape: list of lists — the i-th list is level i
		- each snapshot round is exactly one level, and `res.append(level)` closes the boundary
	- Trace — one round per level:
		```text
		        1
		       / \
		      2   3
		     / \
		    4   5

		round 1: queue [1]    → level [1]    → push 2, 3
		round 2: queue [2,3]  → level [2,3]  → push 4, 5
		round 3: queue [4,5]  → level [4,5]

		result [[1],[2,3],[4,5]] ✅
		```

- ***Zigzag Level Order Traversal***
	- Solves: level order, but every other level reads right-to-left (LC 103)
	- Problem: given a binary tree, return its level-order values with every other level reversed.
	- Sample: root `1` with kids `2`, `3`, and `4`, `5` under `2` → `[[1],[3,2],[4,5]]` ✅.
	- Code:
		```python
		res = []
		queue = deque([root])
		left_to_right = True
		while queue:
		    level = []
		    for _ in range(len(queue)):
		        node = queue.popleft()
		        level.append(node.val)
		        for child in (node.left, node.right):
		            if child:
		                queue.append(child)
		    if not left_to_right:
		        level.reverse()             # flip this level after the fact
		    res.append(level)
		    left_to_right = not left_to_right
		return res
		```
	- Why: the level boundaries are unchanged — only the direction of output flips.
	- How: keep a `left_to_right` bool; reverse `level` when it is False; toggle after each round.
		- appendleft variant — build the level backwards on the fly:
			```python
			# replaces `level = []` before the loop and `level.append(...)` inside it
			level = deque()                     # not a list
			if left_to_right:
			    level.append(node.val)
			else:
			    level.appendleft(node.val)      # already reversed
			# after the loop: res.append(list(level))
			```
		- toggle a bool, don't test level index parity → fewer off-by-ones
	- Trace — alternate the direction per level:
		```text
		        1
		       / \
		      2   3
		     / \
		    4   5

		level 1: [1]    left→right  → [1]
		level 2: [2,3]  reversed    → [3,2]
		level 3: [4,5]  left→right  → [4,5]

		result [[1],[3,2],[4,5]] ✅
		```

- ***Right Side View***
	- Solves: the values visible looking at the tree from the right (LC 199)
	- Problem: given a binary tree, return the values visible from the right side, top to bottom.
	- Sample: root `1` with kids `2`, `3`, and `4`, `5` under `2` → `[1,3,5]` ✅.
	- Code:
		```python
		res = []
		queue = deque([root])
		while queue:
		    for _ in range(len(queue)):    # no level list needed
		        node = queue.popleft()
		        for child in (node.left, node.right):
		            if child:
		                queue.append(child)
		    res.append(node.val)            # node = last popped this level
		return res
		```
	- Why: from the right you see the LAST node of each level.
	- How: the snapshot loop already isolates levels; record the final dequeue of each round.
		- Python keeps the loop variable after the `for` ends, so `node` is the last pop
		- cleaner if you already collect levels → `res.append(level[-1])`
	- Trace — keep only the last node per level:
		```text
		        1
		       / \
		      2   3
		     / \
		    4   5

		level 1: pop 1       → last 1 → [1]
		level 2: pop 2, 3    → last 3 → [1,3]
		level 3: pop 4, 5    → last 5 → [1,3,5]

		result [1,3,5] ✅
		```

- ***Min Depth***
	- Solves: depth of the shallowest leaf — shortest root-to-leaf path (LC 111)
	- Problem: given a binary tree, return the number of nodes on the shortest path from the root to the nearest leaf.
	- Sample: root `1` with kids `2`, `3` → `2` (the path `1 → 3`) ✅.
	- Code:
		```python
		depth = 0
		queue = deque([root])
		while queue:
		    depth += 1
		    for _ in range(len(queue)):
		        node = queue.popleft()
		        if not node.left and not node.right:
		            return depth             # first leaf = shallowest leaf
		        for child in (node.left, node.right):
		            if child:
		                queue.append(child)
		return depth
		```
	- Why: FIFO order → the first leaf popped is the shallowest one.
	- How: increment `depth` at each level; return `depth` at the first popped node with no children.
		- don't finish the tree — deeper levels never enter the loop
		- recording all leaves then taking min → walks everything, defeats the point
		- DFS walks the deep branch too → BFS is the early-exit tool
	- Trace — stop at the first leaf:
		```text
		        1            depth 1 → push 2, 3
		       / \
		      2   3          depth 2 → 3 is a leaf → return 2 ✅
		     / \
		    4   5            never dequeued

		result 2 ✅
		```

- ***BFS on Graphs, Grids, Implicit States***
	- Solves: shortest path / fewest steps when the world isn't a tree
	- Problem: given a start state and a `neighbors` function, visit every reachable state in increasing distance order.
	- Sample: start `A` with edges `A→B`, `B→C` → visited `A, B, C`, with `C` at 2 steps ✅.
	- Code:
		```python
		queue = deque([start])
		visited = {start}                  # mark on enqueue, not dequeue
		while queue:
		    node = queue.popleft()
		    for nxt in neighbors(node):
		        if nxt not in visited:
		            visited.add(nxt)       # never enters the queue twice
		            queue.append(nxt)
		```
	- Why: a graph has many routes to the same node, so a queue plus a visited set explores in step order.
	- How: same queue, two additions — neighbors instead of children, and a visited set marked on ENQUEUE.
		- the dequeue order IS the distance order — a distance map only adds the numbers
		- grid: cells are nodes, 4-direction moves are edges
		- implicit states: words, lock combos, puzzle boards as nodes
		- classics: word ladder, islands, rotting oranges
		- AlgoMonster teaches these under Graph → see [[Graph]]
	- Trace — a tiny graph, visited marked on enqueue:
		```text
		A ── B ── C
		     │
		     D

		queue [A]   visited {A}
		pop A → enqueue B            visited {A,B}
		pop B → enqueue C, D         visited {A,B,C,D}
		pop C → no unvisited neighbor
		pop D → no unvisited neighbor

		BFS order: A, B, C, D   (C and D are both 2 steps from A) ✅
		```

- ***When to reach for BFS***
	- "level by level" / "row by row" / "by depth" → the snapshot loop
	- "minimum depth / fewest steps" in an unweighted tree or graph → first-leaf return
	- "nearest / closest to the root" → FIFO explores nearest first
	- "side view / width / last of each row" → per-level endpoints
	- Shortest path when every edge costs the same → BFS, no Dijkstra needed

- ***Gotchas***
	- Marking visited on DEQUEUE → the same node enters the queue twice → grids blow up
	- Forgetting the `len(queue)` snapshot → levels mix into one pile
	- Min depth: must stop at the first leaf, not record all leaves
	- Zigzag by level index parity → off-by-one on which level flips
	- Empty tree: `deque([root])` with root None → pops a None → crash on `.left` → guard `if not root` first
	- `list.pop(0)` instead of a deque → O(n) per dequeue → O(n²) overall

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Queue skeleton | seed one, pop left, append the children right | the work done per node | every BFS problem |
| Level boundary | read `len(queue)` once, loop that many times | what closes a level | LC 102 |
| Level recording | build the level, then reverse or take last | mode: list / flipped / last | LC 102, LC 103, LC 199 |
| Early exit | return at the first leaf, don't drain the queue | the stop test + depth | LC 111 |
| Visited on enqueue | mark when enqueuing, never when dequeuing | neighbor fn + visited key | LC 127, LC 200 |
| Multi-source layers | push every source; one round = one step | the seed set | LC 994 |

- Invariants that never change:
	- seed the queue with exactly one element (the root or the start)
	- pop from the left, append to the right
	- snapshot `len(queue)` before each level's loop
	- enqueue a node's children right after dequeuing it
	- the first leaf popped is the shallowest leaf
