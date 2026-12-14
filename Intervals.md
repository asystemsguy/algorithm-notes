- Tier: core

- ***What changed from Sorting***
	- The problem changed:
		- the objects are ranges `[start, end]`, so two of them can overlap, contain, or just touch
		- "which comes first" is no longer obvious: a range has two ends, and only one of them drives the sweep
		- the ask is about neighbours — merge them, drop one, open one more room (LC 56, LC 435, LC 253)
		- the input may arrive sorted and disjoint, so the sort itself is sometimes skipped (LC 57)
	- The solution changed:
		- drop the general order: commit to ONE end — start for merge/insert/rooms, end for removals/arrows
		- drop the comparator: the sort key IS the algorithm, and the wrong end makes the greedy fail (LC 435)
		- replace the finished array with one running `last.end`, compared against each new `start`
		- add two conventions the sweep must settle: whether touching counts, and `max()` when extending
	- One-line delta: **sorting gives you an order; intervals need you to choose which end that order is on.**

- ***The One Template***
	- Every pattern in this note uses the same skeleton
	- Represent an interval as `[start, end]`
	- Sort by start — unless the pattern says end
	- Then sweep once, comparing `current.start` against `last.end`
	- Only 3 things change:
		- the sort key (start vs end)
		- the overlap test (does touching count?)
		- what you do on overlap (extend / drop / open a room)
			```python
			intervals.sort()                # by start, unless the pattern says end
			res = [intervals[0]]            # the last kept interval
			for start, end in intervals[1:]:
			    if start <= res[-1][1]:     # current.start vs last.end
			        <on overlap>            # extend / drop / open a room
			    else:
			        <no overlap>            # push new / keep / close a group
			return res
			```
	- The knobs per pattern:
		- merge intervals → sort by start → overlap extends `last.end` with `max()`
		- insert interval → already sorted → before / merge stretch / after
		- meeting rooms → sort by start → one clash → False
		- meeting rooms II → sort by start → min-heap of end times
		- non-overlapping intervals → sort by end → drop the late starter
		- arrows to burst balloons → sort by end → one arrow per overlap group
		- partition labels → no sort → extend `end`, cut at `i == end`

- ***Merge Intervals***
	- Solves: collapse overlapping ranges into their union (LC 56)
	- Problem: given a list of intervals, merge every pair that overlaps and return the disjoint intervals covering the same ranges.
	- Sample: `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]` ✅.
	- Code:
		```python
		def merge(intervals):
		    intervals.sort()                 # by start
		    res = [intervals[0]]
		    for start, end in intervals[1:]:
		        if start <= res[-1][1]:      # overlap
		            res[-1][1] = max(res[-1][1], end)   # extend, never shrink
		        else:
		            res.append([start, end])  # disjoint → new interval
		    return res
		```
	- Why: once sorted by start, an interval that overlaps the last kept one can only widen it.
	- How:
		- sort by start, seed `res` with the first interval
		- test `start <= res[-1][1]` → extend `res[-1][1]` with `max()`
			- use `max()` because the current interval can sit INSIDE the last one
		- otherwise → push `[start, end]` as a new interval
	- Trace — `[[1,3],[2,6],[8,10],[15,18]]`:
		```text
		sorted by start

		[1,3]   |--|
		[2,6]     |----|      2 ≤ 3    → extend → [1,6]
		[8,10]          |--|    8 > 6    → push [8,10]
		[15,18]              |---|   15 > 10 → push [15,18]

		result [1,6] [8,10] [15,18] ✅
		```
	- O(n log n) — the sort is the whole cost

- ***Insert Interval***
	- Solves: drop a new range into an already-sorted, disjoint list (LC 57)
	- Problem: given a sorted list of disjoint intervals and one new interval, insert it and merge whatever it touches.
	- Sample: `intervals = [[1,3],[6,9]]`, `new = [2,5]` → `[[1,5],[6,9]]` ✅.
	- Code:
		```python
		def insert(intervals, new):
		    res = []
		    i, n = 0, len(intervals)
		    while i < n and intervals[i][1] < new[0]:    # phase 1: ends before new
		        res.append(intervals[i])
		        i += 1
		    while i < n and intervals[i][0] <= new[1]:   # phase 2: overlaps new
		        new[0] = min(new[0], intervals[i][0])
		        new[1] = max(new[1], intervals[i][1])
		        i += 1
		    res.append(new)                              # the merged interval
		    res.extend(intervals[i:])                    # phase 3: everything after
		    return res
		```
	- Why: the list is already sorted and disjoint, so one linear pass can place the new range without sorting.
	- How:
		- phase 1 → copy intervals that end before `new[0]`
		- phase 2 → absorb overlaps into `new` with `min()` / `max()`
		- phase 3 → copy the rest unchanged
		- phase 1 uses strict `<` → touching counts as overlap here
	- Trace — `[[1,3],[6,9]]`, `new = [2,5]`:
		```text
		intervals [1,3] [6,9]   new [2,5]
		phase 1: [1,3].end 3 < 2? no → stop copying
		phase 2: [1,3] overlaps → new = [1,5]
		         [6,9].start 6 <= 5? no → stop absorbing
		phase 3: append [6,9]
		result [1,5] [6,9] ✅
		```
	- Variant: append `new`, sort, run merge intervals → simpler, O(n log n)

