- Tier: advanced

- ***What changed from a hashmap alone***
	- The problem changed:
		- the question is no longer "what is the value", it is "which entry leaves next"
		- a hashmap answers lookup in O(1) but keeps no order, so it cannot name that entry
		- the policy is named in the prompt: least recently used, least frequent, oldest
		- every operation must stay O(1), so no sort and no scan to find the victim
	- The solution changed:
		- one structure becomes two: the map for address, a list or bucket for order
		- the map stores the NODE, not the value, so both sides edit the same object
		- a read or a write now does pointer surgery AND a dict update in the same step
		- sentinels at both ends remove the empty-list and single-node cases
	- One-line delta: **the map gives the O(1) address, the list gives the order, and one key lives in both.**

- ***Data Structure Design***
	- Solves: `get` / `put` / `insert` at a target cost by pairing two structures
	- No single structure covers every operation at O(1):
		- hashmap → O(1) key lookup, but no order → cannot name the least recent entry
		- doubly linked list → O(1) splice anywhere, but O(n) search by key
		- pair them → the map gives the address, the list gives the order
	- The recipe:
		- list the operations and the cost each one must hit
		- pick one structure per job, then link them
		- store NODES in the map, not values → both sides edit the same object
		- every operation must update both structures
	- Cost: O(1) per operation, O(capacity) space

- ***LRU Cache***
	- Solves: fixed-capacity cache that evicts the least recently used entry, with O(1) get and put (LC 146)
	- Problem: given a capacity, design `get(key)` → value or -1, and `put(key, value)` with LRU eviction.
	- Sample: capacity 2 → `put(1,1)`, `put(2,2)`, `get(1)` → 1, `put(3,3)` evicts 2, `get(2)` → -1 ✅.
	- Code — the list node:
		```python
		class Node:
		    def __init__(self, key, val):
		        self.key = key          # kept so eviction can delete the map entry
		        self.val = val
		        self.prev = None
		        self.next = None
		```
	- Code — the cache:
		```python
		class LRUCache:
		    def __init__(self, capacity):
		        self.cap = capacity
		        self.map = {}                   # key → node
		        self.head = Node(0, 0)          # sentinel, most recent side
		        self.tail = Node(0, 0)          # sentinel, least recent side
		        self.head.next = self.tail
		        self.tail.prev = self.head

		    def _remove(self, node):
		        node.prev.next = node.next
		        node.next.prev = node.prev

		    def _add_front(self, node):
		        node.next = self.head.next
		        node.prev = self.head
		        self.head.next.prev = node
		        self.head.next = node

		    def get(self, key):
		        if key not in self.map:
		            return -1
		        node = self.map[key]
		        self._remove(node)
		        self._add_front(node)           # a read counts as a use
		        return node.val

		    def put(self, key, value):
		        if key in self.map:
		            node = self.map[key]
		            node.val = value
		            self._remove(node)
		            self._add_front(node)
		            return
		        if len(self.map) == self.cap:
		            lru = self.tail.prev            # the node before the tail sentinel
		            self._remove(lru)
		            del self.map[lru.key]           # needs the key on the node
		        node = Node(key, value)
		        self.map[key] = node
		        self._add_front(node)
		```
	- Why: the map finds a key in O(1) but has no order; the list has order and O(1) splice but no lookup.
	- How:
		- `map`: key → node, so a lookup hands back the exact list node
		- `list`: doubly linked with a sentinel at each end → no null checks on unlink or insert
		- `head.next` = most recent, `tail.prev` = least recent
		- `get` hit → unlink, re-add at the front, return the value
		- `get` miss → -1, and the order does not change
		- `put` existing key → overwrite the value and move it to the front
		- `put` new key when full → evict `tail.prev`, delete its map entry, then insert at the front
		- the node carries its key → eviction removes the map entry without scanning
		- every step is pointer surgery or one dict op → O(1)
	- Trace:
		```text
		op                 list (front = most recent)   map
		start              []                           {}
		put(1,1)           [1]                          {1}
		put(2,2)           [2, 1]                       {1, 2}
		get(1) → 1         [1, 2]                       {1, 2}    ← 1 used
		put(3,3) evict 2   [3, 1]                       {1, 3}
		get(2) → -1        [3, 1]                       {1, 3}   ✅ miss, order unchanged
		```

- ***When to reach for a design question***
	- "Implement a cache / stack / map with operations in O(1)"
	- The prompt names a policy: least recently used, least frequently used, time-based
	- One operation needs lookup and another needs ORDER → two structures
	- "Evict / expire / roll back the oldest" → list, deque, or heap beside the map
	- One structure already gives the lookup, a second only adds the policy
	- Say the complexity per operation out loud before coding → the pairing follows

- ***Gotchas***
	- Map stores the VALUE instead of the node
		- the list node cannot be found again → `get` degrades to O(n)
	- Node does not store its key
		- eviction has to scan the map backwards to find which key to delete
	- Evicting `head.next` instead of `tail.prev`
		- that throws out the NEWEST entry, the opposite of LRU
	- A miss moves or inserts anything
		- order drifts away from real use → evicts the wrong entry later
	- No sentinels
		- unlink and insert need empty-list and single-node special cases → bugs
	- Insert before delete when full
		- at capacity 1 the node just added is the one evicted
	- Replacing the map entry with a fresh node (`map[key] = Node(...)`)
		- the old node stays linked → ghost entries the map can no longer reach

- ***Quick Reference Table***

| Pattern | Easy to recollect | Key knob | Classics |
| --- | --- | --- | --- |
| Map + node list | map holds the node, the list holds the order | which end is newest | LC 146 |
| Sentinels | dummy head and tail, so splice needs no null checks | prev and next links | LC 146 |
| Map + freq buckets | key → node, node → its frequency list | the min-freq pointer | LC 460 |
| Array + index map | swap with the last, then fix that one index | value → index | LC 380 |
| Map + running min | a second stack of the minimum so far | the min at each depth | LC 155 |
| Map + sorted log | append (time, value), binary search on read | the query time | LC 981 |

- Invariants that never change:
	- one node per key, present in both the map and the list
	- every node carries its own key
	- both structures change inside the same operation
	- most recent sits at the head end, the eviction victim at the tail end
	- a hit refreshes recency, a miss never does
