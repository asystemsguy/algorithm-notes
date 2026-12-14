- Tier: advanced

- ***What changed from the dense nested loop***
	- The problem changed:
		- the triple loop visits every (i, p, j) cell whether or not anything survives
		- on LC 311 most factors are zero, so most of that work multiplies nothing
		- the input is sparse by construction — the sparsity is the whole premise
	- The solution changed:
		- first the zero test moves inward: `a[i][p] == 0` skips B's entire p-th row
		- then the mask moves earlier still — A's rows become (col, value) pairs, built once
		- the middle loop walks those stored pairs, so cost tracks nnz(A), not k
		- the dense triple stays as the reference; only the inner iteration shrinks
	- One-line delta: **a dense loop pays for every cell; a sparse pass pays only for the surviving factors.**

- Matrix problems reduce to row and column scans plus index arithmetic.

- ***Sparse Matrix Multiplication***
	- Solves: multiply two mostly-zero matrices without paying for the zeros (LC 311)
	- Problem: given two sparse integer matrices A of size m×k and B of size k×n, return their product AB.
	- Sample: `a = [[1,0,3],[0,1,2]]`, `b = [[0,1],[1,3],[0,0]]` → `[[0,1],[1,3]]` ✅.
	- Code:
		```python
		def multiply(a, b):
		    m, k, n = len(a), len(b), len(b[0])
		    c = [[0] * n for _ in range(m)]       # m×n, zero-filled
		    for i in range(m):
		        for p in range(k):
		            if a[i][p] == 0:              # zero factor → whole row of b is wasted
		                continue
		            for j in range(n):
		                if b[p][j] == 0:          # zero on the b side → nothing to add
		                    continue
		                c[i][j] += a[i][p] * b[p][j]
		    return c
		```
	- Why: a zero factor contributes nothing, so a dense loop wastes work multiplying zeros.
	- How: state = the triple (i, p, j) — A's row, the shared index, B's column.
		- move rule: hold `a[i][p]` fixed while j walks B's p-th row
		- p is a column of A and a row of B at the same time
		- prune: test both factors for zero before multiplying
		- cost: O(m·k·n) dense → about O(nnz(A)·n) when A is sparse
	- Trace — key steps, one line per surviving multiply:
		```text
		i 0 · a[0] = [1, 0, 3]
		  p 0 · a = 1 ≠ 0 → j 0 b[0][0] = 0 skip · j 1 b[0][1] = 1 → c[0][1] += 1
		  p 1 · a = 0 → all of b[1] skipped
		  p 2 · a = 3 ≠ 0 → j 0 b[2][0] = 0 skip · j 1 b[2][1] = 0 skip → c[0] = [0, 1]
		i 1 · a[1] = [0, 1, 2]
		  p 0 · a = 0 → skipped
		  p 1 · a = 1 ≠ 0 → j 0 b[1][0] = 1 → c[1][0] += 1 · j 1 b[1][1] = 3 → c[1][1] += 3
		  p 2 · a = 2 ≠ 0 → both b[2] entries 0 → nothing → c[1] = [1, 3]
		→ [[0, 1], [1, 3]] ✅
		```

- ***Row Compression***
	- Solves: the same product, with the zeros removed before the loop even starts (LC 311)
	- Problem: given the same two sparse matrices, return AB while storing only the non-zeros of A.
	- Sample: the same `a` and `b` → `[[0,1],[1,3]]` ✅.
	- Code:
		```python
		def multiply(a, b):
		    m, k, n = len(a), len(b), len(b[0])
		    rows = []
		    for i in range(m):
		        non_zero = [(p, a[i][p]) for p in range(k) if a[i][p] != 0]
		        rows.append(non_zero)                # a row of (col, value) pairs
		    c = [[0] * n for _ in range(m)]
		    for i in range(m):
		        for p, val in rows[i]:               # only the non-zeros
		            for j in range(n):
		                if b[p][j] != 0:
		                    c[i][j] += val * b[p][j]
		    return c
		```
	- Why: compress once, then every inner loop is already zero-free on the A side.
	- How: A becomes a list of sparse rows; `p` now comes from the stored pair, not from a range.
		- the b-side zero test still earns its keep when both sides are sparse
		- build the pairs with a comprehension → later loops never see the zeros
		- same three loops, smaller middle one → the cost tracks non-zero count, not k
	- Trace — the same arithmetic, fewer steps:
		```text
		rows[0] = [(0, 1), (2, 3)]        rows[1] = [(1, 1), (2, 2)]
		i 0 · (p 0, val 1) → b[0] = [0, 1] → c[0][1] += 1
		    · (p 2, val 3) → b[2] = [0, 0] → nothing → c[0] = [0, 1]
		i 1 · (p 1, val 1) → b[1] = [1, 3] → c[1][0] += 1, c[1][1] += 3
		    · (p 2, val 2) → b[2] = [0, 0] → nothing → c[1] = [1, 3]
		→ [[0, 1], [1, 3]] ✅
		```

- ***Index Arithmetic***
	- Solves: converting between a grid cell and a position, and between a grid and its shapes
	- `pos = i * cols + j` ↔ `i, j = pos // cols, pos % cols`
	- transpose: `t[j][i] = a[i][j]` → an m×n grid becomes n×m
	- product shape: (m×k)·(k×n) → m×n — the inner dimensions must agree
	- row-major scan = outer loop over i, inner loop over j
	- a row is a contiguous slice → any row/column scan is O(m·n), never more

- ***When to reach for matrix patterns***
	- "multiply / transpose / rotate a grid"
	- one side is mostly zeros, or both are
	- the inner dimension is the loop you can prune or compress
	- the output is another grid → size m×n first, then fill it
	- the grid is really a graph (islands, flood fill) → [[Graph]]

- ***Gotchas***
	- `[[0] * n] * m` aliases ONE row → every row is the same list
		- use `[[0] * n for _ in range(m)]`
	- inner dimensions must match: `len(a[0]) == len(b)`, never `len(a) == len(b)`
	- empty matrix → `b[0]` throws → guard `if not a or not b` first
	- compressed rows read as `b[j][p]` instead of `b[p][j]` → a transposed product
	- no zero test on the dense path → O(m·k·n) even for sparse input
	- the result is m×n → never m×k

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Triple loop product | hold one factor, walk the other's row | loop order i, p, j | LC 311 |
| Zero-skip product | test both factors; a zero multiplies nothing | which factor you test | LC 311 |
| Row compression | store col-value pairs once, loop the pairs | stored pair vs a range | LC 311 |
| Transpose / rotate | write `a[i][j]` into `t[j][i]` | index direction | transpose, rotate |
| Flatten / unflatten | pos gives row by div and col by mod | `cols` is the modulus | index conversion |

- Invariants that never change:
	- the result is m×n, zero-filled before any add
	- the shared index p is a column of A and a row of B at once
	- a zero factor is never multiplied — it is skipped
	- row = pos // cols, col = pos % cols
