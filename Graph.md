- Tier: core

- ***What changed from Breadth First Search and Depth First Search***
	- The problem changed:
		- a tree guarantees one path between two nodes; a graph may loop and may come in disconnected pieces
		- children are not stored on the node — edges come from an adjacency list, grid offsets, or `neighbors(state)`
		- the answer is often a distance, a component count, or a linear ORDER, not a subtree property
		- directed edges can make the request impossible, so a cycle is a verdict, not just a detour
	- The solution changed:
		- recursion and the queue both survive, but a `visited` set joins them — marked at ENQUEUE, never at dequeue
		- `node.left` / `node.right` become `adj[node]`, or a `get_neighbors` function that is never built upfront
		- one launch per connected piece: the number of launches IS the number of components
		- a distance map (`dist[nxt] = dist[node] + 1`) takes over from depth returning up the tree
		- topo sort reseeds the queue with indegree-0 nodes; a min-heap replaces it when edges carry weights
	- One-line delta: **a tree traversal can forget where it has been; on a graph that memory is the price of termination.**

- ***The One Template***
	- Every pattern in this note uses the same skeleton
	- Vocabulary:
		- vertices + edges, directed or undirected
		- joined vertices = neighbors
		- adjacency list by default, NOT a matrix unless dense
	- Tree vs graph: a tree is a connected, acyclic graph → graphs add cycles + disconnected pieces
		- tree: n vertices, n - 1 edges, exactly one path between any two nodes
		- a graph may loop → traversal must remember where it has been
	- The one change from trees: a VISITED set
		- trees can't loop → recursion bottoms out on its own
		- graphs loop → without `visited` you cycle forever
	- AlgoMonster's shortcut: the adjacency list doesn't even have to be built upfront → a `get_neighbors` function is enough
		```python
		from collections import defaultdict, deque

		adj = defaultdict(list)          # 1. adjacency list build
		for u, v in edges:
		    adj[u].append(v)             # directed: one way
		    adj[v].append(u)             # undirected: add BOTH ways

		queue = deque([start])           # 2. BFS traversal
		visited = {start}                # mark at ENQUEUE, not dequeue
		while queue:
		    node = queue.popleft()
		    for nxt in adj[node]:        # neighbors instead of children
		        if nxt not in visited:
		            visited.add(nxt)
		            queue.append(nxt)
		```
	- The knobs per pattern:
		- shortest path → carry a distance map → first arrival wins
		- clone graph → `visited` becomes a map old → clone
		- DFS flavor → swap the queue for recursion / a stack
		- matrix → cells are vertices, offsets give neighbors
		- implicit graph → states are vertices, moves are edges
		- topo sort → enqueue only indegree-0 nodes
		- weighted edges → swap the queue for a min-heap → Dijkstra
	- Cost: O(V + E) time, O(V) space

- ***Shortest Path (Unweighted)***
	- Solves: fewest edges from start to target when every edge costs the same
	- Problem: given an unweighted graph, a start and a target, return the fewest edges from start to target, or -1 if unreachable.
	- Sample: edges `1-2, 1-3, 2-4, 3-4, 4-5`, start `1`, target `5` → `3` ✅.
	- Code:
		```python
		queue = deque([start])
		visited = {start}
		dist = {start: 0}
		while queue:
		    node = queue.popleft()
		    if node == target:           # first arrival = answer
		        return dist[node]
		    for nxt in adj[node]:
		        if nxt not in visited:
		            visited.add(nxt)     # mark on enqueue
		            dist[nxt] = dist[node] + 1
		            queue.append(nxt)
		return -1                        # target unreachable
		```
	- Why: BFS explores in rings, so the first arrival at a node is always via a shortest path.
	- How:
		- mark visited at ENQUEUE, never at dequeue.
		- first arrival = fewest edges → later arrivals are never better.
		- marking at dequeue → the same node enters the queue twice.
		- store a distance per node, or just count BFS levels.
		- all edges cost the same → plain BFS; no Dijkstra needed.
	- Trace: edges `1-2, 1-3, 2-4, 3-4, 4-5`, target `5`:
		```text
		pop 1 (d=0) → enqueue 2, 3 (d=1)
		pop 2 (d=1) → enqueue 4 (d=2)
		pop 3 (d=1) → 4 already visited
		pop 4 (d=2) → enqueue 5 (d=3)
		pop 5 → return 3 ✅
		```

