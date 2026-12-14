- Tier: core

- ***What changed from Sliding Window***
	- The problem changed:
		- still a contiguous range, but now values may be negative
		- a window is only safe when extending helps and shrinking hurts
		- one negative breaks that: adding can lower the sum, removing can raise it
		- so "shrink while too big" is no longer a valid move
	- The solution changed:
		- no window and no left/right pointers — one pass writes cumulative totals
		- a range stops being a moving state and becomes `pre[j + 1] - pre[i]`
		- counting instead of summing → the prefix VALUES go into a hashmap
		- cost moves from O(1) per step to O(n) build, O(1) per query
	- One-line delta: **a window needs monotonicity; a prefix needs only an inverse.**

- ***The One Template***
	- Solves: many range-sum queries on a static array; subarray sums with negatives
	- Mental model: `pre[i]` = the total of everything BEFORE index `i`
	- Build once, then every range sum is one subtraction
	- Code:
		```python
		pre = [0]
		for x in arr:
		    pre.append(pre[-1] + x)
		# sum of arr[i..j]  ==  pre[j+1] - pre[i]
		```
	- Why: each range sum becomes O(1) after O(n) preprocessing.
	- How: `pre[0] = 0`; append `pre[-1] + x`; `sum(arr[i..j]) = pre[j + 1] - pre[i]`.
	- Why the leading 0:
		- a range starting at 0 is `pre[j + 1] - pre[0]` = `pre[j + 1]` — no special case
		- without it, every query with `i = 0` needs its own branch
		- `pre[j + 1]` = `arr[0..j]`, j INCLUDED; `pre[j]` stops one short — that is the `j + 1`
	- Trace — `[1,2,3]`:
		```text
		arr = [1, 2, 3]

		  x   pre after        why
		  1   [0, 1]           0 + 1
		  2   [0, 1, 3]        1 + 2
		  3   [0, 1, 3, 6]     3 + 3

		sum arr[0..1] = pre[2] - pre[0] = 3 - 0 = 3 ✅
		```
	- The knobs — what you store decides what a prefix can answer:
		- store SUMs → problem: many `sum(arr[i..j])` queries on one static array
			- answer: `pre[j + 1] - pre[i]` — no sign assumption, so negatives are fine
			- that is why this beats a sliding window when values can be negative
			- e.g. `[1,2,3,4]`: `pre[4] - pre[1]` = 10 − 1 = 9 = `2 + 3 + 4`
		- store PRODUCTs → problem: for every index, the product of all OTHER elements (LC 238)
			- **UNLIKE SUMS: two directions, not one** — sums need only the left prefix, products need left AND right
			- why not divide: the easy answer is total ÷ nums[i], but one zero breaks it
			- sums undo with subtraction; products would need ÷ — no inverse, so rebuild the suffix instead
			- answer: sweep left → right keeping the product of `nums[0..i-1]`, then sweep back multiplying `nums[i+1..]`
			- `left` is the prefix product — same "before i" window as `pre[i]`, just `×` instead of `+`
			- `right` is the suffix product; read it before `right *= nums[i]`, so `nums[i]` stays out
			- both halves skip `nums[i]` — their product is "everything except me"
			- only the operator changes (`+` → `×`); the left/right skeleton is identical
			- e.g. `[1,2,3,4]`, i = 2: before = `nums[0..1]` = 2, after = `nums[3..]` = 4 → `2 × 4` = 8
		- store COUNTS keyed by prefix VALUE → problem: how many subarrays sum to exactly k (LC 560)
			- answer: at each index, `cur - k` is the earlier prefix you need; the map counts how often it occurred
			- no prefix array is stored — only `cur` plus a map from prefix value → times seen; `{0: 1}` is the empty prefix
			- what you store per prefix decides the question:
				- a count → how many subarrays (LC 560)
				- the earliest index → how long the best subarray is (LC 325)
				- presence only → whether any such subarray exists (a set)
			- e.g. `[1,2,3]`, k = 3: `cur` = 3 needs 0 → the seed counts `[1,2]`; `cur` = 6 needs 3 → `[3]`
		- 2D → problem: sum of any axis-aligned rectangle in a static matrix (LC 304)
			- answer: whole block − strip above − strip left + corner counted twice
			- one extra row and column of zeros = the 2D version of `pre[0] = 0`
			- e.g. the 3×3 grid below, rows 1..2 × cols 1..2 = `45 − 6 − 12 + 1` = 28
		- common across all four: build the running state once, then answer from it instead of re-adding
	- Two carriers of the running total — problem: earlier prefixes must survive; where do they live?
		- keep the whole array → any `[i, j]` is answerable later, in any order
			- costs O(n) space; wins when one static array is queried many times (LC 303)
			- built once and never touched again — which is exactly the "immutable" precondition
		- keep a hashmap of prefixes seen so far → answers arrive during the single scan
			- memory = number of DISTINCT prefixes, not the input length
			- looks back at earlier prefix VALUES, never at indices, so no array is required (LC 560)
		- same build, different question: "will I query this again?" → array · "do I only tally?" → map
	- Cost: O(n) build, O(1) per query, O(n) space

