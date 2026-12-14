- Tier: core

- ***What changed from Stack***
	- The problem changed:
		- a stack asks "what is still open?" — it stores state and hands it back later
		- this asks "which earlier element does the new one beat?" — a relation, not a state
		- every index wants exactly one answer, and a LATER element is what supplies it
		- so answers are written out of order: index 4 may resolve index 1 first
	- The solution changed:
		- keep the LIFO, add one invariant: values stay sorted, bottom to top
		- push stops meaning "open" → push means "still waiting for a bigger or smaller value"
		- pop stops restoring → a pop IS the answer for the popped index
		- Stack's saved frames (outer result, running min) are dropped → indices only
		- no checkpoint and no undo → one pass, each index pushed once and popped at most once
	- One-line delta: **you drop the save-and-restore frames for a sorted stack; a later element writes an earlier answer.**

- ***The One Template***
	- Every pattern in this note uses the same skeleton
	- Only 3 things change:
		- the direction → increasing or decreasing
		- the pop condition → strict or non-strict
		- what a pop means → which answer just got resolved
	- The stack stores INDICES, not values
		- value → read it back with `arr[stack[-1]]`
		- the index gives distance → "how many days until warmer"
	- Decreasing is the default → most problems ask for the next greater thing
		```python
		def next_greater(arr):
		    res = [-1] * len(arr)                        # default: no greater exists
		    stack = []                                  # indices; values decrease bottom → top
		    for i in range(len(arr)):
		        while stack and arr[stack[-1]] < arr[i]:  # new value breaks the direction
		            j = stack.pop()                      # arr[i] resolves j
		            res[j] = i                           # the popped's answer is the new element
		        stack.append(i)
		    return res
		```
	- The knobs per pattern:
		- next greater → decreasing stack → pop while top < new → answer is the new index
		- next smaller → increasing stack → pop while top > new
		- daily temperatures → decreasing stack → answer = new index - popped index
		- circular → same loop, i runs to 2n → index with `i % n`
		- window max → decreasing deque → the front also expires when it slides out
		- histogram → increasing stack → pop computes height × width → sentinel flush
	- A pop is never wasted work
		- it means the new element just resolved the popped one
	- Why O(n): every element is pushed once and popped once
		- 2n total stack ops → linear, despite the nested while

- ***Next Greater Element***
	- Solves: for each element, the first bigger value to its right (LC 496)
	- Problem: given `nums1`, a subset of `nums2`, return each element's next greater value in `nums2`, or -1.
	- Sample: `nums1 = [3, 1, 6]`, `nums2 = [3, 1, 6, 2]` → `[6, 6, -1]` ✅.
	- Code:
		```python
		def next_greater_element(nums1, nums2):
		    nge = {}                             # value → its next greater value
		    stack = []                           # values, decreasing
		    for x in nums2:
		        while stack and stack[-1] < x:  # x answers everything smaller
		            nge[stack.pop()] = x
		        stack.append(x)
		    return [nge.get(v, -1) for v in nums1]
		```
	- Why: a decreasing stack works because each new bigger value answers every smaller value still waiting on it.
	- How: scan `nums2` once with a decreasing stack of values; pop while `stack[-1] < x`; each pop writes `nge[popped] = x`.
	- Trace — `nums2 = [3, 1, 6, 2]`, a hashmap of value → next greater:
		```text
		i=0  3  → push                 stack [3]
		i=1  1  → smaller → push       stack [3, 1]
		i=2  6  → pop 1 → nge[1] = 6   stack [3]
		          pop 3 → nge[3] = 6   stack []
		          push 6               stack [6]
		i=3  2  → smaller → push       stack [6, 2] ✅
		```
	- LC 496 framing: `nums1` is a subset, `nums2` is the array to scan
		- scan `nums2` once → hashmap of value → its next greater
	- Circular variant (LC 503):
		- Problem: given a circular integer array, return the next greater value for each element, wrapping past the end to the start.
		- Sample: `[3, 1, 6, 2]` → `[6, 6, -1, 3]` ✅.
		- Code:
			```python
			def next_greater_circular(nums):
			    n = len(nums)
			    res = [-1] * n                        # reset answers
			    stack = []                            # indices, values decreasing
			    for i in range(2 * n):
			        while stack and nums[stack[-1]] < nums[i % n]:
			            res[stack.pop()] = nums[i % n]
			        if i < n:                         # push real indices only on pass 1
			            stack.append(i)
			    return res
			```
		- Why: the array wraps, so a second pass lets later elements resolve the ones still waiting from the first pass.
		- How:
			- keep a decreasing stack of indices
			- loop `2 * n` and read `nums[i % n]`
			- answers start at -1; only a pop overwrites them
			- push only on pass 1, so pass 2 never adds a ghost index
		- Trace — `nums = [3, 1, 6, 2]`, `n = 4`:
			```text
			i=0  v=3  push 0                  stack [0]
			i=1  v=1  push 1                  stack [0, 1]
			i=2  v=6  pop 1 → res[1] = 6      stack [2]
			          pop 0 → res[0] = 6
			i=3  v=2  push 3                  stack [2, 3]
			i=4  v=3  pop 3 → res[3] = 3      stack [2]      pass 2, no push
			i=5  v=1  no pop                  stack [2]
			i=6  v=6  no pop (6 < 6 false)    stack [2]
			i=7  v=2  no pop                  stack [2]
			res = [6, 6, -1, 3] ✅
			```

