- Tier: core

- ***The One Template***
	- Solves: many range-sum queries; subarray sums with negatives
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
	- Trace — `[1,2,3]`:
		```text
		pre = [0]
		x 1 → [0,1]
		x 2 → [0,1,3]
		x 3 → [0,1,3,6]
		sum arr[0..1] = pre[2] - pre[0] = 3 - 0 = 3 ✅
		```
	- The knobs:
		- store SUMs → range sum
		- store PRODUCTs → product except self
		- store COUNTS in a hashmap → subarray sum = k
		- 2D → a prefix grid for rectangle sums
	- Cost: O(n) build, O(1) per query, O(n) space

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
		- looks for a PAST prefix that completes the pair.
		- same "pair up values" idea as two sum, but on prefix values.
		- replaces the window when negatives break monotonicity.
	- Trace — `[1,1,1]`, k = 2:
		```text
		x 1: cur 1 → need -1 → res 0; count {0:1, 1:1}
		x 1: cur 2 → need  0 → res 1 ✅; count {0:1, 1:1, 2:1}
		x 1: cur 3 → need  1 → res 2 ✅
		```

- ***Range Sum Query (Immutable)*** (LC 303)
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
		pre = [0, -2, -2, 1, -4, -2, -3]
		sumRange(0,2) = pre[3] - pre[0] = 1 - 0 = 1 ✅
		sumRange(2,5) = pre[6] - pre[2] = -3 + 2 = -1 ✅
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
	- Why: product-except-self = (prefix product) × (suffix product), so two passes replace division.
	- How: left pass fills prefix products; right pass multiplies suffix products in place; O(1) extra besides the output.
	- Trace — `[1,2,3,4]`:
		```text
		after left pass:  [1, 1, 2, 6]
		after right pass: [24, 12, 8, 6] ✅
		```

- ***When to reach for prefix sums***
	- many range-sum queries on a static array
	- "subarray sum equals k" with negatives
	- the condition is a difference of prefixes (sum, count, product)
	- a sliding window fails because negatives break monotonicity
	- rectangle sums on a grid

- ***Gotchas***
	- `pre[0] = 0` and `j + 1` — the off-by-one that ruins every query
	- the subarray hashmap needs `{0: 1}` seeded, or subarrays starting at 0 are missed
	- count vs existence: `res += count.get(cur - k, 0)` counts; a bare `.get()` only tests
	- products: zeros make division useless → two passes
	- prefix sums are for STATIC arrays; point updates → [[Segment Tree]]

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Prefix array | leading 0; range = pre[j + 1] - pre[i] | what you accumulate | LC 303 |
| Prefix + hashmap | running cur; a past prefix cur - k completes it | counts, and a `{0: 1}` seed | LC 560 |
| Prefix + set | same lookup, but stop at the first past prefix | set instead of counters | LC 560 |
| Prefix products | left pass, then right pass; no division | the combine op | LC 238 |
| 2D prefix grid | four corners, inclusion–exclusion | two dimensions to correct | rectangle sums |

- Invariants that never change:
	- `pre[i]` = the sum of everything before index i
	- a range sum is always `pre[j + 1] - pre[i]`
	- the hashmap holds counts of prefixes seen so far