- ***Meeting Rooms***
	- Solves: can one person attend every meeting? (LC 252)
	- Problem: given a list of meeting intervals, decide whether one person can attend all of them without two overlapping.
	- Sample: `[[0,30],[5,10],[15,20]]` → False ✅.
	- Code:
		```python
		def can_attend_all(intervals):
		    intervals.sort()                 # by start
		    for i in range(1, len(intervals)):
		        if intervals[i][0] < intervals[i - 1][1]:
		            return False             # a clash
		    return True
		```
	- Why: sorted by start, a schedule works only if each meeting begins at or after the previous one ends.
	- How:
		- sort by start
		- first `next.start < prev.end` → return False
		- touching (`next.start == prev.end`) → still OK
	- Trace — `[[0,30],[5,10],[15,20]]`:
		```text
		0    5    10   15   20   25   30
		|----|----|----|----|----|----|
		|=============================|   [0,30]
		     |====|                        [5,10] → 5 < 30 → clash ✗
		                    |====|         [15,20] → never reached
		→ False ✅
		```
	- O(n log n)

- ***Meeting Rooms II***
	- Solves: minimum rooms to host all meetings (LC 253)
	- Problem: given meeting intervals, return the fewest rooms needed to run them all without conflicts.
	- Sample: `[[0,30],[5,10],[15,20]]` → 2 ✅.
	- Code:
		```python
		import heapq
		def min_rooms(intervals):
		    intervals.sort()                 # by start
		    heap = []                        # end times of busy rooms
		    for start, end in intervals:
		        if heap and heap[0] <= start:    # earliest room is free
		            heapq.heappop(heap)           # reuse it
		        heapq.heappush(heap, end)         # occupy a room until end
		    return len(heap)                     # peak occupancy
		```
	- Why: rooms needed equals the peak number of meetings running at the same time.
	- How:
		- sort by start
		- keep a min-heap of end times (see [[Heap]])
		- pop the earliest end while it is `<= start`, then push the new end
		- heap size at the end → rooms needed
	- Trace — `[[0,30],[5,10],[15,20]]`:
		```text
		0    5    10   15   20   25   30
		|----|----|----|----|----|----|
		|=============================|   room 1  (0-30)
		     |====|                        room 2  (5-10)
		                    |====|         room 2 again (15-20, 10 ≤ 15)

		heap walk: [30] → [10,30] → [20,30]
		peak 2 → 2 rooms ✅
		```
	- Alternative: sort starts and ends separately, walk both with two pointers (see [[Two Pointers]])
		- start event → rooms += 1
		- end event → rooms -= 1
		- on a tie → process the end first
		- answer → peak rooms along the walk
	- O(n log n), O(n)

- ***Non-overlapping Intervals***
	- Solves: minimum removals to make the rest disjoint (LC 435)
	- Problem: given a list of intervals, return how many must be removed so the remaining ones never overlap.
	- Sample: `[[1,2],[2,3],[3,4],[1,3]]` → 1 ✅.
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
	- Why: the earliest ender leaves the most room for the rest, so sorting by end makes the greedy optimal.
	- How:
		- sort by END, not start
		- `start >= last_end` → keep and move `last_end` to `end`
		- otherwise → count one removal, keep the old `last_end`
	- Counter-example — sorting by start instead:
		- earliest ender leaves the most room for the rest
		- sort by start + keep first → [[1,10],[2,3],[4,5]] removes 2
		- optimal removes 1 → drop [1,10], keep both small ones
	- Trace — `[[1,2],[2,3],[3,4],[1,3]]`:
		```text
		sort by end → [1,2] [2,3] [1,3] [3,4]
		[1,2]  keep         last_end 2
		[2,3]  2 >= 2 keep  last_end 3
		[1,3]  1 < 3  drop  removed 1
		[3,4]  3 >= 3 keep  last_end 4
		→ 1 removal ✅
		```
	- Touching (`start == last_end`) → keep, not an overlap
	- O(n log n)