- ***Clone Graph***
	- Solves: deep-copy every node and edge of a graph (LC 133)
	- Problem: given a node in a connected undirected graph, return a deep copy of every node and every edge.
	- Sample: graph `1—2` → a new `1—2` that shares no node with the original ✅.
	- Code:
		```python
		seen = {}                        # old node → its clone

		def clone(node):
		    if node is None:
		        return None
		    if node in seen:
		        return seen[node]        # already cloned → reuse it
		    copy = Node(node.val)
		    seen[node] = copy            # register BEFORE recursing
		    for nxt in node.neighbors:
		        copy.neighbors.append(clone(nxt))
		    return copy
		```
	- Why: cycles and shared neighbors make a naive copy recurse forever or build duplicate nodes.
	- How:
		- `visited` becomes a map old → clone, not just a set.
		- the map is the visited set AND hands back the existing clone.
		- a shared neighbor reappears → reuse it, don't rebuild.
		- register the copy before recursing → cycles terminate.
		- register after → the first cycle loops forever.
		- BFS variant: same map, a queue of originals.
	- Trace: cloning `1—2`:
		```text
		clone(1) → copy 1', seen {1: 1'}
		└─ clone(2) → copy 2', seen {1: 1', 2: 2'}
		   └─ clone(1) → seen hit → 1'
		1'—2' ✅
		```

- ***DFS on a Graph***
	- Solves: visit everything reachable — connectivity, components
	- Problem: given an adjacency list, visit every node reachable from a start.
		- relaunching from each unvisited node counts connected components
	- Sample: edges `1—2` plus an isolated node `3` → `2` components ✅.
	- Code:
		- recursive:
			```python
			def dfs(node):
			    if node in visited:
			        return
			    visited.add(node)
			    for nxt in adj[node]:
			        dfs(nxt)
			```
		- count components:
			```python
			visited = set()
			count = 0
			for node in adj:                 # every vertex, not just one start
			    if node not in visited:
			        count += 1               # a new region starts here
			        dfs(node)
			```
	- Why: recursion follows one path to its end; the visited set is what stops a cycle.
	- How:
		- one change from the tree version: check `visited` before recursing, add on entry.
		- iterative form: pop from a stack, push unvisited neighbors.
		- relaunch the traversal from every unvisited node; number of launches = number of components.
		- the relaunch on a grid = counting islands.
		- same skeleton as tree DFS, plus `visited` → [[Depth First Search]]
	- Trace: two launches on `1—2` plus `3`:
		```text
		launch 1 → 1 → 2        count = 1
		launch 3 → 3            count = 2 ✅
		```

- ***BFS vs DFS***
	- Solves: which traversal does the problem want?
	- AlgoMonster's rule of thumb:
		- shortest / nearest / level-by-level → BFS
		- explore everything / connectivity / components → either
	- BFS bonus: graphs of unknown or infinite size → word ladder, knight moves
	- DFS bonus: less memory on wide graphs, reaches far-from-root nodes (maze exit)
	- Queue-side mechanics → [[Breadth First Search]]

