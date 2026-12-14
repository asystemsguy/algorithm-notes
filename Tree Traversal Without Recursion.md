- Tier: advanced

- ***What changed from Depth First Search***
	- The problem changed:
		- DFS already emits the right order; the recursion is the liability, not the logic
		- a skewed tree of 10^5 nodes overflows the call stack
		- the caller must pause mid-walk and resume: BST iterator, k-th smallest
		- or stop early, before the whole tree has been walked
	- The solution changed:
		- the implicit call stack becomes an explicit list you push and pop yourself
		- a frame is "the node plus where to return": `cur` says where to descend, the stack holds ancestors
		- each order keeps its own discipline, so there is no universal loop
		- the visit point moves to a pop, or to a second pop when the node is marked done
	- One-line delta: **DFS gives the order; the explicit stack gives it back with depth and lifetime under your control.**

- ***The One Idea***
	- Solves: traversals that must not recurse — deep trees, early exit, pause and resume
	- Recursion already IS a stack
		- each call frame stores "the node, plus where to come back to"
		- drop the recursion → make that frame explicit → same order, explicit control
	- Each traversal has its own push/pop discipline — there is no universal loop
		- inorder → dive left, visit on pop, then move right
		- preorder → visit on pop, push right then left
		- postorder → visit on pop into a buffer, then reverse; or flag the node twice
	- The sample tree, used by every trace below:
		```text
		        4
		      /   \
		     2     6
		    / \   /
		   1   3 5
		```
	- What each discipline emits from it:
		- inorder 1 2 3 4 5 6
		- preorder 4 2 1 3 6 5
		- postorder 1 3 2 5 6 4

- ***Iterative Inorder***
	- Solves: visit a BST in sorted order — k-th smallest, successor, validate (LC 94, LC 230)
	- Problem: given a binary tree, return its inorder values (left, node, right) without recursion.
	- Sample: the sample tree → `[1, 2, 3, 4, 5, 6]` ✅.
	- Code:
		```python
		def inorder(root):
		    res, stack = [], []
		    cur = root
		    while cur or stack:
		        while cur:                # dive as far left as possible
		            stack.append(cur)
		            cur = cur.left
		        cur = stack.pop()         # nothing further left → this node is next
		        res.append(cur.val)
		        cur = cur.right           # then its right subtree, if any
		    return res
		```
	- Why: a node is only legal after its whole left subtree, so the stack must hold the left spine.
	- How:
		- `cur` = where to keep descending; `stack` = unvisited ancestors, deepest on top
		- inner while pushes every node down the left spine
		- pop → visit → `cur = cur.right`; the outer loop dives left again from there
		- a node is visited exactly once, at its pop
		- `while cur or stack` — both empty means the tree is done
	- Trace — stack state per step:
		```text
		dive 4, 2, 1        stack [4, 2, 1]      cur None
		pop 1 → [1]         cur = 1.right = None
		pop 2 → [1, 2]      cur = 3 → push 3     stack [4, 3]
		pop 3 → [1, 2, 3]   cur None
		pop 4 → [1, 2, 3, 4] cur = 6 → dive 6, 5 stack [6, 5]
		pop 5 → [..., 5]    cur None
		pop 6 → [1..6]      cur None
		stack empty, cur None → done ✅
		```

