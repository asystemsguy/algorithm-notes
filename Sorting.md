- Tier: core

- Comparison sorting costs O(n log n); stability and the comparator shape decide which sort to use.

- ***What changed from the unsorted scan***
	- The problem changed:
		- an unsorted scan answers one position at a time and re-reads the input for each → O(n²) comparisons
		- "which of these two comes first" is answerable locally, and that local answer is the whole cost
		- order is asked for once and then reused by every later pass, so paying up front is worth it
		- equal items may need to keep their arrival order → the tie rule becomes part of the answer
	- The solution changed:
		- drop the per-position rescan: spend the comparisons once, in a divide-and-conquer shape → O(n log n)
		- drop the inline test repeated at every site: a key function states the rule in one place
		- replace the growing sorted prefix with a scratch array (merge) or in-place partitions (quick)
		- add an explicit tie decision — `<=` in the merge, `<=` in the partition, keeps equal items in input order
	- One-line delta: **a scan rebuilds the answer for every position; one sort builds the order every later pattern reads.**

- ***The One Template***
	- Solves: put a collection in order under some rule, in one call
	- Problem: given a list of items and a rule for ordering two of them, return the items in that order.
	- Sample: `["bbb", "a", "cc"]` sorted by length → `["a", "cc", "bbb"]` ✅.
	- Code:
		```python
		def sort_by(items, key):
		    return sorted(items, key=key)      # stable, ascending, O(n log n)
		```
	- Why: comparison sort only answers "which of these two comes first", n log n times over.
	- How: the key function maps an item to whatever should be compared.
		- `reverse=True` flips the whole order → equal keys still keep their input order
		- descending by a number → `key=lambda x: -x`
		- several rules chained → return a tuple, compared field by field
		- two items compared directly → `cmp_to_key(cmp)` (see the comparator section)
	- Trace — keys first, then the order they induce:
		```text
		items  bbb  a  cc
		keys     3   1   2
		order  a(1) · cc(2) · bbb(3)
		→ ["a", "cc", "bbb"] ✅
		```

- ***Merge Sort***
	- Solves: a guaranteed O(n log n) sort that is stable — no worst-case cliff (LC 912)
	- Problem: given an array of integers, return it sorted ascending.
	- Sample: `[5, 2, 4, 1]` → `[1, 2, 4, 5]` ✅.
	- Code:
		```python
		def merge_sort(arr):
		    if len(arr) <= 1:                     # one element is already sorted
		        return arr
		    mid = len(arr) // 2
		    left = merge_sort(arr[:mid])          # sort the left half
		    right = merge_sort(arr[mid:])         # sort the right half

		    res = []
		    i = j = 0
		    while i < len(left) and j < len(right):
		        if left[i] <= right[j]:           # <= on ties → STABLE
		            res.append(left[i])
		            i += 1
		        else:
		            res.append(right[j])
		            j += 1
		    res.extend(left[i:])                  # drain both leftovers
		    res.extend(right[j:])
		    return res
		```
	- Why: two sorted halves merge in one linear pass → T(n) = 2T(n/2) + O(n) → O(n log n).
	- How: split at mid, recurse on both halves, then merge with one read pointer per half.
		- the split is by position → no pivot can be chosen badly
		- `<=` takes from the left on ties → equal items keep their order (stable)
		- scratch space O(n) for `res`; recursion depth O(log n)
		- the base case is free: 0 or 1 element is sorted already
	- Trace — split down to singletons, then merge back up:
		```text
		[5, 2, 4, 1]
		├─ [5, 2]
		│  ├─ [5] · [2]
		│  └─ merge 5 vs 2 → 2 < 5 → [2, 5]
		└─ [4, 1]
		   ├─ [4] · [1]
		   └─ merge 4 vs 1 → 1 < 4 → [1, 4]
		merge [2, 5] + [1, 4]:
		  1 < 2 → 1 · 2 < 4 → 2 · 4 < 5 → 4 · drain 5
		→ [1, 2, 4, 5] ✅
		```

- ***Quick Sort***
	- Solves: sorting in place, with no O(n) scratch array (LC 912)
	- Problem: given an array of integers, sort it in place ascending.
	- Sample: `[3, 6, 1, 8, 4]` → `[1, 3, 4, 6, 8]` ✅.
	- Code:
		```python
		def quick_sort(arr, lo, hi):
		    if lo >= hi:                          # 0 or 1 element left
		        return
		    pivot = arr[hi]                       # Lomuto: pivot = last element
		    i = lo                                # first slot of the ≤ pivot zone
		    for j in range(lo, hi):
		        if arr[j] <= pivot:
		            arr[i], arr[j] = arr[j], arr[i]
		            i += 1
		    arr[i], arr[hi] = arr[hi], arr[i]     # pivot into its final index
		    quick_sort(arr, lo, i - 1)            # everything smaller
		    quick_sort(arr, i + 1, hi)            # everything larger
		```
	- Why: one partition fixes the pivot's final position, so both sides sort independently with no merge.
	- How: Lomuto partition; `i` counts how many elements ≤ pivot have been seen.
		- before the last swap: `arr[lo:i] ≤ pivot` and `arr[i:hi] > pivot`
		- recurse on `[lo, i-1]` and `[i+1, hi]` → the pivot itself never moves again
		- average O(n log n); worst O(n²) on already-sorted input with a last-element pivot
		- fix the worst case by swapping a random index with `hi` before partitioning
		- extra space = the call stack, O(log n) on average
	- Trace — `[3, 6, 1, 8, 4]`, first pivot 4:
		```text
		pivot 4 · i 0
		  j 0: 3 ≤ 4 → swap(0, 0) · i 1          [3, 6, 1, 8, 4]
		  j 1: 6 ≤ 4 ✗
		  j 2: 1 ≤ 4 → swap(1, 2) · i 2          [3, 1, 6, 8, 4]
		  j 3: 8 ≤ 4 ✗
		  swap(i 2, hi 4)                        [3, 1, 4, 8, 6] ← pivot 4 fixed at index 2
		left [3, 1] · pivot 1 → swap(0, 1)        [1, 3]
		right [8, 6] · pivot 6 → swap(3, 4)       [6, 8]
		→ [1, 3, 4, 6, 8] ✅
		```

