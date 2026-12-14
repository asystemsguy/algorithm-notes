- Tier: advanced

- ***What changed from Intervals***
	- The problem changed:
		- intervals answer a yes/no about one pair; sorting that one list is enough
		- now many objects stay open at once and the question is "how many / how much at once"
		- the answer is a running total along a coordinate, not a verdict per pair
		- so one sorted list of intervals can no longer answer it
	- The solution changed:
		- every interval becomes two events: `+1` at the start, `-1` at the end
		- the sort key moves from the interval start to the event coordinate
		- a live state replaces the pairwise comparison: a counter, a heap, or a y-interval list
		- each strip `[prev, x)` is measured with the old state, then the delta is applied
	- One-line delta: **intervals compare a pair; the sweep turns each edge into an event and asks the state what is live.**

- ***The Idea***
	- Solves: problems that ask "how much / how many at once" over intervals or rectangles
	- Turns a 2D problem into a series of 1D events along one axis
		- every object becomes a start event and an end event
		- sort the events by coordinate, then walk them once
		- nothing changes between two events → the state is constant on that strip
	- The state you carry is the whole design choice:
		- a counter → how many intervals are open here (LC 253)
		- a heap / multiset → the tallest live interval (skyline, LC 218)
		- a list of y-intervals → the covered height (LC 850)
	- Cost = one sort + one pass → O(n log n), with n = number of events
	- Coordinate compression shrinks a huge coordinate range while keeping the order
		- map every coordinate to its rank → index an array instead of a tree
	- AlgoMonster framing: order the objects by one dimension, then sweep a line across
		- geometric intersections, scheduling, and combined areas are the three classic homes

- ***The One Template***
	- Solves: overlap, coverage, and "how much at once" questions over intervals
	- Code:
		```python
		def sweep(intervals):
		    events = []
		    for start, end in intervals:
		        events.append((start, +1))          # open
		        events.append((end, -1))            # close
		    events.sort()                           # by coordinate, closes first

		    state = empty_state()
		    prev = events[0][0]
		    for x, delta in events:
		        answer += (x - prev) * measure(state)   # the strip [prev, x)
		        state = apply(state, delta)             # enter / leave
		        prev = x
		    return answer
		```
	- Why: the answer only changes at event coordinates, so the gap between two events is one uniform piece.
	- How:
		- `events.sort()` → coordinate first; at equal x, `-1` sorts before `+1`
		- measure the strip BEFORE applying the event at `x` — the strip is half-open `[prev, x)`
		- `state` answers "what is live right now": a count, a heap, or a y-list
		- equal x → the strip is empty, so event order there cannot affect the sum
		- each event costs O(log n) or less → the sort dominates
	- Trace — intervals `[1,3]`, `[2,4]`, state = active count:
		```text
		events (1,+1) (2,+1) (3,−1) (4,−1)
		prev 1, active 0

		x=1  width 0  active 0 → 1
		x=2  width 1  active 1 → 2    ← max 2
		x=3  width 1  active 2 → 1
		x=4  width 1  active 1 → 0
		```