- ***Range Sum Query (Immutable)*** (LC 303) - the direct application
	- Solves: answer many static range-sum queries in O(1) each
	- Problem: given an integer array, answer repeated `sumRange(i, j)` queries in O(1) each.
	- Sample: `nums = [-2,0,3,-5,2,-1]`, `sumRange(0,2)` → `1`, `sumRange(2,5)` → `-1` ✅.
	- Code:
		```python
		class NumArray:
		    def __init__(self, nums):
		        self.pre = [0]
		        for x in nums:
		            self.pre.append(self.pre[-1] + x)
		    def sum_range(self, i, j):
		        return self.pre[j + 1] - self.pre[i]
		```
	- Why: the array never changes, so one build answers every query forever.
	- How: store `pre` with the leading 0; a query is `pre[j + 1] - pre[i]`.
	- Trace — `nums = [-2,0,3,-5,2,-1]`:
		```text
		nums  = [-2,  0,  3, -5,  2, -1]
		pre   = [ 0, -2, -2,  1, -4, -2, -3]
		index     0   1   2   3   4   5   6

		sumRange(0, 2) = pre[3] - pre[0] =  1 -   0    =  1 ✅
		sumRange(2, 5) = pre[6] - pre[2] = -3 - (-2)   = -1 ✅
		```

- ***Subarray Sum Equals K*** (LC 560) - negatives allowed
	- Solves: count the subarrays whose sum is exactly k
	- Problem: given an array that may contain negatives, count the subarrays whose sum equals k.
	- Sample: `[1,1,1]`, k = 2 → `2` ✅.
	- Code:
		```python
		count = {0: 1}
		cur = res = 0
		for x in arr:
		    cur += x
		    res += count.get(cur - k, 0)   # an earlier prefix completes the pair
		    count[cur] = count.get(cur, 0) + 1
		```
	- Why: each subarray is a pair of prefixes, and a hashmap finds the earlier one in O(1).
	- How:
		- `cur` = the prefix ending at the current index
		- the answer needs an EARLIER prefix worth `cur - k` → `count` holds every value seen so far
		- seed `{0: 1}` so a subarray starting at index 0 is counted
		- insert `cur` AFTER the lookup — otherwise an index could pair with itself
		- replaces the window when negatives break monotonicity
		- same "pair up values" idea as two sum, but on prefix values.
	- Trace — `[1,1,1]`, k = 2:
		```text
		step   x   cur   need = cur-k   seen[need]   res   map after step
		 1     1    1        -1              0        0    {0:1, 1:1}
		 2     1    2         0              1        1    {0:1, 1:1, 2:1}
		 3     1    3         1              1        2    {0:1, 1:1, 2:1, 3:1}
		```

