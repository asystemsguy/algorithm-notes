- Tier: advanced

- ***What changed from Binary Search***
	- The problem changed:
		- binary search keeps one half and discards the other, because only one half holds the answer
		- now both halves hold part of the answer, so nothing is disposable
		- brute force is O(n²) because every cross-half pair has to be examined
		- the work must be charged once per element per level instead
	- The solution changed:
		- the `while left <= right` loop becomes two calls on `[lo, mid)` and `[mid, hi)`
		- the `res` update becomes a `combine` that merges two solved halves in O(n)
		- the log n comes from the recursion depth, not from halving the search space
		- a base case answers one element directly instead of the loop exiting empty
	- One-line delta: **binary search drops one half to answer one question; divide and conquer solves both halves.**

- ***The Idea***
	- Solves: problems whose whole answer is built from two correct answers on half the input
	- Split the input in half → solve each half the same way → combine the two answers
		- the recursion stops when a piece is trivial enough to answer directly
		- the two halves never overlap and together cover the input → nothing is solved twice
	- Cost follows the recurrence `T(n) = 2T(n/2) + O(n)`
		- 2 subproblems of half the size + O(n) work to split and combine
		- log n levels × O(n) work per level → O(n log n)
		- a quadratic combine (O(n²)) throws the log away → O(n²)
	- The combine step is where the problem actually lives
		- merge sort → merge two sorted halves
		- skyline → merge two skylines into one
		- count smaller → count cross-half pairs while merging
	- AlgoMonster framing: split, solve recursively, then merge
		- merge sort on `[7,2,5,1]` is the canonical example: split to single elements, merge back up
	- The split is almost always `mid = (lo + hi) // 2` — that is the whole trick
	- Name two things before writing anything:
		- what does one trivial piece return → the base case
		- how do two solved halves become the answer → the combine

- ***The One Template***
	- Solves: any problem with a correct base case and an O(n) combine
	- Code:
		```python
		def go(lo, hi):
		    if hi - lo <= 1:                  # base case: 0 or 1 element
		        return base_value(lo)
		    mid = (lo + hi) // 2
		    left = go(lo, mid)                # solve the left half
		    right = go(mid, hi)               # solve the right half
		    return combine(left, right)       # merge the two answers
		```
	- Why: both calls are the same function on a strictly smaller input, so the recursion is the pattern.
	- How:
		- use half-open `[lo, hi)` so `mid` is never double-counted
		- the base case must already be correct on its own — one element is sorted, one building is a skyline
		- `combine` runs once per element per level → keep it O(n)
		- everything problem-specific lives in `base_value` and `combine`
	- Trace — `go(0, 4)`:
		```text
		go(0,4)
		├─ go(0,2) → go(0,1) + go(1,2) → combine
		└─ go(2,4) → go(2,3) + go(3,4) → combine

		4 leaves + 3 combines = 7 calls, depth 2 = log 4 ✅
		```