- ***Matrix as a Graph***
	- Solves: grid problems — regions, distances, reachability on a board
	- AlgoMonster: a matrix IS a graph in disguise
	- Problem: given a grid, a start cell and 4-direction moves, visit every cell reachable from the start.
	- Sample: `[[1,1],[1,0]]` from `(0,0)` → all `4` cells visited ✅.
	- Code:
		```python
		ROWS, COLS = len(grid), len(grid[0])
		OFFSETS = [(-1, 0), (1, 0), (0, -1), (0, 1)]     # up down left right

		queue = deque([start])           # start = (r, c)
		visited = {start}
		while queue:
		    r, c = queue.popleft()
		    for dr, dc in OFFSETS:
		        nr, nc = r + dr, c + dc
		        if (0 <= nr < ROWS and 0 <= nc < COLS    # in-grid first
		                and (nr, nc) not in visited):
		            visited.add((nr, nc))
		            queue.append((nr, nc))
		```
	- Why: a matrix is a graph in disguise — cell `(r, c)` is a vertex, each offset is an edge.
	- How:
		- neighbors = 4-direction offsets, 8 with diagonals.
		- bounds check BEFORE pushing → else crash / wraparound.
		- `visited` = a set of tuples, or a repaint of the cell itself.
	- Trace: BFS rings on a 2×2 grid:
		```text
		d=0: (0,0)
		d=1: (0,1), (1,0)
		d=2: (1,1)   ← reached twice, enqueued once
		```
	- Flood fill (LC 733):
		- Problem: given a grid, a start cell, its color and a new color, repaint the connected region of that color.
		- Sample: `[[1,1],[1,0]]`, start `(0,0)`, color `1` → `2` → `[[2,2],[2,0]]` ✅.
		- Code:
			```python
			def fill(r, c):
			    if not (0 <= r < ROWS and 0 <= c < COLS):
			        return                 # out of grid
			    if grid[r][c] != color:
			        return                 # wrong color, or already painted
			    grid[r][c] = new            # paint = mark visited
			    for dr, dc in OFFSETS:
			        fill(r + dr, c + dc)
			```
		- Why: the region is exactly one connected component of equal color.
		- How: painting is the visited mark; return on out-of-grid or a different color, so no extra set is needed.
		- Trace: fill from `(0,0)`, color `1` → `2`:
			```text
			(0,0) 1→2     up, left out of grid
			├─ (1,0) 1→2   up is 2 now; (1,1) is 0 → stop
			└─ (0,1) 1→2   left is 2 now; (1,1) is 0 → stop
			[[2,2],[2,0]] — 3 cells ✅
			```
	- Number of islands (LC 200):
		- Problem: given a grid of `"1"` land and `"0"` water, return how many connected land regions it has.
		- Sample: `[["1","1","0"],["0","1","0"]]` → `1` ✅.
		- Code:
			```python
			count = 0
			for r in range(ROWS):
			    for c in range(COLS):
			        if grid[r][c] == "1":  # unvisited land
			            count += 1         # one more island
			            sink(r, c)         # erase the whole island
			```
		- Why: one DFS erases a whole island, so each relaunch is exactly one island.
		- How: `sink` is the flood fill that repaints `"1"` → `"0"`; relaunch from every still-unvisited land cell.
		- Trace: relaunch at `(0,0)`:
			```text
			1 1 0     launch (0,0)
			0 1 0     sink → (0,0) (0,1) (1,1)
			          no "1" left → count = 1 ✅
			```
	- Knight minimum moves:
		- Problem: given a knight's start and target square on an infinite board, return the fewest moves between them.
		- Sample: `(0,0)` → `(1,2)` → `1` ✅.
		- Code:
			```python
			JUMPS = [(1,2),(2,1),(-1,2),(-2,1),
			         (1,-2),(2,-1),(-1,-2),(-2,-1)]
			moves = 0
			queue = deque([(sr, sc)])
			visited = {(sr, sc)}
			while queue:
			    for _ in range(len(queue)):   # one level = one move
			        r, c = queue.popleft()
			        if (r, c) == (tr, tc):
			            return moves          # first arrival
			        for dr, dc in JUMPS:
			            nxt = (r + dr, c + dc)
			            if nxt not in visited:
			                visited.add(nxt)  # infinite board: no bounds
			                queue.append(nxt)
			    moves += 1
			```
		- Why: every knight move costs 1, so a BFS level is exactly one move; first arrival = fewest moves.
		- How: BFS from the start, 8 jump offsets instead of 4; the level loop counts moves; no bounds check on an infinite board.
		- Trace: `(0,0)` → `(1,2)`:
			```text
			moves 0: (0,0)
			moves 1: (1,2) ✅ + 7 other jumps
			```
	- Walls and gates (LC 286):
		- Problem: given a grid of gates `0`, walls `-1` and empty rooms, fill every room with its distance to the nearest gate.
		- Sample: `[[INF, 0]]` → `[[1, 0]]` ✅.
		- Code:
			```python
			queue = deque()
			for r in range(ROWS):
			    for c in range(COLS):
			        if grid[r][c] == 0:       # a gate: distance 0
			            queue.append((r, c))
			while queue:
			    r, c = queue.popleft()
			    for dr, dc in OFFSETS:
			        nr, nc = r + dr, c + dc
			        if (0 <= nr < ROWS and 0 <= nc < COLS
			                and grid[nr][nc] == EMPTY):   # unpainted room
			            grid[nr][nc] = grid[r][c] + 1     # ripple outward
			            queue.append((nr, nc))
			```
		- Why: all gates are sources at distance 0, so one multi-source BFS gives every room its nearest gate.
		- How:
			- enqueue ALL gates at level 0
			- distances ripple outward from every gate at once
			- expand only into EMPTY cells
			- paint `grid[r][c] + 1` as you go
			- one sweep fills every room with its NEAREST gate distance
		- Trace: one gate at `(0,1)`:
			```text
			[[INF, 0]]
			gate (0,1) d=0 → room (0,0) = 0 + 1
			[[1, 0]] ✅
			```
	- Pacific Atlantic water flow (LC 417):
		- Problem: given a height matrix, return every cell whose water reaches both oceans.
			- Pacific = top/left edges; Atlantic = bottom/right edges
		- Sample: `[[1,2],[4,3]]` → `(0,1)`, `(1,0)`, `(1,1)` — 3 cells ✅.
		- Code:
			```python
			def flow(r, c, seen):            # climb uphill from an ocean
			    if (r, c) in seen:
			        return
			    seen.add((r, c))
			    for dr, dc in OFFSETS:
			        nr, nc = r + dr, c + dc
			        if (0 <= nr < ROWS and 0 <= nc < COLS
			                and heights[nr][nc] >= heights[r][c]):
			            flow(nr, nc, seen)
			```
		- Why: water flows downhill, so searching uphill from the oceans answers reachability for every cell at once.
		- How:
			- Pacific seeds = top row + left column.
			- Atlantic seeds = bottom row + right column.
			- answer = cells in BOTH seen sets → 2 sweeps instead of one search per cell.
		- Trace: two reverse passes on a 2×2:
			```text
			Pacific seeds: (0,0) (0,1) (1,0)
			  (0,0) → (0,1) → (1,1); (0,0) → (1,0)
			  ⇒ Pacific: all 4 cells
			Atlantic seeds: (1,0) (1,1) (0,1)
			  (1,1) → (1,0); (1,0) → nothing higher
			  ⇒ Atlantic: (1,0) (1,1) (0,1)
			both ⇒ (0,1) (1,0) (1,1) ✅
			```

