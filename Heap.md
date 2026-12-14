- Tier: core

- ***What changed from Sorting***
	- The problem changed:
		- a sort is asked for the whole order; a heap is asked for one rank — kth largest, k closest, the next extreme
		- the input may arrive over time, so there is no array to sort at all (LC 295, LC 264)
		- k is often tiny next to n → ranking all n is work nobody reads
		- the winner can change every turn → a one-shot order cannot follow it (LC 23, LC 767)
	- The solution changed:
		- drop the full ordering: keep only the k best hot, and evict the wrongest on overflow
		- drop the flat O(n log n): each value sinks at most O(log k) levels → O(n log k) time, O(k) space
		- drop stability and the total order: a heap promises the root only, never the interior
		- add a dedup set where the same key can be regenerated (LC 264), and an index for tie-breaks (LC 23)
	- One-line delta: **a sort buys a complete order you never read; a heap buys only the extreme, for O(k) space.**

- ***The One Template***
	- Every top-k pattern in this note uses the same skeleton
	- A bounded heap: keep only the k best so far
		- push everything
		- evict the "wrongest" when size exceeds k
		- the root is the answer
	- Only 3 things change:
		- what you push (the value or its key)
		- which end the heap points to (min or max)
		- what the root means
	- Code:
		```python
		heap = []                     # the k best so far
		for x in arr:
		    heapq.heappush(heap, x)   # or key(x) — what gets compared
		    if len(heap) > k:
		        heapq.heappop(heap)   # over capacity → evict the wrongest
		return heap[0]                # the root is the answer
		```
	- The knobs per pattern:
		- kth largest → MIN-heap capped at k → evict the smallest → root is the kth largest
		- kth smallest → MAX-heap (negated) capped at k → evict the largest → root is the kth smallest
		- k closest → MAX-heap on distance (store `-d`), capped at k → evict the farthest → survivors are the answer
		- streaming → same loop, one push per arrival → running best in O(log k)
		- merge k sorted → cap is one head per list → pop a head, push its successor
	- Why not just sort:
		- heap keeps k elements hot → O(n log k)
		- sort needs the whole array → O(n log n)
		- a stream has no "whole array" → sort isn't even an option

- ***Heap Mechanics***
	- Solves: what a heap actually is — the machinery under every pattern
	- Priority queue = the abstract interface: insert + fetch the extreme
		- hospital triage: severity is the key, arrival order is not
	- Heap = the concrete tree that implements it
	- A complete binary tree stored in a plain array
		- every level full, the last one left-justified
		- complete → height O(log n) → root-to-leaf ops are O(log n)
	- Min-heap rule: parent ≤ children (max-heap: parent ≥ children)
		```python
		# node i → children at 2*i+1 and 2*i+2, parent at (i-1)//2
		# valid min-heap [1, 3, 2, 7, 6, 5] — and NOT sorted:
		#        1
		#      3   2
		#     7 6 5
		```
	- push → append at the end, bubble up → O(log n)
	- pop → swap root with the last leaf, bubble down → O(log n)
	- peek → `heap[0]` → O(1)
	- heapify an existing array → O(n), not O(n log n)
	- The interior is NOT sorted:
		- only the root is special
		- siblings have no left-right order (unlike a BST)
		- pop for order — never index or slice

- ***Language Notes***
	- Solves: how to actually drive a heap in your language
	- Python `heapq`:
		- MIN-heap only — there is no max-heap switch
	- Max-heap by negation:
		```python
		heapq.heappush(heap, -x)         # store negated
		largest = -heapq.heappop(heap)    # negate back on the way out
		```
	- Tuples compare position by position:
		- put the sort key FIRST, the payload after
			```python
			heapq.heappush(heap, (dist, x, y))   # dist drives the order
			```
	- Java:
		- `PriorityQueue` → min-heap by natural order
		- custom order → pass a `Comparator` at construction
		- max-heap → `Collections.reverseOrder()`
	- JS: no built-in heap → be ready to hand-roll one