- ***Minimum Number of Arrows to Burst Balloons***
	- Solves: fewest arrows to pop every balloon (LC 452)
	- Problem: given balloon intervals, return the smallest number of arrows that bursts every balloon.
	- Sample: `[[10,16],[2,8],[1,6],[7,12]]` → 2 ✅.
	- Code:
		```python
		def min_arrows(points):
		    points.sort(key=lambda x: x[1])      # by END
		    arrows = 1
		    arrow_pos = points[0][1]             # shoot at the group's right edge
		    for start, end in points[1:]:
		        if start > arrow_pos:            # outside the group → new arrow
		            arrows += 1
		            arrow_pos = end
		    return arrows
		```
	- Why: sorting by end lets one arrow at a group's earliest end still reach every balloon in that group.
	- How:
		- balloon → interval `[x_start, x_end]`
		- sort by END, shoot the first arrow at the first end
		- `start > arrow_pos` → new arrow at this balloon's end
		- `start <= arrow_pos` → already burst, same group
	- Trace — `[[10,16],[2,8],[1,6],[7,12]]`:
		```text
		sort by end → [1,6] [2,8] [7,12] [10,16]

		1    6
		|----|
		   2      8
		   |------|
		         7     12
		         |-----|
		               10    16
		               |------|
		^6             ^12

		[2,8]   2 ≤ 6  → same group
		[7,12]  7 > 6  → arrow 2 at 12
		[10,16] 10 ≤ 12 → same group
		→ 2 arrows ✅
		```
	- The group's END is the safest shot → every member reaches it
	- Touching counts here: test is `start > arrow_pos`, not `>=`
		- an arrow at x still bursts a balloon ending exactly at x
	- O(n log n)

- ***Partition Labels***
	- Solves: cut the string into the most parts, each letter in one part (LC 763)
	- Problem: given a string, split it into the largest number of parts so no letter spans two parts, and return the part sizes.
	- Sample: `s = "ababcc"` → `[4,2]` ✅.
	- Code:
		```python
		def partition_labels(s):
		    last = {c: i for i, c in enumerate(s)}   # letter → last index
		    res = []
		    start = end = 0
		    for i, c in enumerate(s):
		        end = max(end, last[c])         # segment must reach c's end
		        if i == end:                     # no letter jumps past here
		            res.append(i - start + 1)    # cut
		            start = i + 1
		    return res
		```
	- Why: each letter spans an implicit interval from its first to its last index.
		- a part can end only where no letter reaches further
	- How:
		- map every letter to its LAST index
		- sweep left to right, extending `end` with `max(end, last[c])`
		- cut when `i == end`, record `i - start + 1`, move `start`
	- Cut safety:
		- a cut is safe only if no letter inside reaches past it
		- `end == i` → every letter so far ends at or before i
	- Trace — `s = "ababcc"`:
		```text
		index  0 1 2 3 4 5
		char   a b a b c c
		last   a→2  b→3  c→5

		i=0 a  end=2
		i=1 b  end=3
		i=2 a  end=3
		i=3 b  end=3 → i == end → cut size 4, start 4
		i=4 c  end=5
		i=5 c  end=5 → i == end → cut size 2
		→ [4,2] ✅
		```
	- O(n) time, O(1) extra (26 letters)

- ***When to reach for intervals***
	- "meetings / schedules / ranges / overlaps" in the statement
	- "merge / count / remove overlapping" as the ask
	- Input is pairs shaped like [start, end]
	- "minimum rooms / machines / servers to serve everything" → meeting rooms II skeleton
	- "remove the fewest so the rest is valid" → sort-by-end greedy
	- "split into as many parts as possible" → partition labels sweep

- ***Gotchas***
	- Sort by START vs END is the whole difference:
		- merge / insert / rooms → start
		- removal / arrows → end
	- Touching endpoints (one's end == next's start):
		- merge (LC 56) → fusing them is harmless either way
		- attend (LC 252) / remove (LC 435) → fine, not an overlap
		- arrows (LC 452) → still one arrow
		- ask the interviewer which convention counts
	- Extend with `max()`, never plain assignment
		- a contained interval would shrink `last.end`
	- ALWAYS sort first — the sweep silently breaks otherwise
	- Keep-earliest-START is not keep-earliest-END
		- the removal greedy needs the END sort, no exceptions
	- Two-pointer rooms: on a tie, process the end first
		- otherwise back-to-back meetings double-book a room

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Sort-by-start sweep | overlap the last kept? → extend / absorb / fail | on overlap: extend, absorb, or return False | LC 56, LC 57, LC 252 |
| Peak occupancy heap | rooms needed? → min-heap of ends, size = peak | pop ends `<= start`, then push | LC 253 |
| Event sweep | two sorted lists? → +1 at a start, −1 at an end | on a tie, process the end first | LC 253 |
| Sort-by-end greedy | fewest removals? → keep the earliest ender | touching counts? arrows `>`, removals `>=` | LC 435, LC 452 |
| Implicit interval sweep | letter → its last index; cut when `i == end` | a last-index map instead of a sort | LC 763 |

- Invariants that never change:
	- sort first — every sweep assumes order
	- the test is always a `start` against some kept `end`
	- extend only with `max()` — never shrink an end
	- greedy removal → keep the earliest ender
	- rooms needed → peak simultaneity, not meeting count
