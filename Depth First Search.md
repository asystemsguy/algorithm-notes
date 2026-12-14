- Tier: core

- ***What changed from the array loop***
	- The problem changed:
		- a loop walks one dimension until it runs out of indices; a tree splits into two at every node
		- there is no length to count against — `node.left` and `node.right` decide when to stop
		- the answer is not a running best; it is assembled from two sub-answers on the way back up
		- every index is visited once by the loop; every node is visited once by a call, and the call is the visit
	- The solution changed:
		- `for i in range(n)` becomes `go(node)`, invoked per child instead of stepping `i`
		- the loop's exit test becomes the base case, `node is None`, returning the empty answer
		- no accumulator: the return value carries the answer, e.g. `1 + max(left, right)`
		- context that must survive downward travels as an argument (`max_so_far`, `lo`, `hi`), not a global
		- depth costs O(h) call frames; a 100k-deep chain needs the explicit-stack form
	- One-line delta: **a loop advances a counter; recursion splits the input and combines two returns.**

- ***The One Template***
	- Every pattern in this note uses the same skeleton
	- AlgoMonster's trick: think like a node
		- a node knows only its own value + its children
		- solve one node's job, let recursion do the rest
	- DFS on a tree = pre-order traversal with a job to do
	- The skeleton:
		```python
		def go(node):
		    if node is None:                # base case: empty subtree
		        return <answer for empty>
		    <do this node's work>           # before the calls = pre-order
		    go(node.left)
		    go(node.right)
		    return <answer for this subtree>
		```
	- Retracing when a branch is exhausted = backtracking, same family
	- The knobs per pattern:
		- max depth → return `1 + max(left, right)` up
		- visible node → carry `max_so_far` down, count nodes that beat it
		- balanced → return height, -1 flags imbalance
		- subtree match → sameTree test at every node
		- invert → swap children, then recurse
		- valid BST → carry min/max bounds down
		- insert into BST → compare, descend one side
		- LCA on BST → first split point
		- reconstruct → preorder root + inorder split
		- serialize → preorder with null markers
		- general LCA → post-order combine
	- Where the work sits picks the traversal:
		- before the calls → pre-order
		- after the calls → post-order
	- Iterative form: same walk with an explicit stack
		- pop a node, push its children → survives a 100k-deep chain

- ***Recursion Basics***
	- Solves: what makes the whole family terminate
	- Two parts, always:
		- base case → smallest input, answered directly
		- recursive step → call on a strictly smaller input
	- Every call shrinks the problem → guaranteed to bottom out
	- Calls stack up going down, answers combine coming back up
	- Problem: given a non-negative integer `n`, return `n!`.
	- Sample: `n = 4` → 24 ✅.
	- Code:
		```python
		def fact(n):
		    if n == 0:              # base case
		        return 1
		    return n * fact(n - 1)  # smaller input: n - 1
		```
	- Why: each call adds one factor, and the chain ends at the known `0! = 1`.
	- How: bottom-up — the parent multiplies `n` by whatever the child returned.
	- Trace:
		```text
		fact(4) = 4 · fact(3)
		        = 4 · 3 · fact(2)
		        = 4 · 3 · 2 · fact(1)
		        = 4 · 3 · 2 · 1 · fact(0)
		        = 24 ✅
		```

- ***Two Styles: Carry Down vs Return Up***
	- Solves: which way the information flows
	- The core AlgoMonster split:
		- top-down → carry state DOWN as arguments
		- bottom-up → return values UP and combine
	- Carry state down (top-down):
		```python
		def go(node, state):
		    if node is None:
		        return
		    <use state>            # parent handed you this
		    go(node.left, state)   # children get it too
		    go(node.right, state)
		```
	- Return value up (bottom-up):
		```python
		def go(node):
		    if node is None:
		        return <base>
		    left = go(node.left)
		    right = go(node.right)
		    return <combine node, left, right>
		```
	- Return-up style = divide and conquer → merge sort's shape
	- Pick by the question:
		- answer needs ancestors (max so far, bounds) → carry down
		- answer built from children (depth, height) → return up

