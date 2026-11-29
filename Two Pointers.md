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
		- sliding window → a stretch that grows and shrinks
		- prefix sums → i, j over a precomputed array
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

- ***Sliding Window*** - same direction + a stretch between
	- Solves: best CONTIGUOUS subarray / substring under a rule
	- right only grows, left only shrinks → each element enters and leaves once → O(n)
	- Window [left..right] holds a running state: sum, char set, counts
	- Size = right - left + 1
	- Fixed size k — max sum of each window:
		- Problem: given an array and k, return the maximum sum of any k consecutive elements.
		- Sample: `[1,2,3,4]`, k = 2 → `7` ✅.
		- Code:
			```python
			window = sum(arr[:k])
			best = window
			for right in range(k, len(arr)):
			    window += arr[right] - arr[right - k]   # add new, drop old
			    best = max(best, window)
			```
		- Why: consecutive windows share k − 1 elements, so only the entering and leaving values change.
		- How: seed with `arr[:k]`; each step adds `arr[right]` and drops `arr[right - k]`; keep the best.
		- Trace — `[1,2,3,4]`, k = 2:
			```text
			seed [0..1] sum = 3, best = 3
			right 2: +3 − 1 = 5, best = 5
			right 3: +4 − 2 = 7, best = 7 ✅
			```
	- Longest valid (LC 3, longest substring without repeats):
		- Problem: given a string, return the length of the longest substring without repeating characters.
		- Sample: `"abcabcbb"` → `3` ✅.
		- Code:
			```python
			seen = set()
			left = best = 0
			for right in range(len(s)):
			    while s[right] in seen:     # rule broken → shrink
			        seen.remove(s[left])
			        left += 1
			    seen.add(s[right])
			    best = max(best, right - left + 1)
			```
		- Why: the window is always a valid substring, so the best valid one is seen as it grows.
		- How: grow right every step; while INVALID → shrink left; record AFTER fixing the window.
		- Trace — key steps for `"abcabcbb"`:
			```text
			right 2: window "abc"                  best 3
			right 3: a repeats → drop s[0]         window "bca"  best 3
			right 4: b repeats → drop s[1]         window "cab"  best 3
			right 5: c repeats → drop s[2]         window "abc"  best 3
			right 6: b repeats → drop s[3], s[4]   window "cb"   best 3
			right 7: b repeats → drop s[5], s[6]   window "b"    best 3 ✅
			```
	- Shortest valid (LC 209, subarray sum ≥ target):
		- Problem: given a positive array and a target, return the shortest subarray length with sum ≥ target.
		- Sample: `target = 7`, `[2,3,1,2,4,3]` → `2` ✅.
		- Code:
			```python
			total = 0
			left = 0
			best = float('inf')
			for right in range(len(arr)):
			    total += arr[right]
			    while total >= target:      # still valid → try shorter
			        best = min(best, right - left + 1)
			        total -= arr[left]
			        left += 1
			```
		- Why: once the window is valid, shrinking it can only improve the length.
		- How: grow right every step; while VALID → record, then shrink.
		- Trace — `target = 7`, `[2,3,1,2,4,3]`:
			```text
			right 3: total 8 ≥ 7 → best 4 → shrink → total 6
			right 4: total 10 ≥ 7 → best 4 → shrink → total 7 → best 3 → shrink → total 6
			right 5: total 9 ≥ 7 → best 3 → shrink → total 7 → best 2 ✅ → shrink → total 3
			```
	- Move rule summary:
		- longest → shrink on INVALID
		- shortest → shrink on VALID
	- Works only when the rule is MONOTONE:
		- positives → growing the window only raises the sum → clean
		- a negative breaks that → window answers go wrong
		- negatives → prefix sums (next section)

- ***Prefix Sums*** - precompute once, every range sum is O(1)
	- Solves: many range-sum queries; subarray sums with negatives
	- Build the prefix array:
		- Problem: given an array, precompute prefix sums so any range sum is O(1).
		- Sample: `[1,2,3]` → `pre = [0,1,3,6]`; sum of `arr[0..1]` is `3` ✅.
		- Code:
			```python
			pre = [0]
			for x in arr:
			    pre.append(pre[-1] + x)
			# sum of arr[i..j]  ==  pre[j+1] - pre[i]
			```
		- Why: each range sum becomes one subtraction of two stored values.
		- How: `pre[0] = 0`; append `pre[-1] + x` per element; `sum(arr[i..j]) = pre[j + 1] - pre[i]`.
		- Trace — `[1,2,3]`:
			```text
			pre = [0]
			x 1 → [0,1]
			x 2 → [0,1,3]
			x 3 → [0,1,3,6]
			sum arr[0..1] = pre[2] - pre[0] = 3 - 0 = 3 ✅
			```
	- Two pointers i, j over `pre`, but each "move" is O(1) arithmetic
	- Subarray sum == k (LC 560), negatives allowed:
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
	- Range sum query, immutable (LC 303): build once, answer each query in O(1)
	- Product of array except self (LC 238):
		- prefix products from the left, then a right-to-left pass
		- same skeleton with × instead of +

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

- ***When to reach for two pointers***
	- "sorted + find a pair with sum X" → opposite direction
	- "in place, remove / keep only…" → same direction
	- "longest / shortest contiguous sub…" → sliding window
	- "subarray sums" + negatives → prefix sums + hashmap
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
	- Sliding window with negatives → rule not monotone → wrong answer
	- Pairs → `while left < right` (left == right is not a pair)
	- Window size → `right - left + 1`, forgetting the +1 undercounts
	- Longest records after fixing, shortest records while valid → swapping them is a bug
	- Sum overflow in Java/C → `arr[left] + arr[right]` can exceed int → long

- ***Quick Reference Table***

| Shape | Pointers | Invariant / move rule | Classics |
| --- | --- | --- | --- |
| Same direction | slow = write, fast = read | everything before slow is done; fast always moves | LC 26, 27, 283 |
| Opposite direction | left, right at the ends | answer (if any) sits between them; move the useless side | LC 15, 11, 125, 167 |
| Sliding window | stretch left..right | grow right; shrink on the rule | LC 3, 209 |
| Prefix sums | i, j over `pre` | pre[j+1] - pre[i] in O(1) | LC 303, 560 |
| Fast/slow | slow ×1, fast ×2 | meet inside → cycle | LC 141, 142, 202 |

- Invariants that never change:
	- every pointer has one meaning — say it out loud first
	- every move must eliminate candidates → else it's O(n²) in disguise
	- each element enters and leaves at most once → O(n) total
