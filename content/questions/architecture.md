# Architecture and design

Areas drawn from cloud architecture certifications, provider-neutral. Questions are original.

### ARC-01 (design)
Q: When would you keep a monolith instead of splitting into services?
Expected: team size and domain clarity; modular monolith; costs of distribution; criteria that would justify a split.

### ARC-02 (concept)
Q: What trade-off does CAP describe, and what does it leave out?
Expected: under a partition choose consistency or availability; latency versus consistency otherwise (PACELC); choice per operation with an example.

### ARC-03 (design)
Q: You must save to a database and publish an event reliably. How?
Expected: dual write problem; transactional outbox with relay or change data capture; at-least-once delivery, idempotent consumer.

### ARC-04 (design)
Q: An order spans payment, stock and shipping services. How do you keep it consistent?
Expected: saga with compensations; orchestration vs choreography; no isolation, so intermediate states; timeouts and idempotency.

### ARC-05 (design)
Q: A dependency slows down and your service collapses. What do you change?
Expected: timeouts; limited retries with backoff and jitter; circuit breaker; bulkheads; fallback or load shedding.

### ARC-06 (design)
Q: Where would you cache, and how do you handle invalidation?
Expected: cache-aside or write-through; TTL and explicit eviction; stampede protection; what staleness the business accepts.

### ARC-07 (concept)
Q: What ordering and delivery guarantees does a partitioned log such as Kafka give?
Expected: order within a partition only; key chooses the partition; consumer groups and rebalancing; at-least-once by default, duplicates handled; exactly-once limited in scope.

### ARC-08 (design)
Q: How would you know a distributed system is unhealthy before users tell you?
Expected: metrics, logs, traces with correlation; SLOs and error budgets; alerts on symptoms.

### ARC-09 (design)
Q: The database is the bottleneck. Walk through your options in order.
Expected: measure; queries and indexes; pooling; caching; read replicas and lag; partitioning or sharding and its costs.

### ARC-10 (design)
Q: How do you evolve a public API or event schema without breaking consumers?
Expected: additive changes; tolerant reader; versioning; contract tests; deprecation window.

### ARC-11 (design)
Q: Design a URL shortener for 100 million new links a month.
Expected: asks requirements; estimates (about 40 writes per second on average, reads higher); key generation; storage and cache; redirect type; abuse and expiry.

### ARC-12 (design)
Q: Design payment processing that never charges twice.
Expected: asks requirements; idempotency end to end; state machine; ledger or audit; provider timeouts and reconciliation; security of card data.