- ***Max Depth of a Tree***
	- Solves: height / depth of a binary tree (LC 104)
	- Problem: given the root of a binary tree, return its maximum depth — the number of nodes on the longest root-to-leaf path.
	- Sample: chain `1 → 2 → 3` → 3 ✅.
	- Code:
		```python
		def max_depth(node):
		    if node is None:
		        return 0
		    return 1 + max(max_depth(node.left), max_depth(node.right))
		```
	- Why: a subtree's depth depends only on its own children, never on its ancestors.
	- How: bottom-up — each call returns its height, and the parent adds 1 to the taller child.
		- empty tree → 0, a leaf → 1
	- Trace:
		```text
		1
		└─ 2
		   └─ 3     ← leaf: 1 + max(0, 0) = 1
		go(2) = 1 + max(1, 0) = 2
		go(1) = 1 + max(2, 0) = 3 ✅
		```

- ***Visible Tree Node***
	- Solves: count nodes with no strictly greater ancestor (LC 1448)
	- Problem: given a binary tree, count the nodes visible from the root.
		- visible = no strictly greater value on the path above
	- Sample: `5 4 3 x x 8 x x 6 x x` → 3 ✅ (nodes 5, 8, 6).
	- Code:
		```python
		def visible(node, max_so_far):
		    if node is None:
		        return 0
		    count = 1 if node.val >= max_so_far else 0
		    child_max = max(max_so_far, node.val)
		    return (count
		            + visible(node.left, child_max)
		            + visible(node.right, child_max))
		```
	- Why: visibility depends only on the greatest value above, so that context must travel down.
	- How: top-down — carry `max_so_far` and count the node if `node.val >= max_so_far`.
		- start the max at `-inf` → the root is always visible
		- both children get `max(max_so_far, node.val)`
	- Trace:
		```text
		5          5 ≥ -inf → visible, max → 5
		├─ 4       4 < 5 → hidden
		│  ├─ 3    3 < 5 → hidden
		│  └─ 8    8 > 5 → visible, max → 8
		└─ 6       6 > 5 → visible, max → 6
		total 3 ✅
		```

- ***Balanced Binary Tree***
	- Solves: is every node's left/right height diff ≤ 1 (LC 110)
	- Problem: given a binary tree, return whether every node's two subtree heights differ by at most 1.
	- Sample: chain `1 → 2 → 3` → False ✅ (root diff = 2).
	- Code:
		```python
		def height(node):
		    if node is None:
		        return 0
		    left = height(node.left)
		    right = height(node.right)
		    if left == -1 or right == -1:
		        return -1
		    if abs(left - right) > 1:
		        return -1
		    return 1 + max(left, right)
		```
	- Why: an imbalance deep down must stop the whole tree, so the verdict travels up with the height.
	- How: bottom-up with a sentinel — return the height, or -1 as soon as a child is -1 or the two sides differ by more than 1.
		- -1 works because heights are never negative
		- one pass O(n); recomputing heights at every node is O(n²)
	- Trace:
		```text
		1
		└─ 2
		   └─ 3        3: height 1
		                2: left 1, right 0 → 2
		                1: left 2, right 0 → diff 2 → -1 ✅ False
		```

- ***Subtree of Another Tree***
	- Solves: does `subroot` appear inside `root` (LC 572)
	- Problem: given trees `root` and `subroot`, return whether `subroot` appears inside `root` with the same shape and values.
	- Sample: `root = [3,4,5,1,2]`, `subroot = [4,1,2]` → True ✅.
	- Code:
		```python
		def same(a, b):
		    if a is None and b is None:
		        return True
		    if a is None or b is None:
		        return False
		    return (a.val == b.val
		            and same(a.left, b.left)
		            and same(a.right, b.right))
		```
		- the DFS reuses `same` at every node:
			```python
			def is_subtree(root, subroot):
			    if root is None:
			        return subroot is None
			    return (same(root, subroot)
			            or is_subtree(root.left, subroot)
			            or is_subtree(root.right, subroot))
			```
	- Why: a match is a local shape+value test, and every node is a possible start.
	- How: `same` compares two trees node by node; `is_subtree` tries it at each node and or-chains into both children.
		- the or-chain is DFS: first match wins
	- Trace:
		```text
		root 3
		├─ 4            same(4, 4): values equal
		│  ├─ 1         1 == 1 ✅
		│  └─ 2         2 == 2 ✅ → subtree found
		└─ 5
		```

- ***Invert Binary Tree***
	- Solves: mirror every subtree (LC 226)
	- Problem: given the root of a binary tree, mirror it by swapping every node's left and right children, and return the root.
	- Sample: `[4,2,7,1,3,6,9]` → `[4,7,2,9,6,3,1]` ✅.
	- Code:
		```python
		def invert(node):
		    if node is None:
		        return node
		    node.left, node.right = node.right, node.left
		    invert(node.left)
		    invert(node.right)
		    return node
		```
	- Why: each subtree mirrors independently, so the swap can be done at every node in one pass.
	- How: swap the two children first, then recurse into both.
	- Trivia: the Homebrew author famously failed this at Google.
	- Trace:
		```text
		     4                4
		    / \              / \
		   2   7      →     7   2
		  / \ / \          / \ / \
		 1  3 6  9        9  6 3  1
		```