- ***Implicit Graphs***
	- Solves: fewest moves between states when nothing looks like a graph
	- Problem: given a start state, a goal test and a `neighbors(state)` generator, return the fewest moves from start to any goal.
	- Sample: states `0 → 1 → 2`, start `0`, goal `2` → `2` moves ✅.
	- Code:
		```python
		queue = deque([start])
		visited = {start}
		moves = 0
		while queue:
		    for _ in range(len(queue)):       # one level = one move
		        state = queue.popleft()
		        if is_goal(state):
		            return moves               # first arrival = fewest moves
		        for nxt in neighbors(state):   # one move = one edge
		            if nxt not in visited:
		                visited.add(nxt)
		                queue.append(nxt)
		    moves += 1
		```
	- Why: states are vertices and moves are edges, so BFS still gives the fewest moves.
	- How: queue + a visited set of states; the level loop counts moves.
		- `neighbors(state)` replaces the adjacency list — it is never built.
	- Trace: three states in a line:
		```text
		moves 0: 0
		moves 1: 1
		moves 2: 2 ✅
		```
	- Word ladder (LC 127):
		- Problem: given begin and end words plus a word list, return the shortest one-letter-change chain length, or 0.
		- Sample: `hot → dot → dog` → `3` words ✅.
		- Code:
			```python
			buckets = defaultdict(list)
			for word in words:
			    for i in range(len(word)):
			        buckets[word[:i] + "*" + word[i+1:]].append(word)
			# neighbors(word) = the union of its buckets
			```
		- Why: each word is a state and a one-letter change is an edge, so BFS finds the shortest chain.
		- How:
			- neighbors = words one letter away (`hot → dot → dog`).
			- bucket by wildcard patterns → `h*t` lists every word matching there.
			- neighbors(word) = the union of its buckets.
			- pairwise scanning → O(N²L); buckets make neighbors O(L).
		- Trace: `hot` → `dot` → `dog`:
			```text
			hot ── *ot ──> dot ── do* ──> dog ✅  (3 words)
			```
	- Open the lock (LC 752):
		- Problem: given a lock at `"0000"`, a target and deadends, return the fewest turns to the target, or -1.
		- Sample: `"0000"` → `"0001"` → `1` turn ✅.
		- Code:
			```python
			def neighbors(state):
			    for i in range(4):
			        for d in (-1, 1):
			            digit = (int(state[i]) + d) % 10
			            yield state[:i] + str(digit) + state[i + 1:]
			```
		- Why: a 4-digit string is a state and one wheel turn is an edge, so BFS gives the fewest turns.
		- How:
			- skip deadends at enqueue; mark visited at enqueue; one level = one turn.
			- 8 neighbors per state, all in one BFS level.
		- Trace: `"0000"` → `"0001"`:
			```text
			turn 0: 0000
			turn 1: 9000, 1000, 0900, 0100, 0090, 0010, 0009, 0001 ✅
			```
	- Sliding puzzle (LC 773):
		- Problem: given a 2×3 board with tiles `1`-`5` and a blank `0`, return the fewest moves to sort it, or -1 if impossible.
		- Sample: `[[1,2,3],[4,0,5]]` → `1` move ✅.
		- Code:
			```python
			def neighbors(state):
			    i = state.index(0)
			    r, c = divmod(i, 3)
			    for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
			        nr, nc = r + dr, c + dc
			        if 0 <= nr < 2 and 0 <= nc < 3:
			            j = nr * 3 + nc
			            nxt = list(state)
			            nxt[i], nxt[j] = nxt[j], nxt[i]   # swap 0 with a tile
			            yield tuple(nxt)
			```
		- Why: a whole board layout is one state and one swap is one edge, so BFS gives the fewest shuffles.
		- How: flatten the board to a tuple; swap the `0` with an in-bounds tile; the goal is `"123450"`.
			- board layout = one vertex.
		- Trace: one swap sorts the sample:
			```text
			1 2 3        1 2 3
			4 0 5   →    4 5 0 ✅
			```

