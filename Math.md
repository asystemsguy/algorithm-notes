- Tier: advanced

- ***What changed from trial division***
	- The problem changed:
		- trial division answers "is x prime" for one number, then throws the work away
		- the question is now a whole RANGE: count or list every prime below n
		- re-deriving each number from scratch costs O(n√n) — fatal once n reaches 10^7
		- "n-th prime" is the same range question with one index read at the end
	- The solution changed:
		- no division at all — one boolean per number, and the index IS the number
		- each prime strikes its multiples from p², so every composite dies once, by its smallest factor
		- the outer loop stops at √n: a bigger p has no unmarked multiple left
		- the answer becomes `sum(is_prime)`, not the last surviving divisor probe
	- One-line delta: **trial division re-proves each number; the sieve disposes of every composite once and answers for all.**

- ***The One Idea***
	- Solves: "count primes", "n-th prime", "is it prime" — small number-theory primitives that ride along inside bigger problems
	- Two tools cover almost every interview case:
		- sieve → every prime up to a bound at once, O(n log log n)
		- trial division by known primes up to √n → one number, cheap
	- Pick by the question:
		- "count / list all primes below n" → sieve
		- "n-th prime" → sieve if n is large, trial division if n is small
		- "is x prime", once → trial division
	- Facts the code leans on:
		- 1 is not prime; 2 is the only even prime
		- every composite ≤ n has a factor ≤ √n
		- mark multiples from p² — anything smaller already had a smaller prime factor

- ***Sieve of Eratosthenes***
	- Solves: count or list every prime below n (LC 204)
	- Problem: given an integer `n`, return how many primes are strictly less than `n`.
	- Sample: `n = 10` → `4` (2, 3, 5, 7) ✅.
	- Code:
		```python
		def count_primes(n):
		    if n < 2:
		        return 0
		    is_prime = [True] * n              # index = the number, array ends at n - 1
		    is_prime[0] = is_prime[1] = False
		    p = 2
		    while p * p < n:                   # only primes up to √n can mark anything
		        if is_prime[p]:
		            for multiple in range(p * p, n, p):
		                is_prime[multiple] = False
		        p += 1
		    return sum(is_prime)
		```
	- Why: each prime strikes all of its multiples in one sweep, so every composite dies by its smallest prime factor.
	- How:
		- one boolean per number; `True` means "still a candidate"
		- `0` and `1` are seeded `False` — neither is prime
		- array size `n` keeps the count strict: primes below n, index `n` never exists
		- outer loop stops once `p * p >= n` — a bigger p has no unmarked multiple left
		- inner loop starts at `p * p`, not `2 * p`; `2p, 3p, …` were marked earlier
		- the answer is the count of survivors → `sum` of the booleans
	- Trace — `n = 10`, indices 0…9:
		```text
		index    0 1 2 3 4 5 6 7 8 9
		start    F F T T T T T T T T
		p = 2    mark 4, 6, 8      → F F T T F T F T F T
		p = 3    p² = 9 < 10 → mark 9 → F F T T F T F T F F
		p = 4    p² = 16 ≥ 10 → stop
		primes   2 3 5 7 → 4 ✅
		```

- ***Nth Prime / Prime Generation***
	- Solves: return the n-th prime, or build the first n primes (AlgoMonster "N-th prime")
	- Problem: given an integer `n`, return the `n`-th prime number, counting from 2 as the 1st.
	- Sample: `n = 5` → `11` ✅ — and `n = 3` → `5`, both from AlgoMonster.
	- Code — incremental trial division:
		```python
		def nth_prime(n):
		    primes = []
		    candidate = 2
		    while len(primes) < n:
		        is_prime = True
		        for p in primes:
		            if p * p > candidate:      # past √candidate → nothing can divide it
		                break
		            if candidate % p == 0:
		                is_prime = False
		                break
		        if is_prime:
		            primes.append(candidate)
		        candidate += 1
		    return primes[-1]
		```
	- Why: the primes found so far are exactly the divisors worth testing, and only up to √candidate.
	- How:
		- `primes` doubles as the answer list and the divisor pool
		- test only primes ≤ √candidate → `break` as soon as `p * p > candidate`
		- composite → skip; prime → append
		- stop the moment `len(primes) == n`, then return `primes[-1]`
		- the n-th prime sits at `primes[n - 1]` — 1-indexed, so never `primes[n]`
	- Sieve route when n is large:
		- build the same boolean array once, up to a bound
		- read off the primes, then index `primes[n - 1]`
		- bound from the constraint (AlgoMonster: answer < 100000) or from n(ln n + ln ln n)
		- one sieve + one index beats re-testing every candidate
	- Trace — `n = 5`, each candidate against the pool:
		```text
		cand 2   pool []                          → prime → [2]
		cand 3   2² = 4 > 3 → break               → prime → [2, 3]
		cand 4   4 % 2 == 0                       → composite
		cand 5   2 no, 3² = 9 > 5 → break         → prime → [2, 3, 5]
		cand 6   6 % 2 == 0                       → composite
		cand 7   2 no, 3² > 7 → break             → prime → [2, 3, 5, 7]
		cand 8   8 % 2 == 0                       → composite
		cand 9   9 % 3 == 0                       → composite
		cand 10  10 % 2 == 0                      → composite
		cand 11  2 no, 3 no, 5² = 25 > 11 → break → prime → [2, 3, 5, 7, 11]
		pool size 5 → return 11 ✅
		```

- ***When to reach for these***
	- "Count the primes below n" → sieve, then `sum`
	- "Return the n-th prime" → generate, or sieve + index
	- "Is this number prime" → trial division to √n
	- "How many prime factors" / "split into primes" → the same sieve array, different reduction
	- Inputs up to ~10^7 → sieve; single huge numbers → test them one at a time
	- Primes often hide inside other problems (prime pair sums, ugly numbers, divisor counts)

- ***Gotchas***
	- Array sized `n` for LC 204 (primes BELOW n) vs `n + 1` when you need primes ≤ n
		- the off-by-one flips the count whenever n itself is prime
	- `p * p < n` is only safe while the array stops at `n - 1`
		- with an `n + 1` array the guard must become `p * p <= n`
	- Forgetting to seed `is_prime[0] = is_prime[1] = False` → 0 and 1 counted as primes
	- Starting the inner loop at `2 * p` → correct, but repeated work on every prime
	- Trial division testing every `i` up to √n instead of the known primes → still correct, slower
	- Trial division without the `p * p > candidate` break → tests primes above √candidate for nothing
	- 1-indexed output: `primes[n - 1]`, not `primes[n]`
	- Memory: 10^8 booleans as a Python list is ~800 MB → use a `bytearray`, or cap the bound

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Sieve | flag every number, strike multiples from p² | bound: `n` vs `n + 1` | LC 204 |
| Prime generation | test each candidate against the pool so far | stop: pool size vs a bound | n-th prime |
| Trial division | divide by primes only, stop at √x | divisor pool vs every integer | is-prime check |
| Factor reduction | reuse the sieve flags, reduce instead of count | the reduction step | prime factors |

- Invariants that never change:
	- 1 is not prime; 2 is the only even prime
	- a composite ≤ n always has a factor ≤ √n
	- sieve marking starts at p², never at 2p
	- each composite is struck first by its smallest prime factor
	- the n-th prime is 1-indexed in the result
