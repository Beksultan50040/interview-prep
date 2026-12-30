# Question bank

Add every question you meet, from interviews or practice, with your own short answer. Mark how well you know it.

Legend: strong, medium, weak.

## Java core

| Question | Short answer | Level |
|---|---|---|
| How does `HashMap` handle collisions? | Bucket list, treeified at 8 entries when the table is at least 64 | strong |
| What does `volatile` guarantee? | Visibility and ordering, not atomicity | strong |
| Difference between G1 and ZGC? | G1 balances throughput and pauses; ZGC targets sub-millisecond pauses on large heaps | medium |
| What is the difference between the JDK and the JVM? | The JDK is the dev kit (compiler, tools, runtime); the JVM executes bytecode and manages runtime resources | weak |
| What is the difference between heap and stack? | Heap: shared, holds objects, GC-managed. Stack: per thread, holds frames with locals and references; frames dropped on return | weak |
| How does the JVM decide which objects can be collected? | Reachability from GC roots (thread stacks, statics, native refs); unreachable objects are eligible, not collected immediately | weak |
| Why can a Java application have a memory leak? | Objects stay reachable (static cache, listeners, long-lived holders) but are no longer needed, so GC cannot reclaim them | weak |
| Young GC vs old-generation collection? | Young: frequent, cheap when most objects die young; old: holds survivors, costs more as live data grows | weak |
| Why can a container run out of memory below `-Xmx`? | `-Xmx` limits only the heap; Metaspace, thread stacks, code cache and direct buffers add native memory | weak |
| How do you investigate continuously growing memory? | Memory after GC keeps rising: take a heap dump, find what holds the objects (MAT, path to GC roots), fix and verify under load | weak |
| Is Java pass-by-value or pass-by-reference? | Always by value; for objects the reference is copied, so a method can change the object but not the caller's variable | weak |
| Can the GC collect two objects that only point to each other? | Yes, no GC root can reach them | medium |
| What happens in the heap when requests suddenly take 30 seconds? | Short-lived objects get promoted, old fills up, old collections run more often; add a timeout and limit waiting requests | medium |
| How does G1 try to meet its pause goal? | Splits the heap into regions and sizes the work per pause from the cost of earlier collections; a goal, not a guarantee | weak |
| Which collector for a low-latency API and for a batch job? | API: G1 with a goal well below the latency budget, then ZGC. Batch: Parallel for throughput | medium |
| How do you set up GC for a Spring Boot service in a container? | Set `MaxRAMPercentage`, watch `jvm.gc.pause` and memory after GC, fix allocation first, change one setting at a time | weak |
| How do you find out if the GC causes slow requests? | Compare pauses with slow requests over time, before and after the release; then check fill rate and memory after GC | medium |
| JFR or heap dump? | JFR shows who creates objects; a heap dump shows who holds them | weak |

## Spring and data

| Question | Short answer | Level |
|---|---|---|
| Why does `@Transactional` fail on self-invocation? | The call bypasses the proxy | strong |
| How do you fix the N+1 problem? | `JOIN FETCH`, entity graphs, batch fetch, DTO projections | strong |

## Architecture

| Question | Short answer | Level |
|---|---|---|
| What is the outbox pattern? | Write the event in the same DB transaction, publish it asynchronously | medium |

## Add new questions here

| Question | Short answer | Level |
|---|---|---|
| | | |
