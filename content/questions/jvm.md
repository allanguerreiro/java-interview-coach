# Language and JVM

Areas drawn from the Oracle Java 21 and 25 exams. Questions are original.

### JVM-01 (concept)
Q: How do virtual threads differ from platform threads, and when would you not use them?
Expected: scheduled by the JVM on carrier threads; cheap, one per task, no pooling; help blocking I/O, not CPU-bound work; limit scarce resources explicitly (semaphore, connection pool).

### JVM-02 (concept)
Q: What is virtual thread pinning, and what changed between Java 21 and later releases?
Expected: a pinned virtual thread keeps its carrier while blocked; in 21, blocking inside synchronized pinned; Java 24 removed that case; native/foreign frames still pin; detect with JFR.

### JVM-03 (concept)
Q: Explain heap, thread stacks and metaspace, and the failure each one produces when exhausted.
Expected: objects in heap, frames per thread, class metadata in native metaspace; OutOfMemoryError for heap or metaspace, StackOverflowError for deep recursion; young and old generations.

### JVM-04 (design)
Q: A service has latency spikes you suspect are GC. How do you investigate and choose a collector?
Expected: confirm with GC logs or JFR; check allocation rate and heap size first; G1 default, ZGC for very low pauses, Parallel for throughput; change one thing and measure.

### JVM-05 (design)
Q: Memory grows until the service is killed. How do you find the leak?
Expected: tell heap from native/container memory; heap dumps and dominator analysis; usual causes: unbounded caches, static collections, listeners, ThreadLocal, class loaders; fix and verify under load.

### JVM-06 (concept)
Q: State the equals/hashCode contract and a bug that breaking it causes.
Expected: equal objects have equal hash codes; consistency; mutable fields used as keys lose entries in HashMap/HashSet; records generate both from components.

### JVM-07 (concept)
Q: What do records, sealed types and pattern matching for switch give you together?
Expected: closed hierarchy of data types; exhaustive switch checked by the compiler; record deconstruction; a new subtype surfaces as a compile error where there is no default.

### JVM-08 (concept)
Q: What is type erasure, and how do you choose between `? extends T` and `? super T`?
Expected: generic types mostly absent at runtime; no `new T()` or `instanceof List<String>`; producer extends, consumer super, with an example.

### JVM-09 (concept)
Q: When do parallel streams help, and what can go wrong?
Expected: large, CPU-bound, splittable, stateless work; they share the common ForkJoinPool; blocking calls or shared mutable state cause harm; measure before adopting.

### JVM-10 (concept)
Q: Which changes between Java 21 and 25 would you actually use, and which are still preview?
Expected: scoped values final; synchronized no longer pinning; compact object headers as an opt-in product feature; flexible constructor bodies; stream gatherers; structured concurrency still preview in 25.

### JVM-11 (code)
Q: Write an immutable `Order` with an id and a list of items that callers cannot change.
Expected: record or final class; `List.copyOf` in the constructor; no setters; items themselves immutable; note that `List.copyOf` rejects nulls.

### JVM-12 (concept)
Q: How do you decide between checked and unchecked exceptions, and what does try-with-resources add?
Expected: checked for recoverable conditions the caller must handle; unchecked for programming errors; keep the cause when wrapping; resources closed in reverse order; suppressed exceptions.