- ***Iterative Preorder***
	- Solves: parent before children — serialize, clone, path copies, max depth (LC 144)
	- Problem: given a binary tree, return its preorder values (node, left, right) without recursion.
	- Sample: the sample tree → `[4, 2, 1, 3, 6, 5]` ✅.
	- Code:
		```python
		def preorder(root):
		    if not root:
		        return []
		    res, stack = [], [root]
		    while stack:
		        node = stack.pop()
		        res.append(node.val)          # visit immediately
		        if node.right:
		            stack.append(node.right)  # right first …
		        if node.left:
		            stack.append(node.left)   # … so left sits on top and pops first
		    return res
		```
	- Why: a node is finished the moment you see it, so it can be visited on pop — no return state.
	- How:
		- the stack is the frontier of nodes not yet visited
		- push right before left → left pops first → node, left, right
		- no `cur` pointer needed: every pushed node is already a full subtree root
	- Trace — each pop visits one node:
		```text
		pop 4 → [4]        push 6, 2            stack [6, 2]
		pop 2 → [4, 2]     push 3, 1            stack [6, 3, 1]
		pop 1 → [4, 2, 1]  leaf                 stack [6, 3]
		pop 3 → [4, 2, 1, 3] leaf               stack [6]
		pop 6 → [4, 2, 1, 3, 6] push 5          stack [5]
		pop 5 → [4, 2, 1, 3, 6, 5] leaf         stack []
		done ✅
		```

- ***Iterative Postorder***
	- Solves: children before parent — free/delete a tree, expression trees, subtree aggregation (LC 145)
	- Problem: given a binary tree, return its postorder values (left, right, node) without recursion.
	- Sample: the sample tree → `[1, 3, 2, 5, 6, 4]` ✅.
	- Code — reversed preorder, the cheap version:
		```python
		def postorder(root):
		    if not root:
		        return []
		    res, stack = [], [root]
		    while stack:
		        node = stack.pop()
		        res.append(node.val)           # emits node, right, left
		        if node.left:
		            stack.append(node.left)    # mirror of preorder
		        if node.right:
		            stack.append(node.right)
		    return res[::-1]
		```
	- Why: node-right-left is just preorder with the children swapped, and reversing it gives left-right-node.
	- How:
		- same loop as preorder; only the two pushes swap places
		- the buffer collects node → right → left, so one reverse fixes the order
		- no flags or tuple stack → smallest code, O(n) extra for the reverse copy
	- Trace — buffer before the reverse:
		```text
		pop 4 → [4]            push 2, 6        stack [2, 6]
		pop 6 → [4, 6]         push 5           stack [2, 5]
		pop 5 → [4, 6, 5]      leaf             stack [2]
		pop 2 → [4, 6, 5, 2]   push 1, 3        stack [1, 3]
		pop 3 → [4, 6, 5, 2, 3] leaf            stack [1]
		pop 1 → [4, 6, 5, 2, 3, 1] leaf         stack []
		reverse → [1, 3, 2, 5, 6, 4] ✅
		```
	- Variant — visited flag, when the visit must happen in place:
		- push `(node, False)`; on the first pop push `(node, True)` then its children
		- the second pop means both children are done → visit then
		- Code:
			```python
			def postorder(root):
			    res, stack = [], [(root, False)]
			    while stack:
			        node, visited = stack.pop()
			        if not node:
			            continue
			        if visited:
			            res.append(node.val)        # children already emitted
			            continue
			        stack.append((node, True))      # come back after the kids
			        stack.append((node.right, False))
			        stack.append((node.left, False))
			    return res
			```
		- Trace — key steps; `None` frames are popped and skipped:
			```text
			pop (4,F) → push (4,T), (6,F), (2,F)
			pop (2,F) → push (2,T), (3,F), (1,F)
			pop (1,F) → push (1,T) then two None → 1 ✅
			pop (3,F) → push (3,T) then two None → 3 ✅
			pop (2,T) → 2 ✅      both children done
			pop (5,F) → push (5,T) then two None → 5 ✅
			pop (6,T) → 6 ✅
			pop (4,T) → 4 ✅      → [1, 3, 2, 5, 6, 4] ✅
			```