- ***Top K Family***
	- Solves: "top / bottom / closest k of anything"
	- Same bounded-heap loop every time — only the key changes
	- Kth largest element (LC 215):
		- Problem: given an integer array `nums` and an integer `k`, return the kth largest element.
		- Sample: `nums = [3, 2, 1, 5, 6, 4]`, `k = 2` → `5` ✅.
		- Code:
			```python
			heap = []
			for x in nums:
			    heapq.heappush(heap, x)
			    if len(heap) > k:
			        heapq.heappop(heap)     # drop the smallest
			return heap[0]                  # the kth largest
			```
		- Why: only the k largest ever matter, so a bounded heap beats a full sort.
		- How: min-heap capped at size k; evict the smallest on overflow; the root is the smallest of the k best — the kth largest.
			- O(n log k) time, O(k) space
		- Trace — `nums = [3, 2, 1, 5, 6, 4]`, `k = 2`:
			```text
			push 3 → [3]
			push 2 → [2, 3]
			push 1 → [1, 2, 3] → evict 1 → [2, 3]
			push 5 → [2, 3, 5] → evict 2 → [3, 5]
			push 6 → [3, 5, 6] → evict 3 → [5, 6]
			push 4 → [4, 5, 6] → evict 4 → [5, 6]
			root 5 → 2nd largest ✅
			```
	- K closest points to origin (LC 973):
		- Problem: given points on a plane and an integer `k`, return the k points closest to the origin.
		- Sample: `points = [(1, 3), (-2, 2)]`, `k = 1` → `[(-2, 2)]` ✅.
		- Code:
			```python
			heap = []
			for x, y in points:
			    d = x * x + y * y           # squared — sqrt is wasted work
			    heapq.heappush(heap, (-d, x, y))   # max-heap by distance
			    if len(heap) > k:
			        heapq.heappop(heap)     # evict the farthest kept
			return [(x, y) for d, x, y in heap]
			```
		- Why: only the k nearest matter, so a bounded heap keeps the work O(n log k) instead of sorting every point.
		- How: key = squared distance (sqrt would not change the order); min-heap capped at k; pop the root on overflow.
			- store `-d` so the root is the farthest kept → the pop evicts it
		- Trace — `points = [(1, 3), (-2, 2)]`, `k = 1`:
			```text
			(1, 3)   d 10 → [(-10, 1, 3)]                 len 1 = k → keep
			(-2, 2)  d 8  → [(-10, 1, 3), (-8, -2, 2)]    len 2 > k → pop -10
			              → [(-8, -2, 2)]                 → [(-2, 2)] ✅
			root -8 = (-2, 2) → the heap holds the k closest
			```
	- Merge k sorted lists (LC 23):
		- Problem: given `k` sorted linked lists, merge them into one sorted list.
		- Sample: `[[1,4,5], [1,3,4], [2,6]]` → `1,1,2,3,4,4,5,6` ✅.
		- Code:
			```python
			dummy = tail = ListNode()
			heap = [(h.val, i, h) for i, h in enumerate(lists) if h]
			heapq.heapify(heap)
			while heap:
			    val, i, node = heapq.heappop(heap)   # smallest head wins
			    tail.next = node
			    tail = node
			    if node.next:
			        heapq.heappush(heap, (node.next.val, i, node.next))
			return dummy.next
			```
		- Why: each list is already sorted, so the next global minimum is always one of the current heads.
		- How: heap of the k current heads; pop the smallest, append it, push its successor.
			- the cap here is "one entry per list", not k
			- tie-break with `i` → nodes themselves are never compared
			- O(n log k) for n total nodes
		- Trace — heads `1, 1, 2`:
			```text
			pop 1 (L0) → push 4 → out 1
			pop 1 (L1) → push 3 → out 1, 1
			pop 2 (L2) → push 6 → out 1, 1, 2
			pop 3 (L1) → push 4 → out 1, 1, 2, 3
			pop 4 (L0) → push 5 → out 1, 1, 2, 3, 4
			pop 4 (L1) → no next → out 1, 1, 2, 3, 4, 4
			pop 5 (L0) → no next → out ..., 5
			pop 6 (L2) → no next → out ..., 6 ✅
			```
	- Kth smallest in a sorted matrix (LC 378):
		- Problem: given an `n × n` matrix with rows and columns sorted ascending, return the kth smallest element.
		- Sample: `matrix = [[1,5,9],[10,11,13],[12,13,15]]`, `k = 8` → `13` ✅.
		- Code — the merge template, one head per row:
			```python
			heap = [(row[0], r, 0) for r, row in enumerate(matrix)]
			heapq.heapify(heap)
			for _ in range(k):
			    val, r, c = heapq.heappop(heap)        # smallest head wins
			    if c + 1 < len(matrix[0]):
			        heapq.heappush(heap, (matrix[r][c + 1], r, c + 1))
			return val                                 # the kth pop
			```
		- Why: each row is already sorted, so the matrix is really k sorted lists to merge.
		- How: heap of the n row heads; pop the smallest, push its right neighbor.
			- the cap is "one entry per row" → the heap never exceeds n
			- the kth pop IS the kth smallest
			- or binary search on the VALUE → see [[Binary Search]]
		- Trace — merge of the row heads (key steps):
			```text
			heads 1 (row0), 10 (row1), 12 (row2)
			pop 1  → push 5   → 1st
			pop 5  → push 9   → 2nd
			pop 9  → row0 done → 3rd
			pop 10 → push 11  → 4th
			pop 11 → push 13  → 5th
			pop 12 → push 13  → 6th
			pop 13 (row1)     → 7th
			pop 13 (row2)     → 8th ✅
			```

