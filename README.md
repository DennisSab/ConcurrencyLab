# ConcurrencyLab: NUMA-aware concurrent hash table benchmark

A C / POSIX threads benchmark I built during my internship at **FORTH (Institute of Computer Science, Heraklion)**.
It measures how a shared data structure scales when 4 to 64 threads hammer it at the same time on a
multi-socket **NUMA** server, and compares different ways of placing the data across NUMA nodes.

**Tech:** C11, pthreads, C11 atomics (`stdatomic.h`), CPU affinity (`pthread_setaffinity_np`), Make, Linux.

## What it does

- Each thread runs a share of the total operations (random **insert** or **delete** of keys 0 to 99).
- The data lives in a hash table of **64 buckets split into 4 sub-tables of 16**, one per NUMA node,
  so each node mostly touches its own local memory.
- Two hash functions (universal hashing, `(a*key + b) mod p`) pick the location of a key:
  1. hash 1 picks the **NUMA node** (sub-table),
  2. hash 2 picks the **bucket** inside that sub-table.
- Threads are **pinned** to the cores of one NUMA node (round-robin over 4 nodes) with `pthread_setaffinity_np`.
- A shared `_Atomic int top` counts the elements (the "stack" size), updated with `atomic_fetch_add/sub`.
- The program prints the total wall-clock time (`clock_gettime(CLOCK_MONOTONIC)`).

## Versions (one branch each)

| Branch | Idea |
|---|---|
| `Version1` (default) | Hash 1 decides the NUMA node, so any thread may write to any node. |
| `Version2` | A thread **inserts only into its own node's** table. Deletes must search all 4 tables, because the key could be anywhere. |
| `Version1-fast`, `Version2-fast` | Same, with 1,000,000 operations, a fast thread-local random generator (`fastrand.c`) instead of `rand()`, and no artificial `nanosleep` delay. |
| `Version1InsertOnly`, `Version2InsertOnly` | Insert-only workload, to measure insert scaling alone. |

## Results

Measured on the internship's 64-core, 4-node NUMA server (fast variants, 1,000,000 operations):

![Version 1 vs Version 2 execution time](docs/version1-vs-version2.png)

- More threads means much lower time in both versions (about **6x faster** from 4 to 64 cores for Version 1).
- **Version 2 is faster at low thread counts** (64 ms vs 155 ms with 4 threads), because inserts stay in
  node-local memory. At 64 threads both versions end around 26 ms.

Slides with all the charts: [docs/presentation.pptx](docs/presentation.pptx).

## Build and run

Requirements: Linux, GCC, Make.

```bash
git clone https://github.com/DennisSab/ConcurrencyLab.git
cd ConcurrencyLab
make
./program 16   # number of threads: 2, 4, 8, 16, 32 or 64
```

Example output:

```
Execution time: 23766.113 milliseconds
```

On `Version1` each insert/delete sleeps 0 to 99 ms on purpose (to simulate work), so a run takes several
seconds. Use the `*-fast` branches for real throughput numbers.

## Project structure

```
main.c        threads, CPU pinning, random workload, timing
hashtable.c   NUMA-partitioned hash table: insert, lookup, delete, universal hashing
hashtable.h   data types and API
Makefile      build (make / make clean)
docs/         result chart and presentation
```

## Known limitations

This was a research prototype for measuring placement effects, not a production data structure.
Open issues track the main gaps:

- The hash table buckets have **no locks or atomic updates**, so concurrent operations race (ThreadSanitizer confirms it).
- CPU pinning is **hard-coded for a 64-core machine**. On smaller machines most threads fail to pin and skip their work, so timings are not comparable.
- In the `*-fast` branches the random generator never picks "delete", so those runs are insert-only.

## What I learned

- How NUMA memory placement and thread pinning change the performance of shared data structures.
- Using C11 atomics and pthreads, and measuring scaling with careful timing.
- Finding data races with ThreadSanitizer, and why "it runs" is not the same as "it is thread-safe".
