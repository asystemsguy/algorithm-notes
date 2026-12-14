- Tier: advanced

- ***What changed from Dynamic Programming Patterns***
	- The problem changed:
		- the choices stop interacting: what you take now leaves every later option just as good
		- so the state collapses from a table dimension to one running number (`cur`, `reach`, `cur_end`)
		- there are no subproblems left to memoize, and no memo key to write
	- The solution changed:
		- the DP table is replaced by a proof — the exchange argument
		- swap the greedy choice into any optimal solution, show the result cannot get worse
		- then one pass after an optional sort: O(n) or O(n log n) instead of O(n · states)
		- DP stays the fallback the moment the exchange argument fails or one counterexample survives
	- One-line delta: **DP explores every branch and pays memory; greedy commits to one branch and pays with a proof.**

- ***The One Idea***
	- At each step, take the locally best choice — and NEVER revisit it
		- no take-backs, no re-planning, usually a single pass
		- that's the whole algorithm; the hard part is arguing why it works
	- Correctness must be ARGUED, not assumed
		- a valid greedy: the local choice never blocks a better global one
		- proof style = exchange argument
			- swap any solution's choice for the greedy one → can't make it worse
			- apply everywhere → greedy is at least as good as optimal
	- AlgoMonster itself files greedy under "Miscellaneous"
		- hardest pattern to recognize → the value is the canonical problems + when NOT to use it
	- The knobs per problem:
		- gas station → run `cur`, restart the start past any deficit
		- jump game → track `reach`, fail when an index passes it
		- jump game II → count layers of reach = greedy BFS
		- assign cookies → sort both, pair smallest-fit
		- intervals → sort by earliest end, keep-first

- ***Gas Station***
	- Solves: which station one car starts from to finish the circuit (LC 134)
	- Problem: given `gas[i]` and `dist[i]`, return the station to start from to finish the circuit, or -1 (LC 134).
		- `gas[i]` litres at station i; `dist[i]` litres to reach the next
	- Sample: `gas = [1,2,3,4,5]`, `dist = [3,4,5,1,2]` → `3` ✅.
	- Code:
		```python
		if sum(gas) < sum(dist):     # feasibility before optimizing
		    return -1
		cur = start = 0
		for i in range(len(gas)):
		    cur += gas[i] - dist[i]
		    if cur < 0:              # deficit → no start <= i works
		        cur = 0              # discard this attempt
		        start = i + 1        # greedy restart
		return start
		```
	- Why: exchange — any earlier start reaches station i with even less fuel.
		- swapping a failed start for `i + 1` can never lose a valid answer
	- How:
		- feasibility first: total gas < total dist → -1, no start can work
		- total gas ≥ total dist → exactly one start works (guaranteed unique)
		- run `cur` from a candidate start, adding `gas[i] - dist[i]`
		- `cur < 0` at station i → no start ≤ i can work; any earlier start arrives with even less fuel
		- restart at `i + 1`, never revisit — invariant: `start` is the earliest station not yet ruled out
	- Trace — `gas = [1,2,3,4,5]`, `dist = [3,4,5,1,2]`:
		```text
		totals 15 vs 15 → feasible

		i=0  cur 0 + (1−3) = −2 < 0 → cur 0, start 1
		i=1  cur 0 + (2−4) = −2 < 0 → cur 0, start 2
		i=2  cur 0 + (3−5) = −2 < 0 → cur 0, start 3
		i=3  cur 0 + (4−1) = +3
		i=4  cur 3 + (5−2) = +6      never negative → return 3 ✅
		```
	- Sanity check, the circuit from station 3: 3 → 6 → 4 → 2 → 0, never negative ✅
		- deltas in that order: +3, +3, −2, −2, −2
	- AlgoMonster framing: `gas[i]` litres at station i, `dist[i]` to the next — LC calls it `cost`
	- Cost: O(n) time, O(1) space, single pass

- ***Jump Game***
	- Solves: whether the last index is reachable at all (LC 55)
	- Problem: given `nums[i]` = the maximum jump length from index i, return whether the last index is reachable (LC 55).
	- Sample: `nums = [2,3,1,1,4]` → `True` ✅.
	- Code:
		```python
		reach = 0
		for i, jump in enumerate(nums):
		    if i > reach:           # gap in front of us
		        return False
		    reach = max(reach, i + jump)
		return True
		```
	- Why: exchange — jumps only ever extend `reach`, so taking the farthest jump now can never be worse than a shorter one.
	- How: scan left to right; invariant: every index ≤ `reach` is reachable, so `i > reach` means the route is broken → False.
	- Trace — `nums = [2,3,1,1,4]`:
		```text
		i=0: reach = max(0, 0+2) = 2
		i=1: reach = max(2, 1+3) = 4
		i=2: reach = max(4, 2+1) = 4
		i=3: reach = max(4, 3+1) = 4
		i=4: 4 > 4? no → reach = max(4, 4+4) = 8 → loop ends → True ✅
		```
	- Counter-trace — `nums = [3,2,1,0,4]`:
		```text
		i=0: reach = 3
		i=1: reach = max(3, 1+2) = 3
		i=2: reach = max(3, 2+1) = 3
		i=3: reach = max(3, 3+0) = 3
		i=4: 4 > 3 → never reachable → False ❌
		```
	- Cost: O(n) time, O(1) space

