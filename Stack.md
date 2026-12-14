- Tier: advanced

- ***What changed from the array index***
	- The problem changed:
		- an array answers "the element at position i" — any position, any order, in O(1)
		- here the position is unknown: the thing wanted is whatever is still open and came last
		- access is not random but strictly reversed — last in, first read
		- the question is about nesting and undo, never about addressing
	- The solution changed:
		- drop indexing: no `arr[i]`, no offset arithmetic, no notion of where anything sits
		- keep one end only — `append` and `pop` — and the last push is the next read
		- the invariant: every push gets exactly one pop, in reverse → a `)` never skips a frame
		- state rides along instead: a parallel `mins` stack, or a saved frame of `res` and `sign`
		- cost is O(1) per operation, but only at the top — the middle is unreachable by design
	- One-line delta: **LIFO replaces random access — you lose O(1) at any index and gain O(1) on the last open item.**

- ***The One Idea***
	- Solves: "the latest thing still open" problems — nesting, undo, a running minimum
	- A stack is LIFO: the last thing in is the first thing out
	- It is not storage — it remembers one thing: what is still OPEN
		- an unclosed parenthesis
		- a value to restore when the current branch ends
	- Two shapes cover this note:
		- a parallel stack of derived values → Min Stack
		- a checkpoint stack of saved context → Basic Calculator
	- The code's nesting mirrors the data's nesting:
		- `(` pushes, `)` pops → inside-out, exactly like the call stack
	- Cost: O(n) time, O(n) space — each element is pushed once and popped once
	- Monotonic stack = the same stack plus an ordering invariant → [[Monotonic Stack]]

- ***Min Stack***
	- Solves: keep the minimum of a live stack while push/pop change it (LC 155)
	- Problem: given a stream of `push`, `pop`, `top`, `getMin` operations, answer every read in O(1).
	- Sample: push `5`, `3`, `7` → `getMin` = `3`; pop twice → `top` = `5` ✅.
	- Code:
		```python
		    class MinStack:
		        def __init__(self):
		            self.stack = []
		            self.mins = [float("inf")]      # mins[k] = min of the first k values

		        def push(self, val):
		            self.stack.append(val)
		            self.mins.append(min(val, self.mins[-1]))

		        def pop(self):
		            self.mins.pop()                 # pop BOTH, in lockstep
		            return self.stack.pop()

		        def top(self):
		            return self.stack[-1]

		        def getMin(self):
		            return self.mins[-1]            # running minimum of the stack
		```
	- Why: `min(self.stack)` is O(n), and the minimum only changes on push/pop — so cache one minimum per stack slot.
	- How:
		- `mins[k]` = the smallest of the first `k` pushes → one slot per push, never recomputed.
		- push: append `min(val, mins[-1])` — either the new value or the old minimum.
		- pop: pop both stacks, so `mins[-1]` still describes the remaining values.
		- the `inf` seed is a sentinel: `min(val, inf)` = `val` on the first push, no empty check.
		- paired-values variant: push `(val, running_min)` tuples into ONE stack.
		- bug trap: popping `mins` only when `val == mins[-1]` drifts out of step once duplicates appear.
	- Trace — one min per stack slot, `inf` is the seed:
		```text
		push 5 → stack [5]       mins [inf, 5]
		push 3 → stack [5,3]     mins [inf, 5, 3]
		push 7 → stack [5,3,7]   mins [inf, 5, 3, 3]
		getMin → mins[-1] = 3 ✅
		pop    → stack [5,3]     mins [inf, 5, 3]
		pop    → stack [5]       mins [inf, 5]
		top    → 5 ✅            getMin → 5
		```

- ***Basic Calculator***
	- Solves: evaluate `+` `-` `(` `)` with the right precedence, no `eval` (LC 224)
	- Problem: given a valid expression of non-negative integers, `+`, `-`, `(`, `)` and spaces, return its integer value.
	- Sample: `"-2+(3-(4-5))"` → `2` ✅.
	- Code:
		```python
		    def calculate(s):
		        stack = []                     # per "(": the outer result, then its sign
		        res = 0                        # value of the group being read
		        sign = 1                       # +1 or -1, applies to the next number
		        num = 0

		        for ch in s + "+":             # sentinel: flush the last number
		            if ch.isdigit():
		                num = num * 10 + int(ch)
		            elif ch == "+" or ch == "-":
		                res += sign * num      # commit the pending number
		                num = 0
		                sign = 1 if ch == "+" else -1
		            elif ch == "(":
		                stack.append(res)      # checkpoint: outer result
		                stack.append(sign)     # checkpoint: sign in front of "("
		                res, sign = 0, 1       # the inner group starts empty and positive
		            elif ch == ")":
		                res += sign * num      # commit the group's last number
		                num = 0
		                res *= stack.pop()     # the saved sign scales the whole group
		                res += stack.pop()     # then add it to the outer result
		        return res
		```
	- Why: a `-` before `(` scales the WHOLE group, so the outer result and that sign must survive until it closes.
	- How:
		- one pass, three pieces of state: `res` (group total), `sign` (+1 / -1), `num` (digits building up).
		- a `+` / `-` commits `sign * num`, then sets the sign for the next number.
		- a `(` pushes TWO values — `res`, then `sign` — and resets both for the inner group.
		- a `)` commits the last number, then pops in reverse: the sign, then the outer result.
		- the appended `"+"` sentinel commits the final number, so no branch after the loop.
		- same shape, no parentheses: Basic Calculator II keeps one `last` term so `*` and `/` can re-scale it.
	- Trace — the two checkpoints as the stack fills and unwinds:
		```text
		ch '-'  → sign −1
		ch '2'  → num 2
		ch '+'  → res −2                       stack []
		ch '('  → push −2, then 1              stack [−2, 1]        res 0, sign +1
		ch '3', '-' → res 3, sign −1
		ch '('  → push 3, then −1              stack [−2, 1, 3, −1]
		ch '4', '-', '5' → res 4, num 5
		ch ')'  → 4 + (−5) = −1 → ×(−1) = 1 → +3 = 4                stack [−2, 1]
		ch ')'  → ×1 = 4 → +(−2) = 2                                stack []
		sentinel '+' → res stays 2 ✅
		```

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Nesting match | see `(`? push it; see `)`? pop the last open | what counts as "open" | paren matching |
| Parallel stack | need a running min? mirror it and pop in lockstep | what the twin stack stores | LC 155 |
| Checkpoint stack | see `(`? save outer result + sign, reset the group | how many values one frame saves | LC 224 |
| Sentinel flush | last value never committed? append a trigger char | the sentinel symbol | LC 224 |
| No-paren evaluator | see `*` or `/`? re-scale one `last` term | which term the operator rewrites | LC 227 |

- Invariants that never change:
	- LIFO — the last pushed is the first read
	- every push has exactly one pop, taken in reverse order
	- a parallel stack moves in lockstep with the main one
	- a checkpoint restores exactly what it saved; `)` never skips a frame
