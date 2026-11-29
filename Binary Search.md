- ***The One Template***
	- Solves: the first (or last) index where a monotone test flips — F F F T T T
	- Every pattern in this note uses the same skeleton
	- Problem: find the first index where a monotone predicate turns TRUE (F F F T T T).
	- Sample: predicate `[F, F, T, T, T]` on indices 0-4 → index 2 ✅.
	- Code:
		```python
		res = -1
		while left <= right:
		    mid = (left + right) // 2
		    if <predicate>:                     # TRUE
		        res = mid                       # save the candidate
		        <move away from the side you want>  # first edge → right = mid - 1
		        # last edge → left = mid + 1
		    else:                               # FALSE
		        <discard mid, ±1>               # mid is not the answer
		return res
		```
	- Why: each probe halves the search range → O(log n).
	- How: save mid on TRUE, then move toward the side that may still hold a better TRUE; discard mid on FALSE.
	- Trace:
		```text
		[0,4] mid 2 → TRUE → res 2, right 1
		[0,1] mid 0 → FALSE → left 1
		[1,1] mid 1 → FALSE → left 2
		left 2 > right 1 → answer 2 ✅
		```
	- The knobs per pattern:
		- vanilla → predicate `arr[mid] == target` → return mid immediately
		- first occurrence → `arr[mid] >= target` → save, move right pointer left
		- last occurrence → `arr[mid] <= target` → save, move left pointer right
		- boundary search → `feasible(mid)` → save, move right pointer left
		- rotated find min → `arr[mid] <= arr[-1]` → save, move right pointer left
		- rotated search → sorted-half test → return mid immediately
	- Why `while left <= right`: `mid` itself may be the answer
	- Why `res = -1`: answers "not found" without extra flags
	- Converge form (`while left < right` + `right = mid`) is the same algorithm
		- fewer iterations, no res variable
		- but needs a guaranteed-feasible hi, and can't express "no answer"
		- if you see it in a solution, it's equivalent — don't mix the two

- ***Vanilla Binary Search***
	- Solves: is X in this sorted array, and at which index?
	- Problem: given a sorted array and a target, return the target's index, or -1 if it is absent.
	- Sample: `arr = [1, 3, 5, 7, 11]`, target `7` → index 3 ✅.
	- Code:
		```java
		res = -1
		while (left <= right)
			mid = left + (right - left)/2
			if (arr[mid] == target)
				return mid
			else if (arr[mid] < target)
				left = mid + 1
			else
				right = mid - 1
		return res
		```
	- Why: sorted order means one comparison discards half the array.
	- How: too small → `left = mid + 1`; too big → `right = mid - 1`; equality returns mid.
	- Trace:
		```text
		[1,3,5,7,11] target 7
		├─ mid 2 (5) → 5 < 7 → go right: [7,11]
		└─ mid 3 (7) → found ✅ index 3
		```
	- `left <= right` → needed so a single-element range isn't skipped
	- O(log n) time, O(1) space (iterative)
	- Overflow safety:
		- Python → safe, ints are arbitrary precision
		- Java/C/C++/Go → must use `left + (right-left)/2`
			- `(left+right)` overflows int once the sum > 2^31-1
			- overflow → negative mid → out of bounds
			- Java alt: `(left+right) >>> 1`
		- JS/TS → practically safe (doubles, up to 2^53)
	- Trivia: Java's own `Arrays.binarySearch` had this bug until 2006

- ***First or Last Occurrences***
	- Solves: where does X start and end in a sorted array with duplicates?
	- Problem: given a sorted array with duplicates and a target, return its first and last index, or -1 if absent.
	- Sample: `arr = [1, 2, 5, 5, 5, 8]`, target `5` → first 2, last 4 ✅.
	- Code — last occurrence:
		```java
		res = -1
		while (left <= right)
			mid = left + (right - left)/2
			if (arr[mid] <= target)
				res = mid
				left = mid + 1      // TRUE → save, move right
			else
				right = mid - 1     // FALSE → discard mid
		if (res == -1 || arr[res] != target) return -1   // miss looks like a hit
		return res
		```
	- Code — first occurrence:
		```java
		res = -1
		while (left <= right)
			mid = left + (right - left)/2
			if (arr[mid] >= target)
				res = mid
				right = mid - 1     // TRUE → save, move left
			else
				left = mid + 1      // FALSE → discard mid
		if (res == -1 || arr[res] != target) return -1   // miss looks like a hit
		return res
		```
	- Why: a match doesn't prove it is the first — duplicates may sit on either side.
	- How:
		- first → `arr[mid] >= target` → save, move right pointer left
		- last → `arr[mid] <= target` → save, move left pointer right
		- absent target → the predicate still stops on a neighbour → the last line turns a miss into -1
	- Trace:
		```text
		first: [0,5] mid 2 (5) → res 2, right 1 → mid 0 (1) → left 1 → mid 1 (2) → left 2 → 2 ✅
		last:  [0,5] mid 2 (5) → res 2, left 3 → mid 4 (5) → res 4, left 5 → mid 5 (8) → right 4 → 4 ✅
		```
	- Direction rule:
		- move left → first TRUE
		- move right → last TRUE
	- Why left for first:
		- an == match doesn't prove it's the first
		- duplicates may sit to the left
		- e.g. [5,5,5,5,5] → moving right on == lands on index 4, not 0
	- Variant: strict `arr[mid] > target` + move left → first element > target
		- first occurrence = that index − 1
		- needs an equality post-check

