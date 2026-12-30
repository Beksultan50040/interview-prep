# JVM, memory and GC

This page follows the life of an object: where it lives, how the JVM knows it is garbage, how it is cleaned up, and what goes wrong in production.

- **To relearn the topic,** read sections 1 to 7 in order. Try each question before you open its answer.
- **Before an interview,** read only the interview answers and [the review section](#review-before-the-interview).

GC behavior is an implementation choice, not part of the JVM specification. This page describes HotSpot, the JVM in OpenJDK and Oracle JDK.

## 1. Stack and heap

**Why there are two places.** A running program has two kinds of data:

- Data for one method call, such as parameters and local variables. It is useless once the method returns.
- Data that may outlive the call, such as an `Order` that you create and return. Nobody knows in advance when it stops being needed.

**How it works.** Each thread has its own **stack**. Every method call adds a *frame* with its local variables, and returning removes the frame, so no GC is needed. Objects live on the **heap**, which all threads share. Because nobody knows when an object stops being needed, the GC has to find out.

```java
Order create() {
    int qty = 2;
    Order order = new Order(qty);
    return order;
}
```

Just before `create()` returns:

```text
STACK (this thread)     HEAP (shared)
create():  qty = 2
           order ─────► Order { qty = 2 }
```

The variable `order` is not the object. It holds a **reference**, which works like an address written on a piece of paper. When `create()` returns, its frame disappears, but the object stays on the heap and the caller now has its address.

### Passing objects to methods

Java always passes a **copy of the value**. For an object, that value is the reference, so the method gets a photocopy of the address:

```java
void main() {
    Order a = new Order(1);
    change(a);
    System.out.println(a.qty);   // 5
}

void change(Order x) {
    x.qty = 5;
    x = new Order(9);
}
```

```text
after x.qty = 5
  change():  x ──┐
  main():    a ──┴──► Order { qty = 5 }

after x = new Order(9)
  change():  x ─────► Order { qty = 9 }
  main():    a ─────► Order { qty = 5 }
```

To read code like this, look for a dot before the `=`:

- `x.qty = 5` has a dot. It goes to the address and changes the **object**, so the caller sees it.
- `x = new Order(9)` has no dot. It writes a new address into the **variable** `x`, so the caller sees nothing.

A variable does not remember where it used to point. For `x.qty`, use the last address written into `x`.

!!! quote "Say it in an interview"
    Each thread has its own stack, with a frame per method call that holds local variables. Objects live on the shared heap, and variables hold references to them. Java is always pass-by-value: for objects, it copies the reference. So a method can modify the caller's object, but it cannot make the caller's variable point to a different one.

??? question "What does the code with swap() print?"
    ```java
    void main() {
        Order a = new Order(1);
        Order b = new Order(2);
        swap(a, b);
        System.out.println(a.qty + " " + b.qty);
    }

    void swap(Order x, Order y) {
        Order temp = x;
        x = y;
        y = temp;
        x.qty = 100;
    }
    ```

    ??? success "Answer"
        `1 100`. The method swaps only its own copies, `x` and `y`. After the swap, `x` points to the second object, so `x.qty = 100` changes the object that `b` points to.

??? question "What does the code with update() print?"
    ```java
    void main() {
        Order a = new Order(1);
        Order b = new Order(2);
        update(a, b);
        System.out.println(a.qty + " " + b.qty);
    }

    void update(Order x, Order y) {
        x = y;
        x.qty = 50;
        y = new Order(7);
        y.qty = 8;
    }
    ```

    ??? success "Answer"
        `1 50`. After `x = y`, `x` has no connection to `a` any more, so the 50 goes to `b`'s object. The 8 goes to a new object that the caller never sees.

## 2. How the GC knows an object is garbage

**The problem.** The GC cannot know whether you will *use* an object again. It can only check whether your code could still *reach* it.

**How it works.** The GC starts from places that are in use for sure, called **GC roots**. The main ones are local variables in running methods and static fields. It follows every reference from there, then the references inside those objects, and so on. Whatever it reaches is alive. Everything else is garbage.

```java
static List<Order> cache = new ArrayList<>();

void handle() {
    Order a = new Order(1);
    Order b = new Order(2);
    cache.add(b);
}
```

After `handle()` returns:

```text
GC root: static cache ──► ArrayList ──► Order 2   alive
                                        Order 1   garbage
```

If nobody ever removes order 2 from `cache`, it stays in memory forever. **That is a memory leak in Java:** an object that is still reachable but no longer needed.

!!! quote "Say it in an interview"
    The GC starts from roots, such as thread stacks and static fields, and follows references. Objects it cannot reach can be collected, though not necessarily right away. A leak is an object that is still reachable but no longer needed.

??? question "Two objects point to each other, but nothing else points to them. Can the GC collect them?"
    Yes. No GC root can reach them, and that is the only thing that matters. With reference counting, each object would keep a count of 1 and never be freed, which is one reason why Java does not rely on it.

??? question "Java has a GC, so how can it leak memory?"
    The GC frees only what is unreachable. A static map, a listener that is never removed, or a `ThreadLocal` value left in a pooled thread keeps objects reachable after you stop needing them.

## 3. Young and old generations

**The problem.** Following every reference in a big heap is slow, so the GC should not do it for the whole heap every time.

**The idea.** Most objects die quickly. The DTOs and strings of a request are garbage milliseconds later, while a cache or a Spring bean lives for hours. So the heap is split by age:

```mermaid
flowchart LR
    N([new object]) --> E
    subgraph young [Young generation]
        E[Eden] -->|survives| S[Survivor]
    end
    S -->|survives several times| O[Old generation]
```

- **Young collection:** happens often and is usually fast. The GC copies the few live objects out of eden, and then all of eden is free again. It does no work for each dead object, so **the cost depends on what survives, not on how much garbage there is.**
- **Old generation:** holds objects that survived several young collections. It is collected less often, and that costs more because many objects there are alive.

!!! quote "Say it in an interview"
    Most objects die young, so the JVM collects the young generation often and cheaply by copying out the survivors. Objects that keep surviving are promoted to the old generation, which is collected less often because it is more expensive.

??? question "Requests normally take 50 ms. Today an external API is slow, so each request holds its data for 30 seconds. What happens in the heap?"
    The objects survive several young collections and are promoted to old, although they are really short-lived. Old fills with objects that soon become garbage, so expensive old collections run more often and requests get slower. If the GC cannot free enough, the end is an `OutOfMemoryError`.

    The fix is usually not a GC setting. Put a timeout on the external call and limit how many requests wait at once.

## 4. Collectors and pauses

**Why there are several.** The GC moves objects, so their addresses change while your code uses them. The simplest safe way is to pause all application threads, called **stop-the-world**. Users feel that pause as a slow request.

A GC can also do most of its work **concurrently**, while your code runs. Pauses get shorter, but the GC takes CPU time from the application. Each collector makes a different trade between **short pauses** and **throughput**, the total work done:

| Collector | Choose it when | Notes |
|---|---|---|
| Serial | Very small app or one CPU | One GC thread, stop-the-world |
| Parallel | Total work matters and long pauses are fine, such as batch jobs | Several GC threads, stop-the-world |
| G1 | You want a balance, such as a typical web service | The usual default. Aims for a pause goal that you can set |
| ZGC | Short pauses matter most | Pauses under 1 ms at any heap size, at the cost of some throughput |
| Shenandoah | Short pauses matter most | Concurrent compaction. Not included in every JDK build |

!!! note "Version facts"
    - G1 has been the default on server machines since Java 9. On very small machines, such as a one-CPU container, the JVM could still pick Serial. Since Java 27, G1 is the default everywhere.
    - ZGC has a generational mode since Java 21. It is the default ZGC mode since Java 23 and the only one since Java 24.

### How G1 works

If old is one big block, cleaning it means processing all of it in one long pause. G1 cuts the heap into many regions of equal size instead. Each region has a role, and the role can change:

```text
[E][O][ ][S][O][E][ ][O][O][E][ ][O]
E = eden   S = survivor   O = old   [ ] = free
```

1. **Young collection (pause).** G1 copies live objects out of the eden and survivor regions, and those regions become free.
2. **Marking (mostly concurrent).** When old gets full enough, G1 finds what is still alive while your code runs, and learns how much garbage each old region holds.
3. **Mixed collections (pauses).** G1 cleans the young regions plus some old ones, starting with those that have the most garbage. That is where the name *Garbage-First* comes from.

**The pause goal.** `-XX:MaxGCPauseMillis` is 200 ms by default. G1 remembers what earlier collections cost and sizes the work in each pause to fit. It is a goal, not a guarantee.

**When it goes wrong.** If the application fills memory faster than G1 can free it, G1 falls back to a **full GC**, one long pause for the whole heap. Full GCs in a G1 log are a warning sign.

!!! quote "Say it in an interview"
    G1 divides the heap into regions, so it can clean part of the heap in each pause. It marks live objects mostly concurrently, then collects the regions with the most garbage first, choosing how many based on the pause goal. I start with it as the default and measure. If pauses still break our latency target after I have checked allocation, I consider ZGC. For batch jobs, Parallel can be better.

??? question "Which collector for a payment API that must answer within 100 ms, and for a nightly job over 50 million rows?"
    - **API:** start with G1 and a pause goal well below 100 ms, for example 50 ms, because 100 ms is the budget for the whole request. If G1 cannot meet it, try ZGC.
    - **Nightly job:** Parallel, because total work matters and nobody waits for a single pause.

??? question "Almost every old region is 90% live. Why is that hard for G1?"
    The cost depends on what survives. G1 must copy a lot of live data to free only 10% of each region, so it pays much and gains little.

??? question "Why not set the pause goal to 5 ms?"
    G1 can then do only a little work in each pause. It collects more often, throughput drops, and it may fall behind the application, which ends in a full GC.

## 5. GC settings in a Spring Boot service

Most teams barely tune the GC. They set the heap size, watch a few metrics, and change GC settings only when the numbers show a problem.

**1. Set the heap size.** By default, the JVM uses about 25% of the available memory for the heap, which is low for a container that runs only your service. JVM options do not go in `application.yml`. A common place is an environment variable in the Dockerfile or the Kubernetes config:

```yaml
env:
  - name: JAVA_TOOL_OPTIONS
    value: "-XX:MaxRAMPercentage=70 -Xlog:gc*"
```

70 is a starting point, not a rule. The rest is for non-heap memory (see [section 7](#7-running-out-of-memory)).

**2. Measure.** Spring Boot Actuator with Micrometer gives you these metrics without extra code:

- `jvm.gc.pause`: how long the pauses are and how often they happen
- `jvm.memory.used`: whether old keeps growing even after collections

**3. Fix the code first.** Many GC problems come from the application: loading 100,000 rows at once instead of paging, a cache without a limit, or a missing timeout.

**4. Then change one GC setting at a time.** Test under realistic load and compare. The usual candidates are more heap, a different `MaxGCPauseMillis`, or ZGC with `-XX:+UseZGC`.

!!! quote "Say it in an interview"
    I set the heap size, then check pause times and memory after GC, and look for allocation problems in the code. I change a GC setting only when measurements show a need, one at a time.

??? question "After a release, your slowest requests go from 80 ms to 400 ms. How do you find out if the GC is to blame?"
    Check whether the pauses happen at the same moments as the slow requests, and whether they were shorter before the release. If they do not match, look elsewhere, such as the database, external calls or locks. If they match, check how fast the heap fills and how much memory is left after each GC. The next section shows how to read that.

## 6. Finding the cause of a GC problem

Look at the memory that is left **after** each GC. In `155M->3M(256M)`, that is the `3M`:

```mermaid
flowchart TD
    A[Memory after each GC] -->|drops back, but GC runs very often| B[Too many new objects]
    A -->|keeps rising| C[Possible leak]
    A -->|stable, but close to the maximum| D[Heap may be too small]
    B --> E[JFR: who creates them?]
    C --> F[Heap dump: who holds them?]
    D --> G[Load less data or add heap]
```

The two examples below are real output from small programs on Java 21 with a 256 MB heap, shortened.

### Example 1: too many new objects

A new release builds a 1,000-line CSV with `+=` instead of `StringBuilder`.

**The log.** At almost 50 reports per second, the old version had 2 collections in 20 seconds and the new one had 58:

```text
[20.092s] GC(55) Pause Young (Normal) 155M->3M(256M) 0.983ms
[20.443s] GC(56) Pause Young (Normal) 155M->3M(256M) 1.165ms
```

About 150 MB fills up every 0.35 seconds. Memory drops back to 3 MB each time, so it is not a leak.

**Record with Java Flight Recorder (JFR).** It is built into the JDK and light enough for production:

```bash
jcmd <pid> JFR.start duration=60s settings=profile filename=app.jfr
```

**Open the file in JDK Mission Control** and look at allocation by stack trace. Skip the JDK frames and find the first line of your own code. Here, one line made 99.7% of the allocations:

```text
Object type: byte[]
  java.lang.StringConcatHelper...            JDK code, skip it
  AllocDemo$ReportService.concat() line 11   your code
```

```java
csv += row(i) + "\n";   // copies the whole text every time
```

**Fix it** with `StringBuilder`, then compare the log again.

### Example 2: a leak

```java
static final Map<String, Order> cache = new HashMap<>();

Order find(String id) {
    return cache.computeIfAbsent(id, Order::new);   // nothing is ever removed
}
```

**The log.** Look at the number after the arrow:

```text
[ 2.999s] GC(4)  Pause Young (Normal) 120M->29M(256M)
[ 7.887s] GC(8)  Pause Young (Normal) 209M->77M(256M)
[12.714s] GC(12) Pause Young (Normal) 227M->128M(256M)
[21.889s] GC(35) Pause Young (Concurrent Start) 241M->219M(256M)
[26.617s] GC(62) Pause Full (G1 Compaction Pause) 255M->255M(256M)
java.lang.OutOfMemoryError: Java heap space
```

Each GC frees less, and in the end even a full GC frees nothing.

**Take a heap dump,** a file with every object in the heap:

```bash
jcmd <pid> GC.heap_dump /tmp/app.hprof
```

`-XX:+HeapDumpOnOutOfMemoryError` writes one automatically when the heap runs out.

**Open it in Eclipse MAT** and ask two questions:

- *What keeps the most memory alive?* Use the dominator tree. Here, one `HashMap` with 75,150 entries held 156 of 158 MB.
- *Who holds it?* Use "Path to GC Roots":

```text
Order → HashMap.Node → HashMap → static field OrderService.cache
```

This is section 2 in practice: the GC cannot free the orders, because a static field still leads to them.

**Fix it** by giving the cache a maximum size and an expiry time.

!!! warning "Heap dumps in production"
    A heap dump pauses the application, can be as large as the heap, and can contain customer data. Store and share it carefully.

### Tools

- **JFR with JDK Mission Control** and **heap dump with Eclipse MAT** are still the standard tools (checked in December 2026).
- **Continuous profilers,** such as Datadog Profiler or Grafana Pyroscope, record all the time. You can compare before and after a release without connecting to a server. They help with *who creates objects*. For *who holds objects* you still need a heap dump.
- **async-profiler** draws flame graphs of CPU use and allocations.

!!! quote "Say it in an interview"
    If memory drops back after GC but fills quickly, I record with JFR to find who creates the objects. If memory after GC keeps rising, I take a heap dump and use MAT to find who holds them. More heap only delays a leak.

??? question "Why does giving a leaking application more heap not help?"
    The reachable objects keep growing, so the error only comes later. Until then, collections get more expensive, because there are more live objects.

## 7. Running out of memory

The heap is only one part of the memory that the process uses. `-Xmx` limits **only the heap**:

```text
Container limit
┌──────────────────────┬────────────────────────┐
│ HEAP (-Xmx)          │ metaspace              │
│ your objects         │ thread stacks          │
│                      │ compiled code          │
│                      │ direct buffers, GC data│
└──────────────────────┴────────────────────────┘
```

So two different things can go wrong:

| | The JVM runs out | The container runs out |
|---|---|---|
| Who notices | The JVM | Linux |
| What you see | `OutOfMemoryError` in the logs, with the area that ran out | The process is killed at once, with nothing in the Java logs. Kubernetes shows `OOMKilled`, exit code 137 |
| First step | Read the message | Compare the total memory of the container with the heap |

The message tells you which area ran out:

| Error | What ran out | Usual cause |
|---|---|---|
| `OutOfMemoryError: Java heap space` | Heap | A leak, too much data loaded at once, or a heap that is too small |
| `OutOfMemoryError: Metaspace` | Memory for class metadata | Too many classes generated, or classes never unloaded |
| `OutOfMemoryError: unable to create native thread` | Threads that the OS allows | Creating threads without a limit |
| `StackOverflowError` | The stack of one thread | Infinite or very deep recursion |

!!! quote "Say it in an interview"
    First I check whether the JVM threw an OutOfMemoryError or the container was killed. An error tells me which area ran out. If the container was killed, the whole process used too much, so I compare heap plus non-heap memory with the limit.

??? question "A container has a 2 GB limit and runs with `-Xmx2g`. It gets `OOMKilled` with no Java error, and the heap was at 1.5 GB. What happened, and what do you change?"
    The heap plus about 0.5 GB of non-heap memory reached the limit, so Linux killed the process. `-Xmx2g` left no room for anything except the heap.

    Make the heap smaller than the container, for example `-XX:MaxRAMPercentage=70`. If the application really needs more heap, raise the container limit instead.

    If it still happens, something outside the heap may be growing, such as the number of threads. Start the JVM with `-XX:NativeMemoryTracking=summary` and run `jcmd <pid> VM.native_memory` to see most of the JVM's own memory by area.

## Review before the interview

### Memory areas

| Area | Scope | Holds |
|---|---|---|
| Heap | Shared | Objects and arrays, in young and old |
| Java stack | Per thread | One frame per call: locals and operand stack |
| PC register, native stack | Per thread | Execution position, native calls |
| Metaspace | Shared, native memory | Class metadata. It replaced PermGen in Java 8 |
| Code cache, direct buffers | Native memory | JIT-compiled code, NIO buffers |

### Flags and commands

| Option or command | Use |
|---|---|
| `-Xms`, `-Xmx` | Initial and maximum heap size |
| `-XX:MaxRAMPercentage` | Maximum heap as a share of the available memory |
| `-Xss` | Stack size per thread |
| `-XX:+UseG1GC`, `-XX:+UseZGC`, `-XX:+UseParallelGC` | Choose a collector |
| `-XX:MaxGCPauseMillis` | Pause goal for G1 |
| `-Xlog:gc*` | Detailed GC log |
| `-XX:+HeapDumpOnOutOfMemoryError` | Heap dump when the heap runs out |
| `jcmd <pid> GC.heap_dump <file>` | Heap dump now |
| `jcmd <pid> JFR.start` | Start a JFR recording |
| `jcmd <pid> Thread.print` | Thread dump |

### Traps

!!! warning "Wrong statements you may hear"
    - "Java cannot leak because it has a GC." References you forgot keep objects alive.
    - "Java passes objects by reference." It passes a copy of the reference.
    - "The GC deletes unreachable objects immediately." They become eligible and are freed at some later collection.
    - "Every GC does all its work while the application is stopped." G1 and ZGC do much of it concurrently, but still have short pauses.
    - "More heap is always better." It can hide a leak, make full GCs longer, and get the container killed.
    - "Only the heap matters." Threads, metaspace and direct buffers can kill a container too.
    - "Objects always live on the heap." This is the right model, but the JIT compiler can remove an allocation completely when the object never leaves the method (escape analysis).

### How the JVM runs your code

- **JDK, JRE, JVM:** the JDK is the development kit (compiler, tools, runtime). The JVM executes bytecode. JRE is the traditional name for the runtime part.
- **Pipeline:** `javac` turns source code into bytecode in `.class` files. The JVM loads, links and initializes classes on demand, interprets the bytecode, and compiles hot code to machine code (JIT).
- **JIT:** starts in the interpreter, then uses the C1 and C2 compilers. Code gets faster as it warms up, so use JMH for benchmarks.
- **Class loading:** the bootstrap, platform and application class loaders ask their parent first. A class loader that stays reachable keeps all its classes in metaspace, a typical leak in application servers.
- **Java Memory Model:** defines when one thread sees the writes of another. See [Concurrency](concurrency.md).

??? question "What are strong, soft, weak and phantom references for?"
    | Type | Effect on the GC | Use |
    |---|---|---|
    | Strong | A normal reference. The object is never collected while it is reachable this way | Everything by default |
    | Soft | Cleared when the JVM needs memory, always before an `OutOfMemoryError` | Memory-sensitive caches, although a cache with a size limit is easier to predict |
    | Weak | Does not keep the object alive | Extra data about an object that should disappear with it, such as `WeakHashMap` keys |
    | Phantom | Never gives you the object. Tells you that it is gone | Cleanup of native resources, usually through `Cleaner` |

??? question "What is a safepoint, and why does it matter for pauses?"
    A point where a thread's state is fully known to the JVM, so it can safely stop there. For a stop-the-world pause, all application threads must first reach a safepoint. If one thread takes long to get there, everybody waits, and the pause is longer than the GC work itself.

## Sources

- [Available collectors](https://docs.oracle.com/en/java/javase/25/gctuning/available-collectors.html) and [G1](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html) in Oracle's GC tuning guide
- [JEP 248](https://openjdk.org/jeps/248) and [JEP 523](https://openjdk.org/jeps/523): G1 as the default collector
- [JEP 439](https://openjdk.org/jeps/439), [JEP 474](https://openjdk.org/jeps/474) and [JEP 490](https://openjdk.org/jeps/490): generational ZGC
- [HotSpot glossary](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html): GC roots and safepoints
