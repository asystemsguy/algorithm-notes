- Tier: core

- ***What changed from Two Pointers***
	- The problem changed:
		- the answer is CONTIGUOUS — a stretch of the array, not any pair of indices
		- the question is now best or worst over all windows, not "does a valid pair exist"
		- validity is a state property (counts, a set) that no single comparison can decide
		- dropping the state forces re-reading elements, which destroys the O(n) bound
	- The solution changed:
		- dropped: the "which pointer is dead" elimination and the arbitrary jump moves — no per-element proof now
		- added: a running state (sum, set, counts) that mirrors exactly `arr[left..right]`
		- added: record placement as a knob — after fixing (longest) vs before shrinking (shortest)
		- replaced: two movers with one engine — `right` grows, `left` shrinks while the rule demands; cost is now amortized
	- One-line delta: **two pointers decide which element to drop; a window keeps a running state so it can decide.**

- ***The One Template***
	- Solves: best CONTIGUOUS subarray / substring under a rule
	- The window is the stretch between `left` and `right`
	- right only grows, left only shrinks → each element enters and leaves once → O(n)
	- Window `[left..right]` holds a running state: sum, char set, counts
	- Size = `right - left + 1`
	- Code:
		```python
		left = 0
		state = <empty>              # sum, set, or counts
		best = <identity>            # 0, inf, "" ...
		for right in range(len(arr)):
		    add(arr[right])          # grow the window
		    while <shrink rule>:     # longest: while INVALID · shortest: while VALID
		        <record here for shortest>
		        remove(arr[left])
		        left += 1
		    <record here for longest>
		return best
		```
	- Why: one pass replaces checking every subarray, and the running state makes each step O(1) amortized.
	- How:
		- longest valid → grow every step, shrink WHILE INVALID, record after fixing
		- shortest valid → grow every step, shrink WHILE VALID, record before shrinking
		- fixed size → no shrink rule; add one, drop one, record each window
	- The rule must be MONOTONE:
		- positives → growing only raises the sum → clean
		- a negative breaks that → window answers go wrong → use [[Prefix Sums]]
	- Cost: O(n) time, O(1)-ish state (O(k) for counts or sets)

- ***Fixed Size Window*** - max sum of each window
	- Solves: the best (or every) window of exactly `k` elements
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

- ***Find All Anagrams*** (LC 438) - fixed window of `len(p)`, exact counts
	- Solves: every window that is a permutation of a pattern
	- Problem: given `s` and `p`, return every start index where a `len(p)`-long window is an anagram of `p`.
	- Sample: `s = "cbaebabacd"`, `p = "abc"` → `[0, 6]` ✅.
	- Code:
		```python
		def find_anagrams(s, p):
		    if len(p) > len(s):
		        return []
		    need = [0] * 26
		    window = [0] * 26
		    for ch in p:
		        need[ord(ch) - ord('a')] += 1
		    res = []
		    for right in range(len(s)):
		        window[ord(s[right]) - ord('a')] += 1
		        if right >= len(p):                      # window is one too long
		            window[ord(s[right - len(p)]) - ord('a')] -= 1
		        if window == need:                       # all 26 counts agree
		            res.append(right - len(p) + 1)       # window START
		    return res
		```
	- Why: an anagram is a multiset match, so a 26-slot count array decides a window in O(26).
	- How:
		- state = the two count arrays, one built from `p`.
		- the window is ALWAYS `len(p)` wide: add `s[right]`, then drop `s[right - len(p)]`.
		- match → record `right - len(p) + 1`, the window's start.
		- no shrink loop: a fixed window only slides.
	- Trace — `s = "cbaebabacd"`, `p = "abc"`:
		```text
		right 2: add 'a' → {a1,b1,c1} = need → res [0]
		right 3: add 'e', drop 'c' → {a1,b1,e1} → no
		right 4: add 'b', drop 'b' → {a1,b1,e1} → no
		right 5: add 'a', drop 'a' → {a1,b1,e1} → no
		right 6: add 'b', drop 'e' → {a1,b2} → no
		right 7: add 'a', drop 'b' → {a2,b1} → no
		right 8: add 'c', drop 'a' → {a1,b1,c1} → res [0,6] ✅
		right 9: add 'd', drop 'b' → {a1,c1,d1} → no
		```

- ***Longest Window*** (LC 3) - shrink while invalid
	- Solves: the longest window that still satisfies a rule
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
	- Trace — `"abcabcbb"`:
		```text
		right 2: window "abc"                  best 3
		right 3: a repeats → drop s[0]         window "bca"  best 3
		right 4: b repeats → drop s[1]         window "cab"  best 3
		right 5: c repeats → drop s[2]         window "abc"  best 3
		right 6: b repeats → drop s[3], s[4]   window "cb"   best 3
		right 7: b repeats → drop s[5], s[6]   window "b"    best 3 ✅
		```

- ***Shortest Window*** (LC 209) - shrink while valid
	- Solves: the smallest window that satisfies a rule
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