- ***Skyline Problem***
	- Solves: the outline of a row of rectangles (LC 218)
	- Problem: given buildings as `[left, right, height]`, return the points where the combined skyline changes height, ending at 0.
	- Sample: `[[2,9,10],[3,7,15],[5,12,12],[15,20,10],[19,24,8]]`
		- → `[[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]` ✅
	- Code — the split:
		```python
		def get_skyline(buildings):
		    if not buildings:
		        return []
		    if len(buildings) == 1:
		        l, r, h = buildings[0]
		        return [[l, h], [r, 0]]          # one building is its own skyline

		    mid = len(buildings) // 2
		    left = get_skyline(buildings[:mid])
		    right = get_skyline(buildings[mid:])
		    return merge_skyline(left, right)
		```
	- Code — the combine:
		```python
		def merge_skyline(A, B):
		    res = []
		    i = j = 0
		    h1 = h2 = 0                          # each half's current height
		    while i < len(A) or j < len(B):
		        if j == len(B) or (i < len(A) and A[i][0] < B[j][0]):
		            x, h1 = A[i]                 # left half changes height
		            i += 1
		        elif i == len(A) or B[j][0] < A[i][0]:
		            x, h2 = B[j]                 # right half changes height
		            j += 1
		        else:                            # both change at the same x
		            x = A[i][0]
		            h1, h2 = A[i][1], B[j][1]
		            i += 1
		            j += 1
		        h = max(h1, h2)                  # the taller half hides the shorter
		        if not res or res[-1][1] != h:
		            res.append([x, h])           # record only real changes
		    return res
		```
	- Why: two skylines merge like two sorted lists — walk the change points in x order and keep the max height.
	- How:
		- base case: one building → `[l, h]` on, `[r, 0]` off
		- each merged list starts at height 0; `h1` / `h2` are the heights the two halves currently hold
		- at every change point take `max(h1, h2)` — the taller half wins
		- emit a point only when the height differs from the last emitted one
		- same x on both sides → consume both, then max the two new heights
	- Trace — the split tree, each leaf already a skyline:
		```text
		[2,9,10] [3,7,15] [5,12,12] [15,20,10] [19,24,8]
		├─ [2,9,10] [3,7,15]              → [2,10] [3,15] [7,10] [9,0]
		│  ├─ [2,9,10]                   → [2,10] [9,0]
		│  └─ [3,7,15]                   → [3,15] [7,0]
		└─ [5,12,12] [15,20,10] [19,24,8] → [5,12] [12,0] [15,10] [20,8] [24,0]
		   ├─ [5,12,12]                 → [5,12] [12,0]
		   └─ [15,20,10] [19,24,8]      → [15,10] [20,8] [24,0]
		```
	- Trace — the final merge of the two halves:
		```text
		A = [2,10] [3,15] [7,10] [9,0]
		B = [5,12] [12,0] [15,10] [20,8] [24,0]

		x=2   A → h1 10  h2 0   max 10 → [2,10]
		x=3   A → h1 15  h2 0   max 15 → [3,15]
		x=5   B → h1 15  h2 12  max 15 → same, skip
		x=7   A → h1 10  h2 12  max 12 → [7,12]     ← B lifts it
		x=9   A → h1 0   h2 12  max 12 → same, skip
		x=12  B → h1 0   h2 0   max 0  → [12,0]
		x=15  B → h2 10  max 10 → [15,10]
		x=20  B → h2 8   max 8  → [20,8]
		x=24  B → h2 0   max 0  → [24,0]
		```
	- The left half alone says 10 at x=7; the final merge says 12 — that is a combine doing real work.
	- Cost: O(n log n); sort the buildings by left edge first.