- ***Binary Search Tree***
	- Solves: anything that exploits left < node < right
	- The property:
		- all left descendants < node < all right descendants
		- inorder traversal of a BST = sorted list
	- The ordering prunes whole subtrees: one comparison discards a side.
	- Valid BST (LC 98):
		- Problem: given the root of a binary tree, return whether it is a valid BST.
		- Sample: `[2,1,3]` → True; `[5,1,4,null,null,3,6]` → False ✅.
		- Code:
			```python
			def valid(node, lo, hi):
			    if node is None:
			        return True
			    if not (lo < node.val < hi):
			        return False
			    return (valid(node.left, lo, node.val)
			            and valid(node.right, node.val, hi))
			```
		- Why: validity is a range inherited from every ancestor, not just from the parent.
		- How: carry `(lo, hi)` down; a node must satisfy `lo < val < hi`.
			- left child gets `hi = node.val`
			- right child gets `lo = node.val`
		- Trace:
			```text
			5            (-inf, +inf) ✅
			├─ 1         (-inf, 5)    ✅
			└─ 4         (5, +inf)    ✗  4 is not > 5
			   ├─ 3      range already broken
			   └─ 6
			```
		- Trap: checking only the immediate parent.
			- a deep node can break an ancestor's bound, not its parent's
	- Insert into BST (LC 701):
		- Problem: given a BST root and a value, insert the value and return the root, keeping the BST property.
		- Sample: `[4,2,7,1,3]`, insert `5` → `5` becomes the left child of `7` ✅.
		- Code:
			```python
			def insert(node, val):
			    if node is None:
			        return Node(val)
			    if val < node.val:
			        node.left = insert(node.left, val)
			    else:
			        node.right = insert(node.right, val)
			    return node
			```
		- Why: the ordering allows exactly one legal slot, so one root-to-leaf path is enough.
		- How: compare and descend one side; the first `None` becomes the new leaf.
			- each return re-links the parent to the same or new child
		- Trace:
			```text
			4
			├─ 2
			│  ├─ 1
			│  └─ 3
			└─ 7
			   └─ 5     ← 5 > 4 → right; 5 < 7 → left; empty slot
			```
	- LCA on a BST (LC 235):
		- Problem: given a BST and two nodes `p` and `q`, return their lowest common ancestor.
		- Sample: root `6`, `p = 2`, `q = 8` → 6 ✅.
		- Code:
			```python
			def lca_bst(node, p, q):
			    if p.val < node.val and q.val < node.val:
			        return lca_bst(node.left, p, q)
			    if p.val > node.val and q.val > node.val:
			        return lca_bst(node.right, p, q)
			    return node
			```
		- Why: ordering means the first node between the two values is where their paths split.
		- How: descend left while both values are smaller, right while both are larger.
			- the first node that is not both → `p ≤ node ≤ q` → the LCA
		- Trace:
			```text
			6        2 < 6 and 8 > 6 → split, 6 is the LCA ✅
			├─ 2     (p)
			└─ 8     (q)
			```

- ***Reconstruct from Preorder and Inorder***
	- Solves: rebuild the exact tree from two traversals (LC 105)
	- Problem: given `preorder` and `inorder` of a binary tree with unique values, rebuild and return the tree.
	- Sample: preorder `[3,9,20,15,7]`, inorder `[9,3,15,20,7]` → `3(9, 20(15, 7))` ✅.
	- Code:
		```python
		def build(preorder, inorder):
		    if not inorder:
		        return None
		    i = inorder.index(preorder[0])   # root's split point
		    root = Node(preorder[0])
		    root.left = build(preorder[1:i+1], inorder[:i])
		    root.right = build(preorder[i+1:], inorder[i+1:])
		    return root
		```
	- Why: preorder names the root first, and inorder says which values sit left and right of it.
	- How:
		- `preorder[0]` is the root
		- its position in inorder splits the two subtrees
		- recurse on both halves; both lists shrink every call
		- base case = empty inorder
	- Trace:
		```text
		preorder [3,9,20,15,7]   inorder [9,3,15,20,7]
		root 3 → split [9] | [15,20,7]
		├─ left  [9]        → 9, leaf
		└─ right [15,20,7]  → root 20 → split [15] | [7]
		3(9, 20(15, 7)) ✅
		```