- ***Boundary Search*** - binary search on the answer, not an array
	- Solves: smallest (or largest) value that passes a yes/no test
	- Problem: given pile sizes and `h` hours, return the smallest eating speed that finishes every pile in time (LC 875).
	- Sample: `piles = [3,6,7,11]`, `h = 8` → speed 4 ✅.
	- Code:
		```python
		def min_eating_speed(piles, h):
		    def hours_needed(k): # <= feasibility check
		        return sum(math.ceil(p / k) for p in piles)

		    left, right = 1, max(piles)   # answer range, NOT array indices
		    res = -1
		    while left <= right:
		        mid = (left + right) // 2
		        if hours_needed(mid) <= h:   # TRUE → mid works
		            res = mid                # save it
		            right = mid - 1          # but maybe a smaller speed works
		        else:                        # FALSE → too slow
		            left = mid + 1           # need bigger speed
		    return res                       # -1 if nothing works
		```
	- Why: the answer is a number, not an array index — small guesses fail, big guesses work, and the flip happens once.
	- How: guess a speed in `[1, max(piles)]`; run the feasibility check; TRUE → save, move left.
	- Trace:
		```text
		[1,11] mid 6 → 6h ✅ → res 6, right 5
		[1,5]  mid 3 → 10h ✗ → left 4
		[4,5]  mid 4 → 8h ✅ → res 4, right 3
		left 4 > right 3 → answer 4 ✅
		```
	- Test must flip only once: F F F T T T → the answer is the FIRST TRUE
	- Flip side: "maximize the min" → TRUE → save, move right
	- Cost: O(n) per guess × log(range) → O(n log V)

- ***Rotated Sorted Array: Find the Min***
	- Solves: where does a rotated sorted array wrap? → its smallest element = the pivot
	- What it is:
		- rotate a sorted array at a pivot
		- `[0,1,2,4,5,6,7]` → `[4,5,6,7,0,1,2]`
		- two sorted runs, exactly ONE drop (`7 → 0`)
		- the min sits right after the drop
	- Problem: given a sorted array rotated at some pivot, return its minimum element (LC 153).
	- Sample: `[4,5,6,7,0,1,2]` → 0 at index 4 ✅.
	- Code:
		```python
		left, right = 0, len(arr) - 1
		last = arr[-1]                    # fixed reference
		res = -1
		while left <= right:
		    mid = (left + right) // 2
		    if arr[mid] <= last:          # TRUE → mid is in the right run
		        res = mid                 # save it
		        right = mid - 1           # min may be further left
		    else:                         # FALSE → mid is in the left run
		        left = mid + 1            # min is strictly right
		return res
		```
	- Why: the minimum is the rotation boundary, so `arr[i] <= arr[-1]` is F F F F T T T.
	- How: compare `arr[mid]` with `arr[-1]`; TRUE → save, move left; duplicates break the fixed reference → shrink.
	- Trace:
		```text
		[4,5,6,7,0,1,2], last 2
		├─ mid 3 (7): 7 ≤ 2? ✗ → left 4
		├─ mid 5 (1): 1 ≤ 2 ✅ → res 5, right 4
		├─ mid 4 (0): 0 ≤ 2 ✅ → res 4, right 3
		└─ left 4 > right 3 → 4 ✅
		```
	- Why the last element as the reference:
		- it's always in the right run
		- so the test is exactly "is mid in the right run?"
		- that's F F F F T T T → one clean boundary
	- Duplicates (LC 154):
		- predicate assumes distinct values
		- e.g. [2,2,2,0,1,2] → every element ≤ last → wrong
		- fix: compare `arr[mid]` with `arr[right]` instead
		- on equality → shrink an end → worst case O(n)
	- Cost: O(log n), O(n) with duplicates, O(1) space