- ***Union Area of Rectangles***
	- Solves: total area covered by a set of rectangles, overlaps counted once (LC 850)
	- Problem: given axis-aligned rectangles as `[x1, y1, x2, y2]`, return the area of their union.
	- Sample: `[[1,1,4,3],[2,2,5,4]]` → `10` ✅ (areas 6 and 6, overlap 2)
	- Code — the sweep:
		```python
		def rectangle_area(rectangles):
		    events = []
		    for x1, y1, x2, y2 in rectangles:
		        events.append((x1, +1, y1, y2))         # enter at x1
		        events.append((x2, -1, y1, y2))         # leave at x2
		    events.sort()                               # by x, closes before opens

		    area = 0
		    active = []                                 # y-intervals currently covered
		    prev = events[0][0]
		    for x, delta, y1, y2 in events:
		        area += (x - prev) * covered(active)    # the strip [prev, x)
		        if delta == 1:
		            active.append((y1, y2))
		        else:
		            active.remove((y1, y2))
		        prev = x
		    return area
		```
	- Code — the state helper:
		```python
		def covered(active):
		    if not active:
		        return 0
		    active.sort()
		    total = 0
		    lo, hi = active[0]
		    for a, b in active[1:]:
		        if a <= hi:
		            hi = max(hi, b)                     # overlap → extend
		        else:
		            total += hi - lo
		            lo, hi = a, b
		    return total + hi - lo
		```
	- Why: the covered height only changes at rectangle edges, so each x-strip is one rectangle of width × merged height.
	- How:
		- each rectangle becomes two events: `+1` at `x1`, `-1` at `x2` → half-open, touching edges do not overlap
		- the event x's cut the plane into strips `[prev, x)`
		- `covered(active)` merges the live y-intervals and sums their lengths
		- add width × merged height per strip
		- at equal x, close before open, so the zero-width strip settles cleanly
	- Trace — the strips for `[[1,1,4,3],[2,2,5,4]]`:
		```text
		events (1,+1,1,3) (2,+1,2,4) (4,−1,1,3) (5,−1,2,4)

		[1,2)  active [(1,3)]        h 2  → 1 × 2 = 2
		[2,4)  active [(1,3) (2,4)]  h 3  → 2 × 3 = 6
		[4,5)  active [(2,4)]        h 2  → 1 × 2 = 2
		                                     total 10 ✅
		```
	- Sanity check: 6 + 6 − 2 = 10, where the overlap is `[2,4) × [2,3)` = 2 ✅
	- Cost: O(n² log n) here because `covered` re-sorts; a segment tree or a sorted multiset brings it to O(n log n).

- ***When to reach for line sweep***
	- "How many at once", "max overlapping", "total covered area"
	- Everything is an interval or a rectangle and you can sort by one edge
	- The answer changes only at edges → strips between edges are uniform
	- Two axes of objects overlap → sweep one axis, index the other
	- Signals: "union of", "coverage", "at the same time", "max height across x"
	- Neighbor: [[Intervals]] sorts and walks one list; line sweep keeps a live STATE, so many objects stay open at once
	- Checklist:
		- write the event list (coordinate, delta, payload)
		- decide the tie order at the same coordinate
		- pick the state: counter, heap, or interval list
		- measure the strip before applying the event

- ***Gotchas***
	- Measuring the strip after applying the event
		- the new rectangle is then charged for the width before it even started
	- Closed vs half-open edges
		- `[x1, x2)` keeps touching rectangles disjoint (`[[0,0,2,2],[2,0,4,2]]` → 8)
		- treating the right edge as included double-counts the shared edge
	- `active.remove(...)` on duplicates
		- two identical rectangles need a multiset or a count → never a `set()`
	- Forgetting the final strip
		- the loop charges `[prev, x)` per event; a trailing tail needs its own event
	- Sorting by payload instead of coordinate
		- the tuple compares every field → keep `x` first, put `delta` second
	- A counter where a height is needed
		- a counter answers "how many", not "how tall" → use a heap or a multiset
	- Heap without lazy deletion
		- an ended interval stays at the top → pop until the top is still live

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Event sweep | sort events, measure the strip, then apply | event tuple + tie order | every sweep |
| Counter state | open +1, close −1, keep the max running total | the delta sign | LC 253 |
| Heap state | tallest live interval sits on top | max-heap + lazy delete | LC 218 |
| Merge state | merge the live y-spans, sum the gaps | how the y-list merges | LC 850 |
| Coordinate compression | rank each coordinate, index an array | rank map vs segment tree | big-coordinate sweeps |

- Invariants that never change:
	- events are sorted by the sweep coordinate first
	- the strip `[prev, x)` is measured with the OLD state
	- at equal coordinates, close before open
	- after each event the state equals exactly the objects covering `(x, next_x)`
	- one sort + one pass → O(n log n) unless the state update is worse