- ***Topological Sort***
	- Solves: order tasks so every dependency comes first — directed, ACYCLICAL graphs only
	- Vocabulary: in-degree = edges pointing INTO a node
		- Kahn's algorithm = BFS that enqueues only indegree-0 nodes
	- Problem: given a directed graph, return an order where every node follows all nodes pointing into it.
		- a cycle → no such order → None
	- Sample: edges `4→2, 5→2, 2→1` → `[4, 5, 2, 1]` ✅.
	- Code:
		```python
		indegree = {node: 0 for node in adj}
		for node in adj:
		    for nxt in adj[node]:
		        indegree[nxt] += 1       # count in-edges

		order = []
		queue = deque(n for n in indegree if indegree[n] == 0)
		while queue:
		    node = queue.popleft()
		    order.append(node)           # pop order = topo order
		    for nxt in adj[node]:
		        indegree[nxt] -= 1
		        if indegree[nxt] == 0:   # all deps processed
		            queue.append(nxt)
		return order if len(order) == len(adj) else None   # None = cycle
		```
	- Why: a node can be placed only after every dependency is placed, which is exactly in-degree 0.
	- How:
		- count every node's in-degree.
		- queue all in-degree 0 nodes → nothing blocks them.
		- pop → append to the order → decrement each neighbor.
		- a neighbor drops to 0 → enqueue it.
		- queue empties before all nodes are out → a cycle → impossible.
		- the order is NOT unique → any valid order passes.
		- want the UNIQUE order → one extra check, see Reconstructing Sequence.
	- Trace: edges `4→2, 5→2, 2→1`:
		```text
		in-degrees: 4→0, 5→0, 2→2, 1→1
		queue [4,5]
		pop 4 → order [4]       → 2 drops to 1
		pop 5 → order [4,5]     → 2 drops to 0 → enqueue 2
		pop 2 → order [4,5,2]   → 1 drops to 0 → enqueue 1
		pop 1 → order [4,5,2,1] ✅ all 4 nodes out
		```
	- Reconstructing sequence (LC 444):
		- Problem: given `original` over `1..n` and a list of its subsequences, decide whether the rebuild is unique.
		- Sample: `original = [1, 2, 3]`, seqs `[[1, 2], [1, 3]]` → `false` ✅.
		- Code:
			```python
			    def sequence_reconstruction(original, seqs):
			        n = len(original)
			        adj = {i: set() for i in range(1, n + 1)}
			        indegree = {i: 0 for i in range(1, n + 1)}
			        for seq in seqs:
			            if any(v not in adj for v in seq):
			                return False                # a number outside 1..n
			            for a, b in zip(seq, seq[1:]):
			                if b not in adj[a]:         # one edge per pair
			                    adj[a].add(b)
			                    indegree[b] += 1
			        queue = deque(i for i in range(1, n + 1) if indegree[i] == 0)
			        order = []
			        while queue:
			            if len(queue) > 1:              # two free nodes → two orders
			                return False
			            node = queue.popleft()
			            order.append(node)
			            for nxt in adj[node]:
			                indegree[nxt] -= 1
			                if indegree[nxt] == 0:
			                    queue.append(nxt)
			        return order == original            # unique AND in the right order
			```
		- Why: each adjacent pair is an "X before Y" edge → the rebuild is a topo order; UNIQUE needs a queue that never branches.
		- How:
			- build one edge per adjacent pair; the `set` kills repeated pairs that would double-count in-degree.
			- reject any number outside `1..n` before building anything.
			- uniqueness test: more than one node in the queue → the next pick is free → two or more valid orders.
			- a number that appears in no subsequence keeps in-degree 0 → it surfaces in the queue early → the same test catches it.
			- Kahn's algorithm unchanged, plus that one check — see the template above.
		- Trace — `original = [1, 2, 3]`, seqs `[[1, 2], [1, 3]]`:
			```text
			edges 1→2, 1→3       in-degrees 1:0  2:1  3:1
			queue [1] → pop 1 → order [1] → 2 and 3 both drop to 0
			queue [2, 3]         ← two ready nodes ⇒ the next pick is free
			return false ✅      ([1,2,3] and [1,3,2] both reconstruct the seqs)
			```
	- Task scheduling 2 (parallel, with durations):
		- Problem: given tasks, durations and `[a, b]` requirements, return the minimum total time with unlimited parallelism.
		- Sample: tasks `a b c d`, times `[1, 1, 2, 1]`, reqs `a→b, c→b, b→d` → `4` ✅.
		- Code:
			```python
			    def min_time(tasks, times, requirements):
			        adj = defaultdict(list)
			        indegree = {t: 0 for t in tasks}
			        duration = dict(zip(tasks, times))
			        for a, b in requirements:
			            adj[a].append(b)
			            indegree[b] += 1
			        finish = {t: 0 for t in tasks}       # earliest end time
			        queue = deque(t for t in tasks if indegree[t] == 0)
			        while queue:
			            t = queue.popleft()
			            finish[t] += duration[t]         # start after every parent ended
			            for nxt in adj[t]:
			                finish[nxt] = max(finish[nxt], finish[t])   # wait for the slowest parent
			                indegree[nxt] -= 1
			                if indegree[nxt] == 0:
			                    queue.append(nxt)
			        return max(finish.values())
			```
		- Why: with unlimited parallelism the answer is the longest dependency CHAIN — every task starts when its last parent ends.
		- How:
			- `finish[t]` = the max end time over its parents = its earliest possible start.
			- a node is popped only at in-degree 0 → every parent already contributed → add its own duration.
			- `max` on the way in: a node waits for its SLOWEST parent, not for its first.
			- the answer is `max(finish.values())`, not the last node popped — the last pop need not end the longest chain.
			- topo sort + a longest-path DP; no heap, because no capacity limit exists.
		- Trace — `a 1, c 2, b 1, d 1`, deps `a→b, c→b, b→d`:
			```text
			in-degrees a 0, c 0, b 2, d 1
			pop a → finish a = 1 → b waits to 1
			pop c → finish c = 2 → b waits to 2 → in-degree 0 → enqueue b
			pop b → finish b = 2 + 1 = 3 → d waits to 3
			pop d → finish d = 3 + 1 = 4 ✅ longest chain c → b → d = 2 + 1 + 1
			```
	- Course schedule (LC 207 / 210):
		- Problem: given a course count and prerequisite pairs, decide whether all courses can be finished.
			- LC 210 returns the order itself
		- Sample: `2` courses, `[[1,0]]` (take `0` before `1`) → `true` ✅.
		- Code:
			```python
			def can_finish(num_courses, prerequisites):
			    adj = defaultdict(list)
			    indegree = [0] * num_courses
			    for course, pre in prerequisites:
			        adj[pre].append(course)      # pre before course
			        indegree[course] += 1
			    queue = deque(i for i in range(num_courses) if indegree[i] == 0)
			    seen = 0
			    while queue:
			        node = queue.popleft()
			        seen += 1                    # LC 210: order.append(node)
			        for nxt in adj[node]:
			            indegree[nxt] -= 1
			            if indegree[nxt] == 0:
			                queue.append(nxt)
			    return seen == num_courses       # short → a cycle
			```
		- Why: prerequisites are directed edges, so a valid course order is a topological order.
		- How:
			- build edges from prerequisites: "b before a" → `adj[b].append(a)`.
			- LC 207 → full-length order = schedule possible.
			- LC 210 → return the order itself.
		- Trace: `2` courses, `[[1,0]]`:
			```text
			edge 0 → 1, indegree [0, 1]
			queue [0] → pop 0, seen 1 → 1 drops to 0 → enqueue 1
			pop 1, seen 2 = 2 ✅ true
			```
	- Alien dictionary (LC 269):
		- Problem: given words sorted by an unknown alphabet, return any order of its letters, or `""` if the data is invalid.
		- Sample: `["wrt", "wrf"]` → `t` before `f`, e.g. `"wrtf"` ✅.
		- Code:
			```python
			def alien_order(words):
			    adj = {c: set() for word in words for c in word}
			    for w1, w2 in zip(words, words[1:]):
			        for a, b in zip(w1, w2):
			            if a != b:
			                adj[a].add(b)            # a comes before b
			                break
			        else:
			            if len(w1) > len(w2):        # prefix trap: "abc" before "ab"
			                return ""
			    indegree = {c: 0 for c in adj}
			    for c in adj:
			        for nxt in adj[c]:
			            indegree[nxt] += 1
			    queue = deque(c for c in indegree if indegree[c] == 0)
			    order = []
			    while queue:
			        c = queue.popleft()
			        order.append(c)
			        for nxt in adj[c]:
			            indegree[nxt] -= 1
			            if indegree[nxt] == 0:
			                queue.append(nxt)
			    return "".join(order) if len(order) == len(adj) else ""
			```
		- Why: each first differing letter pair is a directed edge, so a valid alphabet is a topological order.
		- How:
			- consecutive word pairs → ONE edge between their first differing letters; the rest is noise.
			- topo order = the alphabet; a cycle → no valid alphabet.
			- prefix trap: `abc` directly before `ab` → invalid data.
			- worked example: `wrt` before `wrf` → t before f.
		- Trace: `["wrt", "wrf"]`:
			```text
			wrt / wrf → first difference t vs f → edge t → f
			in-degrees: w 0, r 0, t 0, f 1
			queue [w, r, t] → order w r t f ✅  (any order with t before f)
			```

