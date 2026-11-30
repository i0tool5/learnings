# Garbage collector
Go uses [tracing](https://en.wikipedia.org/wiki/Tracing_garbage_collection), non-generational, concurrent, tri-color mark and sweep (non-moving), incremental garbage collector. Since Go 1.26, the marking phase of this collector is implemented by the [Green Tea GC](#green-tea-gc). What this means will be described in more detail below.
- **non-generational**. The generational hypothesis suggests that short-lived objects, such as temporary variables, are most often cleaned up. Thus, the generational garbage collector focuses on newly allocated objects. However, as mentioned earlier, compiler optimizations allow Go to allocate objects on the stack with a known lifetime. This means that there will be fewer objects on the heap that will be collected by the garbage collector. In turn, this means that a generational garbage collector is not needed in Go. So Go uses a non-generational garbage collector.
- **concurrent** means concurrent 😁, meaning the GC runs concurrently with the mutator and busines logic. Therefore, Go uses a non-generational concurrent garbage collector.
- **Mark and sweep** is a type of garbage collector and **tri-color** is the algorithm used to implement it. This type of garbage collector has two phases - mark and sweep , which means mark and clean. During the first phase, it walks through the memory on the heap and marks objects that can be removed. During the second phase, the marked areas of memory are cleared.
- **non-moving** means that GC isn't move the live objects to a new part of memory. This technique is opposite to *mark and sweep*, where unused objects are marked to be cleared and can be reused. 

> **Note**: GC has its own pool of goroutines, that run concurrently with business logic goroutines

In Go, this is implemented like this:
1. *Sweep Termination*. All goroutines reach the safe point of garbage collection through a process called **[stop the world](#gc-stop-the-world)**. This temporarily stops the execution of the entire program and turns on the [write barrier](#write-barrier) to maintain the integrity of the data on the heap and goroutines stack (which is also on the heap). After that, all memory blocks marked as garbage (white) are sent to Scavenger. The approach with write barrier provides parallelism by allowing goroutines and GC to run at the same time. When all GC goroutines activate the barrier, the Go runtime “starts the world” and forces the workers to do the garbage collection work.

2. Marking is carried out by the tri-color algorithm. When marking starts, all objects are white except for the gray root objects. Roots are the object from which all other heap objects are taken and are created as part of program execution. The garbage collector starts marking by looking at stacks, global variables, and heap pointers to understand what is being used. When scanning a stack, the worker stops the goroutine and marks all found objects in gray, moving down from the roots. It then resumes the goroutine.

3. The gray objects are then queued to turn black, which means they are still in use. Once all gray objects turn black, the picker will stop the world again and clean up any white nodes that are no longer needed. The program can now continue running until it needs to clear the extra memory again.
This process is started again when the program allocates additional memory proportional to the memory used. This is defined by the `GOGC` environment variable, which is set to 100 by default. The Go source code describes it like this:

> If GOGC = 100 and we use 4M, we will be GC again when we get to 8M (this mark is tracked in the next_gc variable). This allows you to keep the cost of garbage collection in a linear proportion to the cost of allocation. The GOGC setting simply changes the linear constant (as well as the amount of extra memory used).

The current stage of the garbage collector is stored in the global variable ***gcphase***.

## GC Stop The World

*Stop The World* (STW) is a technique, that helps keep memory consistent, but increases latency of the entire program. Until the Go 1.5 the STW was the only one opportunity for the Go GC, but in Go 1.5 it was changed. Since version 1.5, a concurrent model has been added in addition to STW. The algorithm of actions became as follows: 
- goroutine stop time (STW phase) has been reduced to 10 milliseconds per GC iteration (50 milliseconds total).
- if STW does not meet the allotted 10 milliseconds, then the GC switches to concurrent mode, running simultaneously with the rest of the program for the remaining 40 milliseconds.

### Write barrier

GC is able to collect garbage step by step, in small pieces, which means incremental GC. For incremental GC, you need guarantees that if you add or remove links between objects during painting, the graphs will remain correctly colored. This is where write barrier comes into play.

**Write Barrier** is a piece of code that is executed while working with memory. It is needed to support invariants that guarantee the correct step-by-step execution of the algorithm.

Go uses combination of **Dijkstra insertion** and **Yuasa deletion** write barrier.
- *insertion* in the name means that the trigger for its call is the creation of a connection between objects
- *deletion* in the name means that the trigger for the call is the removal of a connection between objects

The first type of barrier consistently support this invariant: black objects only point to gray or other black objects, and white objects do not. The second one gives the following invariant: any white object pointed to by a black object must have a reachable path to a gray object.

## Sweep

Sweep is running in the background, releasing the memory. marked white. But this process may not be complete in time. Therefore, it should be noted that a part of the sweeping is laid of the memory allocation process. When process needs more memory, it calls memory allocation system, but before allocation new memory, it must make shure that there are no old unnecessary objects in memory. 

## Green Tea GC

**Green Tea GC** is a rework of the *marking phase* of the garbage collector. It shipped as an experiment in Go 1.25 and became the default in Go 1.26. This is not a new algorithm; what has changed is simply *how* the marking process traverses memory.

![Green Tea GC — scan pages, not objects](./img/greenteagc.svg)

### The problem

Classic tri-color marking is a pointer-graph flood: it walks the heap object by object, jumping around memory with no regard for where objects actually live. The Go team calls this a "microarchitectural disaster" — it is hostile to modern CPUs:
- on average 85% of GC time is spent in the core loop of this graph flood;
- over 35% of scan-loop cycles are stalled waiting for main memory (a fetch from main memory can be up to 100x slower than a cache hit);
- the unpredictable access pattern prevents the use of vector (SIMD) hardware;
- the problem grows with core counts and on NUMA systems.

### The idea: scan pages, not objects

The Go heap is organized in 8 KiB pages (spans), and each page holds objects of the same size (small-object pages cover sizes up to 512 bytes; larger objects keep the old algorithm). Green Tea turns marking upside down:
- the work list tracks **pages**, not individual objects;
- each object has two metadata bits in its page: gray (queued for scanning) and black (already scanned);
- when marking finds a pointer, it sets the gray bit and puts the page on the queue (a page is enqueued only once at a time);
- on dequeue, the scanner scans all newly grayed objects of that page.

The queue is **FIFO**, and that is deliberate. While a page waits in the queue, more objects on it get marked gray, so when it is finally scanned, the scanner touches more live objects at once, in memory order — amortizing scan costs and improving cache locality. *"Sometimes laziness is a virtue."* A page may re-enter the work list several times per mark phase; the difference between the gray and black bits tells the scanner what is left to do.

Implementation details:
- work is distributed via per-span work-stealing queues, modeled after the scheduler's runqueues, to avoid contention on a global list (FIFO ordering showed the highest scan density among the orderings that were tried);
- a page with a single accumulated object is a special case (a "representative" object) so it can be scanned cheaply — in tree-like workloads (e.g. bleve-index) up to half of page scans may touch only one object;
- Go 1.26 adds SIMD acceleration on newer x86 CPUs (AVX-512 with the GFNI instruction `VGF2P8AFFINEQB`, AMD Zen 4 / Intel Ice Lake and newer): the whole page's metadata fits into two 512-bit registers, worth roughly another 10% of GC CPU reduction.

### Results

- 10–40% less GC CPU overhead in benchmarks (~10% is the most common result), and the improvement grows with core count; L1/L2 cache misses are roughly halved;
- up to 10–50% on GC-heavy microbenchmarks; tile38 saw a 35% GC overhead reduction;
- for an application spending 10% of its CPU in the GC, this translates to roughly 1–4% less total CPU;
- a lock-contention bug affected Green Tea in Go 1.25 on very large heaps (a user with a ~90–125 GiB live heap saw ~12% per-cycle GC CPU vs ~7% baseline, plus p99 latency regressions); the fix was too invasive to backport and landed only in Go 1.26 — one more reason to test on 1.26 rather than 1.25.

### Status

- Go 1.25: opt-in experiment, enabled at build time with `GOEXPERIMENT=greenteagc` (no vector code);
- Go 1.26: Green Tea is the default; the old collector can be restored with `GOEXPERIMENT=nogreenteagc`;
- the opt-out is expected to be removed in Go 1.27.

Green Tea is production-ready and is used internally at Google. More: [The Green Tea Garbage Collector (Go blog)](https://go.dev/blog/greenteagc), [golang/go#73581](https://github.com/golang/go/issues/73581), [GopherCon 2025 talk by Michael Knyszek](https://www.youtube.com/watch?v=km8CrVGEzAc).

# Garbage Collector Pacer

**Garbage Collector Pacer** - is mechanism that keeps track of the moment at which garbage collection should begin.

There is a proposal for [pacer redesign](https://github.com/golang/proposal/blob/master/design/44167-gc-pacer-redesign.md).
