- Tier: core

- ***What changed from Binary Search***
	- The problem changed:
		- the old question was about ONE position; this one is about a PAIR or a partition
		- the input may be a linked list, with no index and no random access at all
		- the answer can be "which prefix survives" (dedupe in place), not a found value
		- no scalar test at `mid` exists, so you cannot tell which half is dead
	- The solution changed:
		- dropped: `mid`, the halving, and `res` as a saved candidate index
		- added: two indices with independent meanings — read/write, gap, converge pair, one per array
		- added: a move rule that must eliminate candidates safely, replacing the monotone predicate
		- cost moves from O(log n) with random access to O(n) in a single forward pass, O(1) space
	- One-line delta: **a monotone test over indices buys log n; without one, two pointers buy O(n).**

- ***The One Idea***
	- Solves: pair / partition / window problems in ONE pass, O(n) instead of O(n²)
	- Brute force: try every pair → O(n²)
	- Two pointers: each move permanently eliminates a BATCH of candidates
	- The only question per step: which pointer can't be part of the answer? → move that one
	- Invariant = the sentence that stays true after every move
		- state it before coding — it IS the algorithm
	- Five shapes of the same idea:
		- same direction → one scans, one keeps the boundary
		- opposite direction → converge from both ends
		- sliding window → separate note: [[Sliding Window]]
		- prefix sums → separate note: [[Prefix Sums]]
		- fast/slow → two speeds, meet = cycle
	- Cost: O(n) time, O(1) extra space (besides window state)

- ***Same Direction*** - read and write pointers
	- Solves: in-place rewrites — dedupe, move zeros, keep only matches
	- Read/write in place (LC 26, LC 27, LC 283):
		- Problem: given a sorted array, remove the duplicates in place and return the number of unique values.
		- Sample: `[1,1,2]` → `2`, with the array starting `[1,2]` ✅.
		- Code:
			```python
			slow = 0
			for fast in range(len(arr)):
			    if keep(arr[fast]):        # the keep-test is the only knob
			        arr[slow] = arr[fast]
			        slow += 1
			return slow                    # arr[:slow] is the answer
			```
		- Why: everything before `slow` is already the finished answer, so one forward pass is enough.
		- How:
			- `slow` = write position, `fast` = read position.
			- Invariant: everything BEFORE `slow` is the finished answer.
			- keep-test = `slow == 0 or arr[fast] != arr[slow - 1]` (LC 26)
			- keep-test = `arr[fast] != 0` (LC 283)
			- keep-test = `arr[fast] != val` (LC 27)
		- Trace — `[1,1,2]`:
			```text
			fast 0: 1  keep → arr[0] = 1, slow = 1
			fast 1: 1  dup  → skip
			fast 2: 2  keep → arr[1] = 2, slow = 2 ✅
			```
	- Middle of the list (LC 876):
		- Problem: given a linked list, return the middle node in one pass.
		- Sample: `1 → 2 → 3 → 4 → 5` → node `3` ✅.
		- Code:
			```python
			slow = fast = head
			while fast and fast.next:
			    slow = slow.next
			    fast = fast.next.next
			return slow                  # middle (second of two middles)
			```
		- Why: fast covers twice the distance, so when it falls off slow sits at the midpoint.
		- How: both start at `head`; fast takes 2 steps, slow takes 1; the GAP between pointers is the state.
		- Trace — `1 → 2 → 3 → 4 → 5`:
			```text
			start   slow 1   fast 1
			step 1  slow 2   fast 3
			step 2  slow 3   fast 5
			fast.next is null → stop → middle = 3 ✅
			```
	- Remove Nth from end (LC 19):
		- Problem: given a linked list and an integer n, remove the nth node from the end in one pass.
		- Sample: `1 → 2 → 3 → 4 → 5`, n = 2 → `1 → 2 → 3 → 5` ✅.
		- Code: same loop as LC 876 — send `fast` n nodes ahead, stop at `fast.next`, then unlink `slow.next`.
		- Why: the gap encodes the distance from the end, so the list length is never needed.
		- How:
			- send `fast` n nodes ahead.
			- invariant: the gap between `slow` and `fast` stays n.
			- when `fast.next` is null → `slow` stands just BEFORE the target → `slow.next = slow.next.next`.
		- Trace — `1 → 2 → 3 → 4 → 5`, n = 2:
			```text
			start    slow 1   fast 3     (gap = n = 2)
			step 1   slow 2   fast 4
			step 2   slow 3   fast 5
			fast.next null → slow 3 is the node before the target → unlink 4 ✅
			```

