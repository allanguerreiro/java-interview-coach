# Spring

Areas drawn from the Spring Professional certification, applied to Spring Boot 4. Questions are original.

### SPR-01 (concept)
Q: Why is constructor injection preferred?
Expected: required dependencies explicit, final fields, testable without a container; cycles surface early.

### SPR-02 (concept)
Q: A singleton bean has a mutable field. What can happen?
Expected: one instance shared by all requests, race conditions; keep beans stateless; prototype or request scope and their pitfalls.

### SPR-03 (concept)
Q: How does Spring Boot auto-configuration decide what to create, and how do you override it?
Expected: conditions on classpath, beans and properties; user beans make it back off; condition evaluation report; exclusions.

### SPR-04 (concept)
Q: A method annotated `@Transactional` is called from another method of the same class and no transaction starts. Why?
Expected: proxy-based AOP; self-invocation skips the proxy; move to another bean or use TransactionTemplate.

### SPR-05 (concept)
Q: Which exceptions roll a Spring transaction back by default?
Expected: unchecked exceptions and errors; checked ones commit unless rollbackFor says otherwise; swallowing the exception also commits.

### SPR-06 (concept)
Q: Compare REQUIRED and REQUIRES_NEW, with a use case and a risk.
Expected: join vs suspend and open another; audit record that survives rollback; extra connection, pool exhaustion, lock waits.

### SPR-07 (design)
Q: Two users update the same record and one change is lost. What are your options?
Expected: optimistic locking with a version and retry or conflict response; pessimistic lock; isolation levels and their cost.

### SPR-08 (design)
Q: An endpoint issues hundreds of queries. Diagnose and fix it with JPA.
Expected: N+1 from lazy associations; SQL logs or tracing; fetch join, entity graph, batch size or projection; pagination limits with collection fetch.

### SPR-09 (concept)
Q: What changes when you enable virtual threads in a Spring Boot application?
Expected: `spring.threads.virtual.enabled`; request handling and task execution on virtual threads; connection pool becomes the limit; watch ThreadLocal use and pinning on Java 21.

### SPR-10 (design)
Q: How would you secure a stateless REST API?
Expected: security filter chain; token validation as a resource server; authorization by endpoint and object; CSRF reasoning; short-lived tokens and secrets handling.

### SPR-11 (design)
Q: What is your test strategy for a Spring service backed by a database?
Expected: plain unit tests first; slices such as web and data tests; Testcontainers with the real database; few full context tests.

### SPR-12 (code)
Q: Write a POST endpoint for payments that is safe to retry.
Expected: idempotency key from the client; unique constraint; stored response returned on repeat; transaction boundary; concurrent duplicates and payload mismatch handled.