- ***Serialize and Deserialize***
	- Solves: tree → string → the same tree (LC 297)
	- Problem: given a binary tree, turn it into a string and turn that string back into the same tree.
	- Sample: `1(2, 3(4, 5))` → `1 2 x x 3 4 x x 5 x x` → the same tree ✅.
	- Code:
		```python
		def serialize(node):
		    if node is None:
		        return "x "
		    left = serialize(node.left)
		    right = serialize(node.right)
		    return str(node.val) + " " + left + right
		```
		- deserialize reads the same preorder stream back:
			```python
			def deserialize(tokens):
			    val = tokens.popleft()
			    if val == "x":
			        return None
			    node = Node(int(val))
			    node.left = deserialize(tokens)
			    node.right = deserialize(tokens)
			    return node
			```
	- Why: values alone cannot record shape, so every null must be written out.
	- How: serialize writes preorder with `x` for every null; deserialize consumes one token per call.
		- format: preorder, space-separated, `x` = null
		- the token queue must be shared, not copied
	- Trace:
		```text
		     1
		    / \
		   2   3
		      / \
		     4   5
		serialize → "1 2 x x 3 4 x x 5 x x"
		deserialize: 1 → left 2 (x, x) → right 3 → 4 (x, x) → 5 (x, x) ✅
		```

- ***Lowest Common Ancestor (General)***
	- Solves: LCA in ANY binary tree, no ordering to help (LC 236)
	- Problem: given any binary tree and two nodes `p` and `q`, return their lowest common ancestor.
	- Sample: root `3`, `p = 6` on the left, `q = 8` on the right → 3 ✅.
	- Code:
		```python
		def lca(node, p, q):
		    if node is None or node is p or node is q:
		        return node
		    left = lca(node.left, p, q)
		    right = lca(node.right, p, q)
		    if left and right:
		        return node
		    return left or right
		```
	- Why: the answer is assembled from what each subtree found, so children must report before the parent decides.
	- How: post-order — each subtree reports p, q, or the answer already found.
		- p on one side + q on the other → this node is the LCA
		- both on one side → the deeper call already holds the answer
	- Trace:
		```text
		3
		├─ 6     (p) → returns 6
		└─ 8     (q) → returns 8
		left and right both non-null → 3 is the LCA ✅
		```

- ***When to reach for DFS***
	- "height / depth of the tree" → bottom-up return
	- "depends on the path from root" → carry state down
	- "subtree shape or values" → sameTree + try each node
	- "every node does X" (count, sum, max) → one DFS pass
	- "rebuild / flatten the tree" → preorder is the canonical order
	- BST question → the ordering prunes whole subtrees
		- BST = a sorted structure in disguise → also [[Binary Search]]

- ***Gotchas***
	- Trees are acyclic → NO visited set needed
		- graphs DO need one → without it you loop forever
	- Recursion depth = O(h) frames
		- degenerate chain → O(n) frames
		- Python's default limit ~1000 → deep tree overflows
	- Forget the null base case → crash on the first empty child
	- Deserialize with a frozen index/queue → wrong tree
		- the consumption must be shared across calls
	- Valid BST: parent-only check passes invalid trees
		- bounds must tighten all the way down

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Skeleton | base case first, then a strictly smaller call | base case + shrink rule | factorial, every tree walk |
| Return-up aggregate | children return; parent combines with 1 + max | combine fn (max, min, sentinel) | LC 104, LC 110 |
| Carry-down state | put the context in an argument, hand it down | state arg (max so far, bounds) | LC 1448 |
| Match at every node | sameTree here; if not, or-chain the children | the local equality test | LC 572 |
| In-place mutate | do the swap, then recurse into both kids | the action at the node | LC 226 |
| BST ordered descent | compare the value, only one side can hold it | bounds / insert slot / split | LC 98, LC 701, LC 235 |
| Rebuild from two lists | preorder[0] is the root; inorder splits it | split index, halves sliced | LC 105 |
| Preorder codec | write nulls out; read one token per call | null marker + shared reader | LC 297 |
| Post-order combine | children report first, the parent decides | subtree return contract | LC 236 |

- Invariants that never change:
	- base case first: `node is None` returns the empty answer
	- every call works on a strictly smaller subtree
	- carry down = extra argument, return up = combined return
	- one node's logic, recursion handles the rest