- ***Built-in Sort + Custom Comparator***
	- Solves: an order no single field expresses — pairwise rules like "largest number" (LC 179)
	- Problem: given non-negative integers, arrange them so their concatenation is the largest number, as a string.
	- Sample: `[3, 30, 34, 5, 9]` → `"9534330"` ✅.
	- Code:
		```python
		from functools import cmp_to_key

		def largest_number(nums):
		    def cmp(x, y):
		        if x + y > y + x:              # x in front builds the bigger number
		            return -1
		        if x + y < y + x:
		            return 1
		        return 0                       # tie → keep the current order

		    strs = sorted([str(x) for x in nums], key=cmp_to_key(cmp))
		    res = "".join(strs)
		    return "0" if res[0] == "0" else res    # ["0", "0"] → "0", not "00"
		```
	- Why: "bigger" is not a property of one number — it depends on the pair, so no key function exists.
	- How: the comparator returns a negative number when its first argument should come first.
		- `cmp_to_key` adapts the pairwise comparator into something `sort` can use
		- compare `x + y` against `y + x` — same length, so plain string order is enough
		- the leading-zero guard turns `"00"` into `"0"`
		- Java: `Arrays.sort` with a lambda returning `(b + a).compareTo(a + b)`
	- Trace — the list after each number lands in place:
		```text
		"3"  → ["3"]
		"30" → "330" > "303" → ["3", "30"]
		"34" → "343" > "334" → before "3" · "3430" > "3034" → ["34", "3", "30"]
		"5"  → "534" > "345" → ["5", "34", "3", "30"]
		"9"  → "95" > "59" → ["9", "5", "34", "3", "30"]
		→ "9534330" ✅
		```
	- Two keys, no comparator needed — return a tuple as the key:
		- Problem: given a list of strings, order them by length, then lexicographically.
		- Sample: `["bb", "a", "ab", "b"]` → `["a", "b", "ab", "bb"]` ✅.
		- Code:
			```python
			arr.sort(key=lambda s: (len(s), s))    # primary, then tiebreak
			```
		- Why: tuples compare element by element, so the second field only decides ties.
		- How: a longer chain is just a longer tuple; `reverse=True` flips every field at once.
		- Trace — group by length, then order inside each group:
			```text
			keys: "bb" → (2, "bb") · "a" → (1, "a") · "ab" → (2, "ab") · "b" → (1, "b")
			length 1: "a" < "b"       → a, b
			length 2: "ab" < "bb"     → ab, bb
			→ ["a", "b", "ab", "bb"] ✅
			```

- ***When to reach for which sort***
	- built-in sort → the default; it answers most problems on its own
	- stability needed (equal items keep input order) → merge sort or the built-in
	- O(1) extra space needed → heap sort; quick sort is close (stack only, no scratch array)
	- a guaranteed worst case needed → merge sort; quick sort can degrade to O(n²)
	- nearly sorted input → insertion sort (or the built-in, which detects runs)
	- only a partial answer (kth smallest) → quickselect or a heap → [[Heap]], never a full sort
	- "arrange to make the largest / smallest X" → custom comparator

- ***Gotchas***
	- an inconsistent comparator → garbage order (Java even throws "violates its general contract")
	- wrong sign → `-1` means "first argument comes FIRST", not "first argument is bigger"
	- comparing numbers as strings → "10" < "9"
	- quick sort with a last-element pivot on sorted input → O(n²) and a deep stack
	- merge sort without the drain step → the leftover tail is lost
	- a strict `<` in the merge → equal items get swapped → stability gone
	- `list.sort` returns None → use `sorted` when you need the value back
	- sorting away the original index → sort `(value, index)` tuples instead

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Key sort | one call; the key maps an item to its rank | the key function | default sort |
| Tuple key | chain rules in a tuple; ties fall through | tuple fields + reverse | multi-rule order |
| Custom comparator | no key fits → compare the pair itself | the sign convention | LC 179 |
| Merge sort | split at mid, merge halves, keep ties left | tie rule in the merge | LC 912 |
| Quick sort | partition around a pivot, it lands fixed | pivot choice | LC 912 |

- Invariants that never change:
	- comparison sort cannot beat O(n log n); beating it needs key tricks, not comparisons
	- the comparator must be a consistent total order — transitive and antisymmetric
	- stability means equal keys keep their input order; only stable sorts give that
	- a merge never interleaves: each half keeps its own internal order
	- divide and conquer sorts do no work on the way down — all of it on the way up