- ***Count of Smaller Numbers After Self***
	- Solves: for each element, how many smaller values sit to its right (LC 315)
	- Problem: given an integer array, return `counts[i]` = the number of later elements smaller than `nums[i]`.
	- Sample: `[5,2,6,1]` → `[2,1,1,0]` ✅
	- Code:
		```python
		def count_smaller(nums):
		    n = len(nums)
		    res = [0] * n
		    order = list(range(n))               # indices, kept sorted by value

		    def merge_sort(lo, hi):
		        if hi - lo <= 1:
		            return
		        mid = (lo + hi) // 2
		        merge_sort(lo, mid)
		        merge_sort(mid, hi)
		        merged = []
		        i, j = lo, mid
		        while i < mid and j < hi:
		            if nums[order[i]] <= nums[order[j]]:
		                res[order[i]] += j - mid        # rights already placed are smaller
		                merged.append(order[i])
		                i += 1
		            else:
		                merged.append(order[j])
		                j += 1
		        while i < mid:
		            res[order[i]] += j - mid            # right side exhausted → all smaller
		            merged.append(order[i])
		            i += 1
		        merged.extend(order[j:hi])
		        order[lo:hi] = merged

		    merge_sort(0, n)
		    return res
		```
	- Why: every pair (i, k) with i < k is charged exactly once — at the merge where their halves first meet.
	- How:
		- sort indices by value, not the values → each count still lands in the original slot
		- split by index range: left = `[lo, mid)`, right = `[mid, hi)` → every left index < every right index
		- left element emitted → `j - mid` right elements were already emitted → all smaller → add them
		- equal values take the left first (`<=`) so equal is never counted as smaller
		- the second `while` is the case where the right half runs out first
	- Trace — `[5,2,6,1]`, entries shown as `idx(value)`:
		```text
		merge(0,1,2): 0(5) vs 1(2) → take 1 → right done
		              res[0] += 1 → [1,0,0,0]
		merge(2,3,4): 2(6) vs 3(1) → take 3 → right done
		              res[2] += 1 → [1,0,1,0]
		merge(0,2,4): left [1,0] | right [3,2]
		              i=0 → idx 1 (2)  j=2 → idx 3 (1)  → take 3
		              i=0 → idx 1 (2)  j=3 → idx 2 (6)  → res[1] += 1, take 1
		              i=1 → idx 0 (5)  j=3 → idx 2 (6)  → res[0] += 1, take 0
		              i=2 = mid → append the rest [2]
		              res = [2,1,1,0] ✅
		```
	- Cost: O(n log n) time, O(n) space for `order` + `merged`.

- ***When to reach for divide and conquer***
	- "Split the array in half and …" appears in the statement
	- The answer for `[lo, hi]` is built from the answers for `[lo, mid]` and `[mid, hi]`
	- A merge step exists that is O(n): two sorted lists, two skylines, two counters
	- Brute force is O(n²) but only cross-half pairs matter
	- Signals: "count pairs where …", "merge k sorted …", "the outline of …"
	- Not it when the halves must share evolving state → that is [[Dynamic Programming Patterns]]
	- Checklist:
		- name the base case first
		- show the halves are disjoint and cover the input
		- keep the combine linear
		- charge each element once per level, never twice

- ***Gotchas***
	- Mixing split and base-case conventions
		- half-open: `mid = (lo+hi)//2`, calls `go(lo, mid)` + `go(mid, hi)`, base `hi - lo <= 1`
		- closed: calls `go(lo, mid)` + `go(mid+1, hi)`, base `lo >= hi`
		- mixing the two either drops an element or recurses forever
	- Quadratic combine
		- a nested loop inside `combine` makes the whole thing O(n²)
	- Re-sorting at every level
		- merge two sorted halves in O(n); never call `sort()` inside the recursion
	- Skyline: emitting a point when the height did not change
		- compare with `res[-1][1]`, not with the previous event's height
	- Skyline: forgetting the closing `[r, 0]`
		- the skyline must come back to 0 at the end
	- Count smaller: counting when the RIGHT element is taken
		- the count is added when a left element is placed
	- Count smaller: using `<` instead of `<=` on equal values
		- equal values then count as smaller → overcounts

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Split-and-combine template | half it, solve both halves, combine in O(n) | the base case and the combine | every problem |
| Merge sort | two sorted runs? → merge with two pointers | the merge comparison | merge sort |
| Skyline merge | two skylines? → max the heights at each change point | emit only when the height changes | LC 218 |
| Count across halves | count pairs? → charge `j - mid` when a left index lands | `<=` so equal values never count | LC 315 |
| Pairwise k-way merge | k sorted lists? → merge in pairs, log k rounds | how many inputs one merge takes | LC 23 |

- Invariants that never change:
	- `[lo, hi)` with `hi - lo <= 1` as the base case
	- the two halves are disjoint and cover `[lo, hi)` exactly
	- `combine` is O(n) — otherwise the log n levels are wasted
	- every call returns a fully solved piece, never a partial one
	- each pair is charged to the merge where the halves first meet, so nothing counts twice