- ***Daily Temperatures***
	- Solves: for each day, how many days until a warmer one (LC 739)
	- Problem: given daily temperatures, return how many days until a warmer day for each day, or 0 if none comes.
	- Sample: `[73, 74, 75, 71, 76]` → `[1, 1, 2, 1, 0]` ✅.
	- Code:
		```python
		def daily_temperatures(temps):
		    res = [0] * len(temps)               # 0 = never gets warmer
		    stack = []                           # indices, values decreasing
		    for i, t in enumerate(temps):
		        while stack and temps[stack[-1]] < t:
		            j = stack.pop()               # today finally beats day j
		            res[j] = i - j                # the index gap IS the answer
		        stack.append(i)
		    return res
		```
	- Why: it is the same decreasing stack as next greater, but the answer is a distance rather than a value.
	- How: pop while `temps[stack[-1]] < t`; the popped day `j` is resolved by today `i`.
		- `res[j] = i - j` is the gap between the indices
	- Trace — `temps = [73, 74, 75, 71, 76]`:
		```text
		i=0  73  push                 stack [0]
		i=1  74  pop 0 → res[0] = 1   stack [1]
		i=2  75  pop 1 → res[1] = 1   stack [2]
		i=3  71  cooler → push        stack [2, 3]
		i=4  76  pop 3 → res[3] = 1   stack [2]
		          pop 2 → res[2] = 2   stack []
		          push 4               stack [4]
		res = [1, 1, 2, 1, 0] ✅
		```

- ***Sliding Window Maximum***
	- Solves: the max of every fixed-size window (LC 239)
	- Problem: given an array and a window size `k`, return the maximum of every contiguous window of length `k`.
	- Sample: `nums = [1, 3, -1]`, `k = 2` → `[3, 3]` ✅.
	- Code:
		```python
		from collections import deque
		def max_sliding_window(nums, k):
		    dq = deque()                         # indices; values decrease front → back
		    res = []
		    for i, x in enumerate(nums):
		        if dq and dq[0] <= i - k:        # front expired
		            dq.popleft()
		        while dq and nums[dq[-1]] < x:    # dominated on value AND lifetime
		            dq.pop()
		        dq.append(i)
		        if i >= k - 1:                   # window full → front is the max
		            res.append(nums[dq[0]])
		    return res
		```
	- Why: it is the monotonic stack that also expires — the decreasing rule holds at the back.
		- old entries must leave from the front
	- How: use a decreasing deque of indices; the front is always the max of the current window:
		- the deque holds indices, values decrease front → back
		- front slid out → `dq[0] <= i - k` → popleft
		- smaller values at the back → pop → they can never be max again
		- append the new index; once `i >= k - 1`, read `nums[dq[0]]`
	- Trace — `nums = [1, 3, -1]`, `k = 2`:
		```text
		i=0  x=1   append 0                  dq [0]
		i=1  x=3   pop 0 (1 < 3), append 1   dq [1]      → max 3
		i=2  x=-1  append 2                  dq [1, 2]   → max 3
		res = [3, 3] ✅
		```
	- Why the front is always the max:
		- everything behind it already got popped for being smaller
		- a bigger arrival pops the front too → becomes the new front
	- A heap also works → but can't evict stale maxima → the deque does it in O(n).

