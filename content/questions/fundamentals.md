# Fundamentals

Areas: data structures, concurrency and design principles. Questions are original.

### FUN-01 (concept)
Q: How does HashMap work, and what happens with many collisions?
Expected: array of bins indexed by hash; resize by load factor; long bins become trees (8 entries, table of at least 64); not thread-safe.

### FUN-02 (concept)
Q: ArrayList or LinkedList? Justify with cost and memory.
Expected: ArrayList: O(1) index, amortised O(1) append, good locality; LinkedList: O(n) index, per-node overhead; ArrayDeque for queues.

### FUN-03 (concept)
Q: What does volatile guarantee, and what does it not?
Expected: visibility and ordering (happens-before); no atomicity for compound actions such as `count++`; use atomics or locks.

### FUN-04 (concept)
Q: When would you use ReentrantLock instead of synchronized?
Expected: tryLock, timeout, interruptible acquisition, fairness, several conditions; unlock in finally; synchronized is simpler when none is needed.

### FUN-05 (design)
Q: Two transfers between accounts deadlock. Explain why and fix it.
Expected: opposite lock order; consistent global ordering or tryLock with backoff; diagnose with a thread dump; database deadlocks and retry.

### FUN-06 (concept)
Q: How do you compose asynchronous calls with CompletableFuture without surprises?
Expected: thenCompose vs thenApply vs thenCombine; pass an explicit executor for blocking work; handle errors and timeouts; avoid join inside the pipeline.

### FUN-07 (design)
Q: How do you size a thread pool, and what should happen when it is full?
Expected: CPU-bound near core count, I/O-bound by wait ratio and downstream limits; bounded queue; rejection or backpressure; unbounded queues hide overload.

### FUN-08 (concept)
Q: Pick two SOLID principles and show where ignoring them hurt, and where applying them too hard would.
Expected: concrete violation and fix; cost of needless abstraction; judgement over rule.

### FUN-09 (concept)
Q: Why favour composition over inheritance, and when is inheritance right?
Expected: fragile base class, tight coupling; delegation and strategy; inheritance for a true subtype that honours the contract (Liskov).

### FUN-10 (code)
Q: Implement a thread-safe rate limiter allowing N calls per second per client.
Expected: states the algorithm (token bucket or window); per-key atomic update (ConcurrentHashMap compute or locks); monotonic clock; eviction of idle keys; distributed case mentioned.

### FUN-11 (code)
Q: Implement an LRU cache with O(1) get and put.
Expected: hash map plus doubly linked list, or LinkedHashMap with access order and removeEldestEntry; thread safety discussed, since get mutates order.

### FUN-12 (code)
Q: Return the k most frequent words in a large list.
Expected: count with a map; min-heap of size k, O(n log k); tie order defined; memory limits and streaming alternatives.