- ***Product of Array Except Self*** (LC 238) - no division
	- Solves: the product of everything except the current index, without division
	- Problem: given an integer array, return an array where each index holds the product of every other element, without division.
	- Sample: `[1,2,3,4]` → `[24,12,8,6]` ✅.
	- Code:
		```python
		def product_except_self(nums):
		    n = len(nums)
		    res = [1] * n
		    left = 1
		    for i in range(n):              # product of everything LEFT of i
		        res[i] = left
		        left *= nums[i]
		    right = 1
		    for i in range(n - 1, -1, -1):  # multiply by everything RIGHT of i
		        res[i] *= right
		        right *= nums[i]
		    return res
		```
	- Why: product-except-self = (prefix product) × (suffix product) — **two directions, not one array** like sums.
	- How: left pass writes prefix products INTO `res`; right pass walks back with a suffix scalar; O(1) extra.
	- Trace — `[1,2,3,4]`:
		```text
		left pass   res[i] = product of nums[0..i-1]
		  i=0   res[0] = 1    then left = 1
		  i=1   res[1] = 1    then left = 2
		  i=2   res[2] = 2    then left = 6
		  i=3   res[3] = 6    then left = 24
		  res = [1, 1, 2, 6]

		right pass  res[i] *= product of nums[i+1..]
		  i=3   res[3] = 6    × 1  = 6
		  i=2   res[2] = 2    × 4  = 8
		  i=1   res[1] = 1    × 12 = 12
		  i=0   res[0] = 1    × 24 = 24
		  res = [24, 12, 8, 6] ✅
		```

- ***2D Prefix Grid*** (LC 304) - rectangle sums
	- Solves: many rectangle-sum queries on a static matrix
	- Problem: given a matrix, answer repeated sum queries over an axis-aligned rectangle in O(1).
	- Sample: `[[1,2,3],[4,5,6],[7,8,9]]`, rectangle rows 1..2 × cols 1..2 → `5+6+8+9` = `28` ✅.
	- Code:
		```python
		def build(grid):
		    rows, cols = len(grid), len(grid[0])
		    pre = [[0] * (cols + 1) for _ in range(rows + 1)]
		    for r in range(rows):
		        for c in range(cols):
		            pre[r + 1][c + 1] = (grid[r][c] + pre[r][c + 1]
		                                 + pre[r + 1][c] - pre[r][c])
		    return pre

		def rect_sum(pre, r1, c1, r2, c2):
		    return (pre[r2 + 1][c2 + 1] - pre[r1][c2 + 1]
		            - pre[r2 + 1][c1] + pre[r1][c1])
		```
	- Why: a rectangle is the whole prefix minus the strip above and the strip left, plus the corner counted twice.
	- How:
		- one extra row and column of zeros = the 2D version of `pre[0] = 0`
		- build: `cell + top + left - top-left` (the top-left is added twice)
		- query: `bottom-right - top-strip - left-strip + top-left`
	- Trace — the 3×3 grid above:
		```text
		pre  (row 0 and col 0 are the zero border)
		      c0   c1   c2   c3
		r0     0    0    0    0
		r1     0    1    3    6
		r2     0    5   12   21
		r3     0   12   27   45

		rect(1,1,2,2) = pre[3][3] - pre[1][3] - pre[3][1] + pre[1][1]
		              =    45     -     6      -    12     +    1     = 28 ✅
		```

- ***When to reach for prefix sums***
	- many range-sum queries on a static array
	- "subarray sum equals k" with negatives
	- the condition is a difference of prefixes (sum, count, product)
	- a sliding window fails because negatives break monotonicity
	- rectangle sums on a grid

- ***Gotchas***
	- `pre[0] = 0` and `j + 1` — the off-by-one that ruins every query
	- the range is `pre[j + 1] - pre[i]`, never `pre[j] - pre[i]`
	- the subarray hashmap needs `{0: 1}` seeded, or subarrays starting at 0 are missed
	- insert the current prefix after the lookup, or an index pairs with itself
	- count vs existence: `res += count.get(cur - k, 0)` counts; a bare `.get()` only tests
	- products: zeros make division useless → two passes
	- 2D: forgetting the double-counted corner makes every query drift
	- prefix sums are for STATIC arrays; point updates → [[Segment Tree]]

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Prefix array | leading 0; range = pre[j + 1] - pre[i] | what you accumulate | LC 303 |
| Prefix + hashmap | running cur; a past prefix cur - k completes it | counts, and a `{0: 1}` seed | LC 560 |
| Prefix + set | same running cur, but only presence is tracked | set vs counts | LC 560 |
| Prefix products | left pass, then right pass; no division | the combine op | LC 238 |
| 2D prefix grid | four corners, inclusion–exclusion | two dimensions to correct | LC 304 |

- Invariants that never change:
	- `pre[i]` = the sum of everything before index i
	- a range sum is always `pre[j + 1] - pre[i]`
	- the hashmap holds counts of prefixes seen so far