- ***Moving Best***
	- Solves: build an answer by repeatedly taking the current extreme
	- Greedy with a heap
	- A sort ranks everything once → a heap lets the winner change each turn
	- Reorganize String (LC 767):
		- Problem: given a string, rearrange its letters so no two adjacent ones match, or return `""` if impossible.
		- Sample: `s = "aaab"` → `""` ✅.
		- Code:
			```python
			heap = [(-cnt, ch) for ch, cnt in Counter(s).items()]
			heapq.heapify(heap)              # most frequent at the top
			res = []
			prev = None                       # held back for one turn
			while heap:
			    cnt, ch = heapq.heappop(heap)
			    res.append(ch)
			    if prev:
			        heapq.heappush(heap, prev)    # release last turn's letter
			    cnt += 1                           # negated count: one used up
			    prev = (cnt, ch) if cnt < 0 else None
			return "".join(res) if len(res) == len(s) else ""
			```
		- Why: the tightest constraint is the most frequent letter, so spend it first and never twice in a row.
		- How: max-heap of counts (negated); pop the most frequent, hold it back one turn, re-push it on the next.
			- impossible when the max count exceeds (n + 1) // 2
		- Trace — `s = "aaab"` → counts a:3, b:1:
			```text
			heap [(-3, a), (-1, b)]
			pop a → "a"   hold (-2, a)   heap [(-1, b)]
			pop b → "ab"  release a      heap [(-2, a)]
			pop a → "aba" hold (-1, a)   heap []
			heap empty with 3 of 4 letters placed → return "" ✅
			```
	- Ugly Number II (LC 264):
		- Problem: given `n`, return the nth ugly number — a number whose only prime factors are 2, 3, and 5 — with 1 counted first.
		- Sample: `n = 10` → `12` ✅.
		- Code:
			```python
			heap, seen = [1], {1}
			for _ in range(n):
			    cur = heapq.heappop(heap)     # the next smallest ugly
			    for f in (2, 3, 5):
			        nxt = cur * f
			        if nxt not in seen:
			            seen.add(nxt)
			            heapq.heappush(heap, nxt)
			return cur
			```
		- Why: the sequence is generated in order, so the next ugly is always the smallest unspent candidate.
		- How: min-heap of candidates seeded with 1; pop the smallest, push its ×2, ×3, ×5 children; a `seen` set kills duplicates.
			- dedup matters: 6 = 2×3 and 3×2 → generated twice
			- same idea as reorganize: the next answer is today's min candidate
		- Trace — `n = 10`, each pop pushes its three children:
			```text
			pop #1   1  → push 2, 3, 5
			pop #2   2  → push 4, 6, 10
			pop #3   3  → push 9, 15 (6 already seen)
			pop #4   4  → push 8, 12, 20
			pop #5   5  → push 25 (10, 15 seen)
			pop #6   6  → push 18, 30 (12 seen)
			pop #7   8  → push 16, 24, 40
			pop #8   9  → push 27, 45 (18 seen)
			pop #9   10 → push 50 (20, 30 seen)
			pop #10  12 → return 12 ✅
			```