- ***Jump Game II***
	- Solves: the fewest jumps to reach the last index (LC 45)
	- Problem: given `nums[i]` = max jump length, return the fewest jumps to reach the last index (LC 45).
		- the last index is guaranteed reachable
	- Sample: `nums = [2,3,1,1,4]` → `2` ✅.
	- Code:
		```python
		jumps = cur_end = farthest = 0
		for i in range(len(nums) - 1):    # last index needs no jump out
		    farthest = max(farthest, i + nums[i])
		    if i == cur_end:              # layer exhausted
		        jumps += 1                # commit to the best jump
		        cur_end = farthest
		return jumps
		```
	- Why: exchange — every index in the current layer costs the same one jump.
		- committing to the farthest reach can never be worse than a shorter jump
	- How: greedy BFS — jump when the scan passes the layer's end; the next layer ends at the farthest reach seen.
		- layer k = every index reachable in k jumps → see [[Breadth First Search]]
		- knobs: `cur_end` = farthest with `jumps` so far, `farthest` = best seen in this layer
		- `i == cur_end` → layer exhausted → commit the jump and set `cur_end = farthest`
	- Trace — `nums = [2,3,1,1,4]`:
		```text
		i=0: farthest = 2,  i == cur_end → jumps 1, cur_end 2
		i=1: farthest = max(2, 1+3) = 4
		i=2: farthest = 4,  i == cur_end → jumps 2, cur_end 4
		i=3: farthest = max(4, 3+1) = 4,  3 < cur_end 4 → no commit
		loop ends → 2 ✅
		```
	- Cost: O(n) time, O(1) space

- ***Assign Cookies***
	- Solves: how many children one cookie each can be satisfied (LC 455)
	- Problem: given greed factors `g` and cookie sizes `s`, return how many children can be content, one cookie each (LC 455).
	- Sample: `g = [10,9,8,7]`, `s = [5,6,7,8]` → `2` ✅.
	- Code:
		```python
		g.sort(); s.sort()              # greed factors, cookie sizes
		child = cookie = 0
		while child < len(g) and cookie < len(s):
		    if s[cookie] >= g[child]:   # smallest cookie that fits
		        child += 1              # one more content child
		    cookie += 1                  # used — or too small for anyone left
		return child
		```
	- Why: exchange — the smallest cookie that fits an easy child should go to it.
		- the spare bigger cookie still serves a harder child, so the count never drops
	- How: sort both ascending, then pair smallest-fit — advance `cookie` always, `child` only on a fit.
		- invariant: every satisfied child took the smallest cookie that could satisfy it
		- classic sort-then-pair-smallest-fit → see [[Two Pointers]]
	- Trace — `g = [10,9,8,7]`, `s = [5,6,7,8]`:
		```text
		sorted: g [7,8,9,10], s [5,6,7,8]

		cookie 5 < 7  ✗ too small for 7 → skip
		cookie 6 < 7  ✗ too small for 7 → skip
		cookie 7 ≥ 7  ✅ child 1
		cookie 8 ≥ 8  ✅ child 2
		→ 2 ✅
		```
	- Cost: O(n log n) time for the sort, O(1) extra space

- ***Non-overlapping Intervals / Arrows***
	- Solves: the fewest removals that leave no overlaps (LC 435)
	- Problem: given intervals, return the fewest removals that leave no overlaps (LC 435).
		- the same rule gives the fewest arrows to burst all balloons (LC 452)
	- Sample: `[[1,2],[2,3],[3,4],[1,3]]` → `1` removal ✅.
	- Code:
		```python
		def erase_overlap(intervals):
		    intervals.sort(key=lambda x: x[1])   # by END
		    removed = 0
		    last_end = float("-inf")
		    for start, end in intervals:
		        if start >= last_end:            # disjoint → keep it
		            last_end = end
		        else:
		            removed += 1                  # starts too early → drop
		    return removed
		```
	- Why: exchange — the interval that ends earliest leaves the most room, so keeping it never blocks a better set.
	- How: sort by earliest end, keep the first, skip every interval that starts before the kept end.
	- Trace — `[[1,2],[2,3],[3,4],[1,3]]`, sorted by end:
		```text
		[1,2]  1 >= -inf → keep   last_end 2
		[2,3]  2 >= 2    → keep   last_end 3
		[1,3]  1 < 3     → drop   removed 1
		[3,4]  3 >= 3    → keep   last_end 4
		→ 1 removal ✅
		```
	- Full walkthrough in [[Intervals]] — same code, plus the arrows variant.

- ***When to reach for greedy (and when not)***
	- Reach for it when:
		- sorted data + a "take the best available" rule
		- the exchange argument holds — swapping in the greedy choice never hurts
		- streaming decisions — commit and move on, no take-backs
	- When NOT:
		- choices interact — taking one changes what the others are worth → DP → [[Dynamic Programming Patterns]]
		- can't articulate why local = global → fall back to DP
		- a swap can help AND hurt depending on the case → greedy is dead

- ***Gotchas***
	- greedy without a correctness argument = a guess, not an algorithm
	- ONE failing counterexample kills a greedy for good
		- DP survives by exploring every branch — greedy can't
	- tie-breaking matters — define it explicitly
		- sort by end? by start? by value? pick one and argue it
	- always check feasibility BEFORE optimizing
		- gas station: totals first — the restart logic assumes a feasible instance
	- "works on the examples" is not a proof — the exchange argument is

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Feasibility then restart | check totals, restart past any deficit | the restart point | LC 134 |
| Farthest reach | track max reach, fail on a gap | `reach` | LC 55 |
| Layer commit | jump when the layer ends, commit the farthest | `cur_end` vs `farthest` | LC 45 |
| Sort + pair | sort both, advance always, match on fit | the two pointers | LC 455 |
| Earliest end first | sort by end, keep if it clears `last_end` | the sort key | LC 435, LC 452 |

- Invariants that never change:
	- one pass after (at most) a sort → O(n) or O(n log n)
	- commit to each choice — never revisit, never take back
	- feasibility check before optimizing
	- an unproven greedy is a guess — argue it or use DP