- ***Largest Rectangle in Histogram***
	- Solves: the biggest rectangle that fits under the bars (LC 84)
	- Problem: given bar heights of width 1 standing side by side, return the area of the largest rectangle that fits under them.
	- Sample: `heights = [2, 1, 5, 6, 2, 3]` → `10` ✅.
	- Code:
		```python
		def largest_rectangle(heights):
		    stack = []                           # indices; heights increase bottom → top
		    best = 0
		    for i in range(len(heights) + 1):
		        h = heights[i] if i < len(heights) else 0   # sentinel flush
		        while stack and heights[stack[-1]] > h:
		            height = heights[stack.pop()]
		            left = stack[-1] if stack else -1
		            best = max(best, height * (i - left - 1))
		        stack.append(i)
		    return best
		```
	- Why: an increasing stack keeps candidate left edges.
		- the first shorter bar closes the widest rectangle of every taller bar it pops
	- How: flip to an INCREASING stack of indices; pop while `heights[stack[-1]] > h`, and the popped bar just found its edges:
		- height → `heights[j]`, the popped bar
		- right edge → `i`, the bar that popped it
		- left edge → new stack top + 1 (empty stack → 0)
		- width → `i - left - 1` (empty stack → `i`)
	- Trace — `heights = [2, 1, 5, 6, 2, 3]`:
		```text
		i=0  h=2  push                     stack [0]
		i=1  h=1  pop 0 → 2×1 = 2          stack [1]        best 2
		i=2  h=5  push                     stack [1, 2]
		i=3  h=6  push                     stack [1, 2, 3]
		i=4  h=2  pop 3 → 6×1 = 6          stack [1, 2]     best 6
		          pop 2 → 5×2 = 10         stack [1]        best 10
		          push 4                   stack [1, 4]
		i=5  h=3  push                     stack [1, 4, 5]
		i=6  h=0  pop 5 → 3×1 = 3          stack [1, 4]     best 10
		          pop 4 → 2×4 = 8          stack [1]        best 10
		          pop 1 → 1×6 = 6          stack []         best 10 ✅
		```
	- Bars have width 1, side by side:
		- a rectangle spans a consecutive range
		- its height caps at the shortest bar in that range
	- The sentinel bar of height 0:
		- smaller than every real bar → flushes everything at the end
		- forgetting it → the last increasing stretch never resolves

- ***When to reach for a monotonic stack***
	- "Next greater/smaller element" → the pattern in one phrase
	- "Days until warmer" → index-gap answers on a decreasing stack
	- "Max of every window" → decreasing deque with an expiring front
	- "Largest rectangle under bars" → increasing stack + sentinel
	- "First obstacle to the left/right" → the template, or its reverse
	- Answer is a distance, or bounded by a window → store indices, not values
	- Brute force scans rightward per element → O(n²) → pops do it in O(n)

- ***Gotchas***
	- The stack stores INDICES → values are `arr[stack[-1]]`
		- storing values loses every distance answer
		- exception: LC 496 pushes values, because its answer is keyed by the value itself
	- Forgetting the sentinel → the last stretch never resolves → silent wrong answer
	- Circular arrays → iterate 2n with `i % n`
		- push only on pass 1 → no ghost indices
		- answers reset to -1 → pops are the only writers
	- Strict vs non-strict pop → decide once, keep it consistent
		- equal elements are fine either way → just don't mix
		- "greater" normally means strict → pop while top < new
	- Next greater → decreasing stack; next smaller → increasing
		- flipping both by accident finds the wrong edge
	- Window deque → evict the front BEFORE reading the max
		- a stale front reports a max that already left
	- Leftovers on the stack are normal
		- they never got an answer → keep the default

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Next greater / smaller | bigger to the right? → pop while top < new | direction and strictness of the pop | LC 496 |
| Circular next greater | array wraps? → loop `2n` and read `i % n` | push only on pass 1 | LC 503 |
| Daily temperatures | days until warmer? → `i - j` on each pop | what a pop writes: a value or a gap | LC 739 |
| Sliding window maximum | window max? → decreasing deque, the front expires | evict the front at `dq[0] <= i - k` | LC 239 |
| Largest rectangle | shorter bar? → pop, height × (i − left − 1) | sentinel 0 flushes the stack | LC 84 |

- Invariants that never change:
	- the stack/deque holds indices
	- one pass, left to right
	- a pop means the new element resolves the popped one
	- every element pushed once, popped at most once → O(n)
	- unresolved leftovers keep their default answer