- ***Opposite Direction*** - converge from both ends
	- Solves: pair sums on a SORTED array, palindromes, widest container
	- Two sum on a sorted array (LC 167):
		- Problem: given a sorted array and a target, return the indices of the two values that add up to the target.
		- Sample: `[1,3,4,6,8,10]`, target `13` → indices `(1,5)` ✅.
		- Code:
			```python
			left, right = 0, len(arr) - 1
			while left < right:                # left == right is not a pair
			    s = arr[left] + arr[right]
			    if s == target:
			        return (left, right)
			    if s < target:
			        left += 1                  # old left pairs with nothing
			    else:
			        right -= 1                 # old right pairs with nothing
			```
		- Why: sorted order makes each comparison eliminate a whole row of the n² pair table.
		- How:
			- left starts at 0, right at n-1.
			- invariant: if a pair exists, it's always between left and right.
			- move rule: sum < target → `left += 1`; sum > target → `right -= 1`.
			- a move is safe: sum < target → old left + ANY remaining right is still < target → old left is dead for all future pairs.
			- one step kills a whole row of the n² table → O(n).
		- Trace — `arr = [1,3,4,6,8,10]`, target 13:
			```text
			[0,5]: 1 + 10 = 11 < 13 → left = 1
			[1,5]: 3 + 10 = 13 → return (1,5) ✅
			```
	- Valid palindrome (LC 125):
		- Problem: given a string, decide whether it reads the same from both ends.
		- Sample: `"abca"` → False ✅.
		- Code: the same opposite-direction loop — compare `s[left]` with `s[right]`, then move both inward.
		- Why: a mismatch at the ends can never be repaired by moving inward, so it is a permanent failure.
		- How: mismatch → False; match → both move inward.
		- Trace — `"abca"`:
			```text
			left 0 'a' vs right 3 'a' → match → left 1, right 2
			left 1 'b' vs right 2 'c' → mismatch → False ✅
			```
	- Reverse in place: swap ends, left += 1, right -= 1
	- Container with most water (LC 11):
		- Problem: given an array of wall heights, return the largest water area held between two walls.
		- Sample: `[1,8,6,2,5,4,8,3,7]` → `49` ✅.
		- Code: the same loop — area = min(height[left], height[right]) × (right - left), then move the SHORTER wall.
		- Why: the shorter wall caps the area, and every later partner is closer, so it can never win.
		- How: compute the area, update the best, then move the shorter wall inward.
		- Trace — key steps for `[1,8,6,2,5,4,8,3,7]`:
			```text
			l 0 (1), r 8 (7): area = 1 × 8 = 8      → move l
			l 1 (8), r 8 (7): area = 7 × 7 = 49 ✅   → move r (7 < 8)
			l 1 (8), r 7 (3): area = 3 × 6 = 18      → move r
			l 1 (8), r 6 (8): area = 8 × 5 = 40      → move r
			... remaining widths shrink → best stays 49
			```
	- Three sum (LC 15):
		- Problem: given an integer array, return every unique triplet that sums to zero.
		- Sample: `[-1,0,1,2,-1,-4]` → `[-1,-1,2]`, `[-1,0,1]` ✅.
		- Code: sort → fix `i` → run the two-pointer loop on `arr[i+1:]` with target `− arr[i]`.
		- Why: fixing one value turns three sum into the sorted two-sum problem.
		- How:
			- move ONE pointer per step, then re-test.
			- duplicates → skip the same value at the same level.
		- Trace — key steps for `[-1,0,1,2,-1,-4]`:
			```text
			sorted: [-4,-1,-1,0,1,2]
			i 0 (-4): need 4  → no pair
			i 1 (-1): need 1  → (-1,2) ✅ [-1,-1,2]
			                   → (0,1)   ✅ [-1,0,1]
			i 2 (-1): duplicate → skip
			i 3 (0):  need 0  → no pair
			```