- ***Minimum Consecutive Cards*** (LC 2260) - shortest window holding a repeat
	- Solves: the fewest consecutive cards that contain two equal ones
	- Problem: given a row of cards, return the fewest consecutive cards that contain two equal ones, or -1 if no value repeats.
	- Sample: `[3,4,2,3]` → `4` ✅; `[1,0,5,3]` → `-1` ✅.
	- Code:
		```python
		def minimum_card_pickup(cards):
		    count = {}
		    left = 0
		    best = float('inf')
		    for right in range(len(cards)):
		        count[cards[right]] = count.get(cards[right], 0) + 1
		        while count[cards[right]] == 2:        # a pair is inside → shrink
		            best = min(best, right - left + 1)
		            count[cards[left]] -= 1
		            left += 1
		    return best if best != float('inf') else -1
		```
	- Why: the window turns valid the moment some value reaches count 2, and shrinking keeps that pair.
	- How:
		- grow right; add the new card to the counts.
		- while the JUST-ADDED card has count 2 → record length, drop `cards[left]`, `left += 1`.
		- only `right` can complete a new pair, so `count[cards[right]] == 2` is the whole validity test.
		- no pair anywhere → `best` stays inf → -1.
	- Trace — `[3,4,2,3]`:
		```text
		right 0 '3': count {3:1}
		right 1 '4': count {3:1, 4:1}
		right 2 '2': count {3:1, 4:1, 2:1}  → no pair yet
		right 3 '3': count[3] = 2 → best = 4 − 0 + 1 = 4
		             drop cards[0] → count[3] = 1, left 1 → stop → 4 ✅
		```

- ***Minimum Window Substring*** (LC 76) - shortest window covering every char of `t`
	- Solves: the smallest window that contains a whole multiset
	- Problem: given `s` and `t`, return the shortest substring of `s` holding every char of `t` (with multiplicity), or "" if none.
	- Sample: `s = "ADOBECODEBANC"`, `t = "ABC"` → `"BANC"` ✅.
	- Code:
		```python
		def min_window(s, t):
		    need = {}
		    for ch in t:
		        need[ch] = need.get(ch, 0) + 1
		    have = {}
		    formed = 0                        # distinct chars at their full count
		    left = 0
		    best = (float('inf'), 0, 0)       # (length, start, end)
		    for right in range(len(s)):
		        have[s[right]] = have.get(s[right], 0) + 1
		        if s[right] in need and have[s[right]] == need[s[right]]:
		            formed += 1
		        while formed == len(need):             # window covers t → try shorter
		            if right - left + 1 < best[0]:
		                best = (right - left + 1, left, right)
		            have[s[left]] -= 1
		            if s[left] in need and have[s[left]] < need[s[left]]:
		                formed -= 1
		            left += 1
		    return "" if best[0] == float('inf') else s[best[1]:best[2] + 1]
		```
	- Why: once every char is covered, dropping from the left can only shorten, so each valid window is measured once.
	- How:
		- state = `have` counts + `formed` = how many distinct chars of `t` are at full count.
		- `formed == len(need)` → valid → record, then shrink one step.
		- dropping a char below its need → `formed -= 1` → invalid → grow again.
		- the equality test while growing and the less-than test while shrinking must not be swapped, or `formed` drifts.
	- Trace — `s = "ADOBECODEBANC"`, `t = "ABC"`:
		```text
		right 5  'C': have A,B,C = 1 → formed 3 → "ADOBEC" len 6 → best 6
		          shrink → 'A' gone → formed 2, left 1
		right 10 'A': formed 3 → windows of len 10,9,8,7,6 → no gain → left 6
		right 12 'C': formed 3 → window 6..12 len 7
		          shrink → 6 → 5 "EBANC" → 4 "BANC" ✅ best
		          shrink → 'B' gone → formed 2 → stop
		result "BANC" ✅
		```

- ***When to reach for sliding window***
	- "longest / shortest contiguous subarray or substring"
	- the window rule is monotone — growing can only break it, shrinking can only fix it (or the reverse)
	- "at most k distinct", "sum ≥ target", "anagram of", "covering all of t"
	- a fixed size k → slide, no shrink loop
	- sum rules with negatives → not this note → [[Prefix Sums]]

- ***Gotchas***
	- window size → `right - left + 1`; forgetting the +1 undercounts
	- longest records AFTER fixing; shortest records WHILE valid — swapping them is a bug
	- shrink with `while`, not `if` — one step may not be enough
	- multiset windows need counts, not a set
	- fixed window: add one and drop exactly one; off-by-one on `right - k`
	- negative numbers break monotonicity → wrong answers

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Fixed size | add one, drop one, record every window | k, the window width | max-sum window |
| Fixed-size multiset | counts match need → record the window start | `need` counts + width k | LC 438 |
| Longest valid | grow, shrink while INVALID, record after | the validity rule and state | LC 3 |
| Shortest valid | grow, shrink while VALID, record first | the validity rule and state | LC 209, LC 2260 |
| Shortest covering | formed == len(need) → record, then shrink | need/have counts + formed | LC 76 |

- Invariants that never change:
	- `left` and `right` only move right
	- each element enters and leaves the window at most once
	- the running state mirrors exactly `arr[left..right]`