- ***Dijkstra: Weighted Shortest Path***
	- Solves: fewest-COST path when edges carry different weights
	- One idea: BFS + a min-heap → the heap replaces the plain queue
		- pop the cheapest-so-far vertex, relax its neighbors → see [[Heap]]
	- Person-named academic algorithms (MST, Bellman-Ford) → near-zero interview ROI → skip them

- ***When to reach for graph thinking***
	- "grid + regions / shortest steps" → matrix as a graph
	- "dependencies / must come before" → topological sort
	- "states + moves" → implicit graph, BFS for fewest moves
	- "connectivity / how many groups" → DFS relaunches, count launches
	- "nearest / fewest" anywhere → BFS with a visited set
	- Nothing looks like a graph → the reframe IS the problem

- ***Gotchas***
	- Undirected edge added one way → the neighbor never sees you back
	- Marking visited at DEQUEUE → the same node enters the queue twice → grids blow up
	- Grid neighbor push without a bounds check → crash or wraparound
	- Multi-source BFS forgotten → start from ALL sources, not one
	- No visited set on a cyclic graph → infinite loop
	- Topo sort without the processed-count check → a cycle slips through
	- Flood fill without the original-color guard → repaints the whole grid

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| BFS shortest path | queue from start; first arrival wins | dist map + visited at enqueue | 1971 |
| Clone graph | register the clone before recursing | old → clone map | 133 |
| DFS components | relaunch from every unvisited node | launch count = components | 323 |
| Matrix as graph | cells are vertices; offsets are edges | 4 or 8 offsets; paint = visited | 733, 200, 1197, 286, 417 |
| Implicit graph | neighbors(state) instead of an adjacency list | state + goal test | 127, 752, 773 |
| Topological sort | enqueue indegree 0; pop, decrement | indegree + queue width (1 ⇒ unique) | 207, 210, 269, 444 |
| Topo + longest path | finish = duration + max(parent) | finish[] per node | Task Scheduling 2 |
| Dijkstra | min-heap replaces the queue; relax on pop | edge weights + dist relax | 743 |

- Invariants that never change:
	- a graph is vertices + edges → every other view is derived
	- graphs loop → every traversal carries a visited set
	- mark visited at ENQUEUE, never at dequeue
	- undirected edge → add it BOTH ways
	- first BFS arrival = fewest edges (lowest cost with a heap)
	- topo: enqueue only indegree-0; short output = a cycle
	- topo order is unique ⇔ the queue never holds more than one node