- ***Sliding Window*** - separate note
	- Solves: best CONTIGUOUS subarray / substring under a rule
	- Full treatment: [[Sliding Window]]

- ***Prefix Sums*** - separate note
	- Solves: many range-sum queries; subarray sums with negatives
	- Full treatment: [[Prefix Sums]]

- ***Cycle Finding*** - fast and slow pointers
	- Solves: does a sequence loop back on itself? where does the loop start?
	- slow ×1, fast ×2 per step
	- Inside a loop, fast gains 1 per step → they MUST meet
	- Linked list cycle (LC 141):
		- Problem: given a linked list, return true if it contains a cycle.
		- Sample: `3 → 2 → 0 → -4` with the tail pointing back to `2` → True ✅.
		- Code:
			```python
			slow = fast = head
			while fast and fast.next:
			    slow = slow.next
			    fast = fast.next.next
			    if slow == fast:
			        return True              # met → cycle
			return False                     # fast fell off → no cycle
			```
		- Why: inside a loop fast closes the gap by one node per step, so it must land on slow.
		- How: both start at `head`; slow ×1, fast ×2; equal nodes → cycle; fast falls off → no cycle.
		- Trace — `3 → 2 → 0 → -4 → (back to 2)`:
			```text
			start   slow 3   fast 3
			step 1  slow 2   fast 0
			step 2  slow 0   fast 2
			step 3  slow -4  fast -4 → meet → True ✅
			```
	- Cycle start (LC 142):
		- Problem: given a linked list with a cycle, return the node where the cycle begins.
		- Sample: `3 → 2 → 0 → -4` with the tail pointing back to `2` → node `2` ✅.
		- Code: after the LC 141 loop meets, move `slow` back to `head` and step both ×1.
		- Why: distance(head → entry) == distance(meet → entry).
		- How: after they meet, move slow back to head; move BOTH ×1; they meet at the loop entry.
		- Trace — same list:
			```text
			meet at -4
			slow → head (3), fast stays at -4
			step 1: slow 2, fast 2 → meet at the entry ✅
			```
	- Happy number (LC 202):
		- Problem: given a number, return true if repeatedly summing the squares of its digits eventually reaches 1.
		- Sample: `19` → True ✅.
		- Code: the same fast/slow trick on the digit-square sequence.
		- Why: the sequence either reaches 1 or loops forever, and fast/slow detects the loop.
		- How: `next(x)` = sum of the squared digits; slow ×1, fast ×2; reaching 1 → True; meeting → False.
		- Trace — `19`:
			```text
			19 → 1² + 9² = 82
			82 → 8² + 2² = 68
			68 → 6² + 8² = 100
			100 → 1² = 1 ✅
			```
	- Middle of a linked list (LC 876) reuses the same ×1/×2 loop:
		- with a cycle → they meet; without → fast falls off, slow at the middle