- ***Rotated Sorted Array: Search a Target***
	- Solves: find a target value in a rotated sorted array
	- Problem: given a rotated sorted array and a target, return its index, or -1 if absent (LC 33).
	- Sample: `[4,5,6,7,0,1,2]`, target `1` → index 5 ✅.
	- Code:
		```python
		res = -1
		while left <= right:
		    mid = (left + right) // 2
		    if arr[mid] == target:
		        return mid
		    if arr[left] <= arr[mid]:                 # left half sorted
		        if arr[left] <= target < arr[mid]:
		            right = mid - 1                  # target is in there
		        else:
		            left = mid + 1                   # it must be right
		    else:                                     # right half sorted
		        if arr[mid] < target <= arr[right]:
		            left = mid + 1                   # target is in there
		        else:
		            right = mid - 1                  # it must be left
		return res
		```
	- Why: there is only one drop, so at any mid ONE half is fully sorted.
	- How:
		- find which half is sorted
		- is the target inside that half's range? go there
		- otherwise go to the other half
	- Trace:
		```text
		[4,5,6,7,0,1,2] target 1
		├─ mid 3 (7): left half [4,5,6] sorted; 1 not in [4,7) → left 4
		└─ mid 5 (1) → found ✅ index 5
		```
	- Careful: `arr[left] <= target < arr[mid]`
		- strict `<` on the upper side
		- mid was already checked for equality
	- Duplicates (LC 81):
		- `[1,0,1,1,1]` → left == mid == right
		- "which half is sorted" becomes ambiguous
		- shrink an end → worst case O(n)
	- Cost: O(log n), O(n) with duplicates, O(1) space

- ***Real-valued search***
	- Solves: find a continuous value to a precision — sqrt, max-min distance, a rate
	- Problem: given a non-negative number `x`, return its square root to a small precision (LC 69 is the integer version).
	- Sample: `x = 8` → `2.82842…` ✅.
	- Code:
		```python
		left, right = 0, x
		while right - left > 1e-7:
		    mid = (left + right) / 2
		    if mid * mid <= x:
		        left = mid
		    else:
		        right = mid
		return left
		```
	- Why: exact equality on floats is unreliable — stop on a small WINDOW, not a match.
	- How: halve `[left, right]` until the window is below `1e-7`; ~40-50 fixed iterations is also fine.
	- Trace:
		```text
		x = 8, window [0, 8]
		├─ mid 4 → 16 > 8 → right 4
		├─ mid 2 → 4 < 8 → left 2
		├─ mid 3 → 9 > 8 → right 3
		└─ window < 1e-7 → 2.82843 ✅
		```

- ***Exponential (unbounded) search***
	- Solves: search a range whose size you don't know up front
	- Problem: given an infinite or streamed sorted array, find a target when the length is unknown.
	- Sample: target at index 7 → check 1, 2, 4, 8 → search [4, 8] ✅.
	- Code:
		```python
		bound = 1
		while arr[bound] < target:    # double until we overshoot
		    bound *= 2
		# then binary search the window [bound // 2, bound]
		```
	- Why: binary search needs a right edge — find one first, in O(log n).
	- How: double `1, 2, 4, 8, …` until `arr[bound] >= target`, then binary search the last window.
	- Trace:
		```text
		target at index 7
		├─ bound 1 → too small
		├─ bound 2 → too small
		├─ bound 4 → too small
		├─ bound 8 → overshoots → search [4, 8]
		└─ binary search [4, 8] → index 7 ✅
		```
	- Still O(log n)

- ***When to reach for binary search***
	- "Sorted" + O(log n) → boundary search on the array
	- "Minimum speed / capacity / time to satisfy X" → answer space
	- "Max the min / min the max" → answer space
	- "Split array to minimize largest sum" → answer space
	- "K-th smallest in matrix / multiplication table" → answer space
	- Answer is a number in `[lo, hi]` + a yes/no check → answer space
	- Checklist:
		- define lo / hi
		- write `feasible(x)`
		- verify monotonic (x works → x±1 works?)
		- not monotonic → binary search invalid, use DP/greedy
		- use the template: `<=` + res
		- return res

- ***Off-by-one gotchas***
	- Pick one convention for the whole codebase → this note uses `<=` + res
	- On TRUE: save mid before moving
	- On FALSE: discard mid with `±1`
	- Forgetting `±1` on one side → infinite loop when `left == mid`
	- Using `right = mid` with `<=` → infinite loop
	- Duplicates: vanilla search returns *a* match, not the first
	- Empty array: `right = -1`, loop never runs → handle the return

- ***Quick Reference Table***

| Pattern | Predicate | On TRUE | Returns |
| --- | --- | --- | --- |
| Vanilla | `arr[mid] == target` | return mid | mid |
| First occurrence | `arr[mid] >= target` | save mid, right = mid - 1 | res |
| Last occurrence | `arr[mid] <= target` | save mid, left = mid + 1 | res |
| Boundary search | `feasible(mid)` | save mid, right = mid - 1 | res |
| Rotated find min | `arr[mid] <= arr[-1]` | save mid, right = mid - 1 | res |
| Rotated search | sorted-half test | return mid | mid |

- Invariants that never change:
	- loop is always `while left <= right`
	- start with `res = -1`
	- on FALSE, discard mid with `±1`
	- on TRUE, save mid first, then move toward the other edge
