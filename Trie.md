- Tier: advanced

- ***What changed from a hashmap of strings***
	- The problem changed:
		- a hashmap answers "is this exact string stored?" and says nothing about what lies between
		- the queries want the in-between: which words start with `app`, and how many
		- hashing the whole string throws the prefix away → every prefix query scans all keys
		- shared prefixes are re-hashed per word: `app` lives inside app, apple, apply
	- The solution changed:
		- drop the whole-string key — the key is now ONE character per edge
		- a word stops being an entry and becomes a PATH from the root → shared prefixes share nodes
		- lookup stops being hash-and-compare and becomes a walk, O(len(word)) not O(#words)
		- one flag per node: a node is only a prefix, `end` is what makes it a word
		- one counter per node turns "how many words start here?" into a single read
	- One-line delta: **store the prefix, not the string — a hash probe becomes a walk, and each prefix owns a subtree.**

- ***The One Template***
	- Every pattern in this note uses the same skeleton
	- A node is always: `children` map + `end` flag
		- `children` → char → next node
		- `end` → a complete word stops here
	- Insert → walk the word, create missing nodes
	- Search → walk the word, check the flag at the end
	- Problem: given a word list, insert every word, then return whether a queried word is stored exactly.
	- Sample: insert `cat` and `car`, then search `cat` → True, search `ca` → False ✅.
	- Code:
		```python
		class TrieNode:
		    def __init__(self):
		        self.children = {}     # char -> TrieNode
		        self.end = False       # a word ends here
		
		def insert(root, word):
		    node = root
		    for ch in word:            # walk and create
		        if ch not in node.children:
		            node.children[ch] = TrieNode()
		        node = node.children[ch]
		    node.end = True             # flag on the LAST node
		
		def search(root, word):
		    node = root
		    for ch in word:             # walk only
		        if ch not in node.children:
		            return False
		        node = node.children[ch]
		    return node.end             # the flag decides
		```
	- Why: shared prefixes are stored once, so one walk down the characters is enough to locate a word.
	- How:
		- `insert` creates any missing child and sets `end` on the last node.
		- `search` follows the same edges and returns `node.end`.
		- a missing edge means the word was never inserted.
	- Trace — insert `cat` and `car`:
		```text
		root
		└─ c
		   └─ a
		      ├─ t (end) ✅ "cat"
		      └─ r (end) ✅ "car"
		search "ca" → c → a → end flag False → False
		```
	- startsWith → same walk → True iff the walk completes
	- Cost: insert / search / prefix walk = O(len(word))
		- never depends on how many words are stored
	- The knobs per pattern:
		- search → walk the word → return `node.end`
		- startsWith → walk the word → return True, skip the flag
		- prefix count → + `count` per node → walk, read the counter
		- autocomplete → walk to the prefix node → DFS below it
		- wildcard → '.' branches over ALL children → backtracking
		- word search II → trie of the word list prunes the board DFS

- ***Prefix Count***
	- Solves: how many stored words start with the given prefix?
	- AlgoMonster's lesson: many insertions, then prefix count queries
	- Problem: given many inserted words, return how many stored words start with a queried prefix.
	- Sample: insert `app`, `apple`, `apply`, then `count_prefix("app")` → 3 ✅.
	- Code:
		```python
		class TrieNode:
		    def __init__(self):
		        self.children = {}
		        self.end = False
		        self.count = 0          # words passing through
		
		def insert(root, word):
		    node = root
		    for ch in word:
		        if ch not in node.children:
		            node.children[ch] = TrieNode()
		        node = node.children[ch]
		        node.count += 1          # bump every node on the path
		
		def count_prefix(root, prefix):
		    node = root
		    for ch in prefix:
		        if ch not in node.children:
		            return 0
		        node = node.children[ch]
		    return node.count            # already aggregated
		```
	- Why: each node already stores how many words pass through it, so a prefix query is a single walk.
	- How:
		- one addition to the node: a `count` at every level.
		- insert bumps the counter of EACH node it passes.
		- a query walks to the prefix node and just reads it.
	- Trace — insert [app, apple, apply], query "app":
		```text
		insert app    → a=1, ap=1, app=1
		insert apple  → a=2, ap=2, app=2, appl=1, apple=1
		insert apply  → a=3, ap=3, app=3, appl=2, apply=1
		
		root
		└─ a (3)
		   └─ p (3)
		      └─ p (3)   ← query "app" stops here → 3 ✅
		         └─ l (2)
		            ├─ e (1, end)
		            └─ y (1, end)
		```
	- Query is O(len(prefix)) → no DFS, no scan over the words
	- Variant: exact-match count → second counter on the last node only (LC 1804)

- ***Autocomplete***
	- Solves: which stored words begin with the typed prefix?
	- Problem: given stored words and a typed prefix, return every stored word that begins with that prefix.
	- Sample: stored `hi`, `hello`, `bojack`, prefix `h` → `hi`, `hello` ✅.
	- Code:
		```python
		def collect(node, path, out):
		    if node.end:
		        out.append("".join(path))   # a word ends here
		    for ch, child in node.children.items():
		        path.append(ch)             # extend the prefix
		        collect(child, path, out)
		        path.pop()                  # backtrack
		    return out
		
		def autocomplete(root, prefix):
		    node = root
		    for ch in prefix:                # walk to the prefix node
		        if ch not in node.children:
		            return []
		        node = node.children[ch]
		    return collect(node, list(prefix), [])
		```
	- Why: the walk lands exactly on the subtree that holds every word with that prefix.
	- How: two standard steps:
		- walk to the node of the prefix → O(len(prefix)).
		- DFS below it, collect every `end` flag (see [[Depth First Search]]).
		- push a char before each child and pop it after.
	- Trace — stored [hi, hello, bojack], prefix "h":
		```text
		walk root → h
		root
		├─ h
		│  ├─ i (end) ✅ "hi"
		│  └─ e → l → l → o (end) ✅ "hello"
		└─ b → o → j → a → c → k   ← outside "h", never visited
		output [hi, hello] ✅
		```
	- Cost: O(len(prefix) + size of the subtree below it)
	- Variant: strokes until the word is unique (AlgoMonster's version)
		- words arrive one at a time → insert, THEN count against the words inserted so far
		- count `ends_below` per node → keep typing until it hits 1
		- the word is a prefix of a longer one → type the whole word
		- e.g. [hi, hello, bojack, hills, hill] → 1 + 2 + 1 + 3 + 4 = 11 strokes
			- hi → 1 (alone in the dictionary at insert time); hello → 2 (`he`); bojack → 1 (`b`)
			- hills → 3 (`hil`, no `hill` yet); hill → 4 (prefix of hills → type it in full)

- ***Wildcard Search***
	- Solves: dictionary lookup where '.' matches any single letter (LC 211)
	- Problem: given a trie of words, return whether a pattern matches a stored word, where '.' matches any single letter.
	- Sample: stored `bad`, `dad`, pattern `".ad"` → True ✅.
	- Code:
		```python
		def match(node, word, i):
		    if i == len(word):
		        return node.end             # full walk → flag decides
		    ch = word[i]
		    if ch == '.':
		        return any(match(child, word, i + 1)
		            for child in node.children.values())
		    if ch not in node.children:
		        return False                 # dead branch
		    return match(node.children[ch], word, i + 1)
		```
	- Why: '.' can follow many edges, so the regular walk becomes a small backtracking search.
	- How:
		- normal char → the usual single-child walk.
		- '.' → branch over ALL children at that level → a small backtracking search (see [[Backtracking]]).
		- end of pattern → return `node.end`.
	- Trace — stored [bad, dad], query ".ad":
		```text
		'.' at depth 0 → try children b and d
		├─ b → a → d → end ✅ True
		└─ d → a → d → end ✅ also matches, never tried
		```
	- All-dots query → worst case O(26^d), d = len(word)
		- bounded alphabet → acceptable in interviews
	- Insert never changes → wildcards only exist on the query side

- ***Word Search II***
	- Solves: which dictionary words can be traced in a letter grid (LC 212)
	- Problem: given a letter grid and a word list, return every word that can be traced through adjacent cells.
	- Sample: board `aab / aaa`, words `[bb, aa, abaa]` → `[aa, abaa]` ✅.
	- Code:
		```python
		def find_words(board, words):
		    root = TrieNode()
		    for w in words:
		        insert(root, w)              # template insert
		    board = [list(row) for row in board]   # rows arrive as strings
		    res = []
		    R, C = len(board), len(board[0])
		
		    def dfs(r, c, parent, path):
		        if r < 0 or r >= R or c < 0 or c >= C:
		            return
		        ch = board[r][c]
		        if ch == '#' or ch not in parent.children:
		            return                   # prefix of no word → prune
		        node = parent.children[ch]
		        path.append(ch)
		        if node.end:
		            res.append("".join(path))
		            node.end = False          # report each word once
		        board[r][c] = '#'             # visited
		        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
		            dfs(r + dr, c + dc, node, path)
		        board[r][c] = ch              # backtrack the mark
		        path.pop()
		
		    for r in range(R):
		        for c in range(C):
		            dfs(r, c, root, [])
		    return res
		```
	- Why: one trie of the word list lets the board DFS follow prefixes, so a cell that matches no prefix is pruned at once.
	- How:
		- the trick: build the trie OF THE WORD LIST, then DFS the board.
		- at each cell, only step where some word's prefix goes → prune.
		- without the trie: one DFS per word → TLE.
		- mark found words → the same word via different paths must not repeat.
	- Trace — key steps per start cell, board [aab / aaa], words [bb, aa, abaa]:
		```text
		board          words: bb, aa, abaa
		a a b
		a a a
		
		start (0,2) b → needs another b → only one b on the board → prune ✗ (bb not found)
		start (0,0) a → (0,1) a → end ✅ → aa, flag off
		start (0,1) a → (0,2) b → (1,2) a → (1,1) a → end ✅ → abaa
		every other start re-walks aa → flag already off → no duplicate ✅
		```
	- Output [aa, abaa] → matches the source: bb impossible, one b only
	- Cost: O(m×n × 3^L), L = longest word → pruning kills most paths

- ***When to reach for a trie***
	- Many words + repeated prefix queries → beats a hash set of strings
	- "autocomplete / typeahead" → walk + DFS below
	- "count words with this prefix" → per-node counter
	- Dictionary matching on a grid → trie prunes the board DFS
	- Shared-prefix storage → common prefixes stored once
	- One exact-word lookup only → a hash set is simpler
		- trie wins only when prefixes matter

- ***Gotchas***
	- search vs startsWith differ ONLY in the end-of-word flag
		- same walk → the last line decides: `node.end` vs True
	- Set the flag on the LAST node of insert, not last+1
		- one node too far → a stray empty node, search breaks
		- e.g. insert "car" → flag on the r node, nothing after
	- A flagged node can still have children
		- a word that is also a prefix → car inside card
		- collecting below must NOT stop at the first flag
	- Deletion is fiddly → rarely asked
		- turn the flag off, keep shared prefixes intact
		- prune a node only if: no children AND no flag
	- Word Search II: unmark the cell after the DFS → classic backtracking slip
	- Wildcard: '.' over an empty children map → False, not an error

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Insert + search | walk the chars, create as you go; read the end flag | children map + end flag | LC 208 |
| Prefix count | bump every node on insert; read the counter on query | per-node count | LC 1804 |
| Autocomplete | walk to the prefix node, then DFS below it | what you collect below | LC 642, LC 1268 |
| Wildcard | '.' branches over every child at that level | query-side branching | LC 211 |
| Word search II | trie of the words prunes the board DFS | cell marking and unmark | LC 212 |

- Invariants that never change:
	- a node is always `children` + `end` (extra counters optional)
	- insert always walks and creates, flag only on the last node
	- every query is a root walk → O(len(word)), never O(#words)
	- wildcards and grids only change the WALK, never the node