- ***Teleporter Arrays*** - two pointers over TWO sorted arrays
	- Solves: walk two sorted sequences at once, switching (teleporting) where they share a value (LC 1537)
	- Problem: given two sorted arrays, walk one left to right and switch arrays at any shared value; return the max summed score.
	- Sample: `nums1 = [2,4,5,8,10]`, `nums2 = [4,6,8,9]` → `30` (`2,4,6,8,10`) ✅.
	- Code:
		```python
		def max_score(nums1, nums2):
		    i = j = 0
		    seg1 = seg2 = 0            # sums of the current stretch in each array
		    total = 0
		    while i < len(nums1) and j < len(nums2):
		        if nums1[i] < nums2[j]:
		            seg1 += nums1[i]
		            i += 1
		        elif nums1[i] > nums2[j]:
		            seg2 += nums2[j]
		            j += 1
		        else:                            # shared value = teleport point
		            total += max(seg1, seg2) + nums1[i]   # value counted ONCE
		            seg1 = seg2 = 0
		            i += 1
		            j += 1
		    while i < len(nums1):
		        seg1 += nums1[i]
		        i += 1
		    while j < len(nums2):
		        seg2 += nums2[j]
		        j += 1
		    return (total + max(seg1, seg2)) % (10**9 + 7)
		```
	- Why: shared values are the only teleport points, so the max splits into independent segments.
	- How:
		- one pointer per array, both only move forward — a merge, not a converge.
		- smaller value → add it to that array's segment sum and advance that pointer.
		- equal value → the segment is closed: add `max(seg1, seg2)`, then the shared value ONCE, reset both sums.
		- leftover tail → the longer array's remaining segment is added at the end.
		- greedy is safe: between two teleport points the arrays share nothing, so the bigger side always wins.
	- Trace:
		```text
		nums1 [2,4,5,8,10]   nums2 [4,6,8,9]
		2 < 4    → seg1 2 (i 1)
		4 == 4   → total 0 + max(2,0) + 4 = 6; segs 0; i 2, j 1
		5 < 6    → seg1 5 (i 3)
		8 > 6    → seg2 6 (j 2)
		8 == 8   → total 6 + max(5,6) + 8 = 20; segs 0; i 4, j 3
		10 > 9   → seg2 9 (j 4)
		j done   → seg1 10
		total 20 + max(10, 9) = 30 ✅
		```

- ***When to reach for two pointers***
	- "sorted + find a pair with sum X" → opposite direction
	- "in place, remove / keep only…" → same direction
	- "longest / shortest contiguous sub…" → [[Sliding Window]]
	- "subarray sums" + negatives → [[Prefix Sums]] + hashmap
	- "does it loop?" → fast/slow
	- "middle / k-th from end, one pass" → gap between two pointers
	- Checklist:
		- say what each pointer MEANS (the invariant) before coding
		- name the move rule: which step eliminates what
		- sorted? if not → sort first (indices change — sort pairs with them)
		- window rule monotone? if not → prefix sums

- ***Gotchas***
	- Opposite direction on unsorted data → the elimination is a lie → wrong answer
	- Moving both pointers in one step → skipped pairs
	- Pairs → `while left < right` (left == right is not a pair)
	- Sum overflow in Java/C → `arr[left] + arr[right]` can exceed int → long

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Read / write in place | keep-test passes → write at slow, slow + 1 | the keep-test | LC 26, LC 27, LC 283 |
| Gap pointers | fast ahead by n; the gap never changes | gap size | LC 876, LC 19 |
| Converge pair sum | sum too small → left + 1, too big → right - 1 | sorted input + target | LC 167, LC 15 |
| Converge palindrome | ends mismatch → False; match → both inward | skip rule for junk chars | LC 125 |
| Greedy converge | area is capped by the shorter wall → move it | which pointer caps the answer | LC 11 |
| Fast / slow cycle | meet → cycle; slow back to head finds the entry | the `next()` step | LC 141, LC 142, LC 202 |
| Merge two sorted arrays | advance the smaller; shared value → best stretch | the shared switch points | LC 1537 |

- Sliding window and prefix sums have their own notes: [[Sliding Window]] and [[Prefix Sums]]

- Invariants that never change:
	- every pointer has one meaning — say it out loud first
	- every move must eliminate candidates → else it's O(n²) in disguise
	- each element enters and leaves at most once → O(n) total
