---
name: hft
description: In High-Frequency Trading, firms often rely on nanosecond or microsecond-level speed advantages to generate significant profits. Building such high-performance systems requires careful attention to many critical factors some of which are mentioned here.
---

## When to Use
- user mentions "hft" or "low latency" or "performance"
- user wants performance optimizations
- low level programmming languaes like c/c++, rust or zig 

## Guidelines
- check if functions are present for operating system and in the programming language that user wants
- careful control over allocations, contention, and tail latency
- avoid allocations in hot paths
- prefer iterators over index-based loops for cache-friendly access
- don't make unnecessary copies pass reference

## Overview
Build and optimize low-latency (microsecond-scale paths) high-throughput pipelines. Improve performance using profiling and tracing (perf, VTune, flamegraphs, sanitizers, etc.).

## Performance factors
1. CPU cache hierarchy (L1/L2/L3)
2. Cache lines
3. Cache coherency (MESI)
4. False sharing
5. Branch prediction
6. Instruction pipelining
7. SIMD basics
8. Prefetching
9. NUMA awareness
10. Lock-free queues
11. Ring buffers
12. Disruptor pattern
13. Event-driven architecture
14. Polling vs interrupt
15. Busy-wait loops
16. Thread affinity
17. Core pinning
18. Zero-copy design
19. Avoiding syscalls