- ***Closest BST Values II***
	- Solves: k values nearest to x in a BST, without flattening the tree (LC 272)
	- Problem: given a BST, an integer `x` and an integer `k`, return the `k` closest values to `x`, sorted ascending.
	- Sample: BST `8(5(3,6), 10(-,11))`, `x = 7`, `k = 4` → `[5, 6, 8, 10]` ✅.
	- Code:
		```python
		def closest_k_values(root, x, k):
		    res, stack = [], []                # res = the k-window, sorted
		    cur = root
		    while cur or stack:
		        while cur:                     # iterative inorder, same discipline
		            stack.append(cur)
		            cur = cur.left
		        cur = stack.pop()
		        if len(res) < k:
		            res.append(cur.val)
		        elif abs(cur.val - x) < abs(res[0] - x):
		            res.pop(0)                 # oldest kept value is the farthest
		            res.append(cur.val)
		        else:
		            break                      # inorder moves away → nothing closer follows
		        cur = cur.right
		    return res
		```
	- Why: inorder hands over values in sorted order, so the k closest form one contiguous window — no sort, no full list.
	- How:
		- drive the inorder loop above; every popped value is the next smallest
		- first k values → fill the window as they come
		- window full → compare the new value with `res[0]`, the smallest kept
		- new is strictly closer → drop `res[0]`, append the new value
		- otherwise stop: values only grow, so their distance to `x` only grows too
		- `res` stays sorted for free, because values arrive sorted
		- two-stack variant: one stack for the predecessor side, one for the successor side
			- pop the closer of the two tops, k times → O(h + k), no window bookkeeping
		- `res.pop(0)` is O(k); a `deque` makes the whole walk O(n) strict
	- Trace — `x = 7`, `k = 4`, inorder 3 5 6 8 10 11:
		```text
		visit 3  → len < 4 → [3]
		visit 5  → len < 4 → [3, 5]
		visit 6  → len < 4 → [3, 5, 6]
		visit 8  → |8−7| = 1 < |3−7| = 4 → drop 3 → [5, 6, 8]
		visit 10 → |10−7| = 3, |5−7| = 2 → not closer → stop
		result [5, 6, 8, 10] ✅
		```

- ***When to reach for an explicit stack***
	- "Iteratively" or "without recursion" in the statement
	- The tree can be 10^5 deep and skewed → recursion would blow the call stack
	- You must stop early — k-th smallest, k closest, first violation
	- You need to pause and resume — BST iterator (LC 173), lazy traversal
	- You need to interleave two traversals — the two-stack form of LC 272
	- Aggregation on the way back up (postorder) without recursion
	- Building a list of all nodes is forbidden by the statement (LC 272 says so outright)

- ***Gotchas***
	- Inorder: forgetting `cur = cur.right` after the pop → the walk stalls, half the tree is lost
	- Inorder: `while stack:` alone, with an empty stack → the loop never runs → empty result
		- the guard must be `while cur or stack`
	- Preorder: pushing left first → mirrored order (node, right, left)
	- Postorder: the reversed buffer is node-right-left → the final reverse is mandatory
	- Postorder in place (free a node after its kids) → only the flag variant does that
	- Empty tree: `stack = [root]` with `root = None` pops `None` → guard with `if not root`
	- Reversed postorder allocates a second O(n) list → misuse when memory is tight
	- Closest values: comparing against `res[-1]` instead of `res[0]` drops the wrong end
	- Closest values: skipping the `break` is still correct, just O(n) instead of O(h + k)
	- Both traversals and windows rely on the BST property — a plain binary tree is not sorted

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Explicit stack | a frame is the node plus where to return | push/pop discipline | LC 94, LC 144, LC 145 |
| Inorder | dive left, pop and visit, then go right | `cur` pointer + visit point | LC 94, LC 230 |
| Preorder | pop, visit it, push right then left | the two push lines | LC 144 |
| Postorder by reversal | mirror preorder, then reverse the buffer | push order + buffer | LC 145 |
| Postorder in place | push the node back marked done, then kids | the done flag | LC 145 |
| Inorder stream window | keep the stack, stop when the window is settled | the stop test + window | LC 173, LC 230, LC 272 |

- Invariants that never change:
	- every node is pushed once and popped once → O(n) time
	- the stack holds the path back to unvisited ancestors → O(h) space
	- a node is visited only when its discipline says it is due
	- inorder over a BST is sorted → sorted answers need no sort
	- preorder and reversed postorder differ only in the two push lines