- ***Multiple Heaps***
	- Solves: a running statistic over a stream (LC 295)
	- One heap per half
	- Median of a data stream (LC 295):
		- Problem: given numbers arriving one at a time, return the median after each add.
		- Sample: stream `1, 2, 3, 4` → medians `1`, `1.5`, `2`, `2.5` ✅.
		- Code:
			- Add a number:
				```python
				def add_number(num):
				    heapq.heappush(lo, -num)               # enters the lower half
				    heapq.heappush(hi, -heapq.heappop(lo))  # move lo's max across
				    if len(hi) > len(lo):                  # rebalance → lo holds the extra
				        heapq.heappush(lo, -heapq.heappop(hi))
				```
			- Get the median:
				```python
				def get_median():
				    if len(lo) > len(hi):                  # odd count → lo's top
				        return float(-lo[0])
				    return (-lo[0] + hi[0]) / 2.0           # even count → avg the tops
				```
		- Why: the median sits between the two halves, so one heap per half keeps both tops one step away.
		- How:
			- lower half → max-heap (negated in Python)
			- upper half → min-heap
			- rebalance so sizes differ by at most 1
			- read the median from the two tops
			- invariant: everything in lo ≤ everything in hi
		- Trace — stream 1, 2, 3, 4:
			```text
			add 1 → lo [1]     hi []      → median 1
			add 2 → lo [1]     hi [2]     → median 1.5
			add 3 → lo [1, 2]  hi [3]     → median 2
			add 4 → lo [1, 2]  hi [3, 4]  → median 2.5 ✅
			(values shown un-negated; lo stores -x, so its top is -lo[0])
			```

- ***Heap vs Sort vs Quickselect***
	- Solves: which order-tool to pick before writing code
	- streaming / running best → heap
	- one-shot full order → sort, O(n log n)
	- one-shot kth element → quickselect, O(n) average
	- heap wins when data arrives over time, or k is tiny

- ***When to reach for a heap***
	- "k largest / smallest / closest" → bounded heap
	- "streaming: keep the running best" → heap, not a sort
	- "repeatedly take the extreme" → greedy + heap
	- "merge k sorted things" → heap of heads

- ***Gotchas***
	- `heapq` is min-only → negate for a max-heap, negate again on pop
	- do not index or slice a heap expecting sorted order
		- the interior is not sorted → pop into a list instead
	- no in-place priority update
		- fix: push a duplicate, lazily skip stale entries on pop
		- or keep an index map of where each entry lives
	- forgetting the size cap
		- the heap grows to n → O(n log n) → you wrote a slow sort
	- tuple ties fall through to the payload
		- a non-comparable payload → crash
		- put the index in between: (val, i, node)

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Skeleton | push → enforce cap → read the root | min-heap; negate for max | every problem |
| Bounded top-k | push each; evict the root past k | k + the sort key | 215, 973 |
| K-way merge | heap of heads; pop min, push its next | one entry per list or row | 23, 378 |
| Moving best | pop the extreme; release it next turn | held-back entry + seen set | 767, 264 |
| Two heaps | one half per heap; rebalance sizes | the size split | 295 |

- Invariants that never change:
	- push, then enforce the cap — every insert, no exceptions
	- the root is always the current extreme
	- the rest of the array is never sorted — pop for order
	- Python max-heap → values go in negated, come out negated
