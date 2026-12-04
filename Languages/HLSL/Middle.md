# HLSL — Middle

## Question 001

### Question
Why guard the last group of a compute dispatch?

### Answer
The dispatched thread count can exceed the element count when work-group sizes do not divide it evenly. Check the global index before accessing the resource.

## Question 002

### Question
How do you design a compute shader for a particle simulation?

### Answer
Store particles in structured buffers using structure-of-arrays where useful, update positions in one dispatch reading from one buffer and writing to another, guard thread bounds, and use indirect dispatch or append buffers to manage active particle counts.

## Question 003

### Question
What are append and consume buffers?

### Answer
`AppendStructuredBuffer` and `ConsumeStructuredBuffer` add or remove elements using a hidden counter, useful for emitting and killing particles. The counter must be reset and read back or used with indirect arguments.

## Question 004

### Question
What is indirect dispatch or draw?

### Answer
`ExecuteIndirect` or `DispatchIndirect` takes arguments from a GPU buffer, letting GPU-generated data decide work amounts without CPU readback, enabling GPU-driven rendering.

## Question 005

### Question
How do you implement a parallel prefix sum in HLSL?

### Answer
Within a group, use `WavePrefixSum` and groupshared memory to scan, write group totals, scan totals in a second pass, and add offsets in a third pass. Prefix sums underpin compaction and sorting.

## Question 006

### Question
How do you implement GPU sorting?

### Answer
Use radix sort built from prefix sums for keys like integers or encoded floats, or bitonic sort for small fixed sizes. Libraries such as FidelityFX Parallel Sort provide optimized implementations.

## Question 007

### Question
How do you handle synchronization between dispatches in Direct3D 12?

### Answer
Insert UAV barriers between dispatches that write and read the same UAV, and resource state transitions or enhanced barriers when changing usage, such as from UAV to shader resource.

## Question 008

### Question
How do you measure shader performance?

### Answer
Use PIX timing captures, GPU timestamps around passes, and vendor profilers to analyze occupancy, memory throughput, and instruction costs. Optimize the most expensive passes first.

## Question 009

### Question
What limits occupancy, and why does it matter?

### Answer
Register usage, groupshared memory, and thread group size limit how many waves run concurrently per compute unit. Low occupancy reduces the GPU's ability to hide memory latency.

## Question 010

### Question
How do you optimize memory access patterns in compute shaders?

### Answer
Have adjacent threads access adjacent addresses for coalescing, use groupshared tiles to reuse data, avoid bank conflicts in groupshared memory by padding, and use textures for 2D-local access.

## Question 011

### Question
How do you implement tiled or clustered lighting?

### Answer
Divide the screen or view frustum into tiles or clusters, use a compute shader to build per-tile light lists by testing light bounds, and shade pixels using only lights affecting their tile.

## Question 012

### Question
What are mesh shaders?

### Answer
A Shader Model 6.5 pipeline replacing the vertex and geometry stages with amplification and mesh shaders that generate meshlets in compute-like fashion, enabling GPU culling and flexible geometry processing.

## Question 013

### Question
How do you approach DirectX Raytracing in HLSL?

### Answer
Write ray generation, closest-hit, any-hit, and miss shaders with payload structures, call `TraceRay` against acceleration structures, and use inline ray tracing with `RayQuery` in compute or pixel shaders for simpler cases.

## Question 014

### Question
What are work graphs?

### Answer
A newer Direct3D 12 feature where shader nodes produce work for other nodes on the GPU, enabling dynamic GPU-driven pipelines without CPU round trips or fixed dispatch sizes.

## Question 015

### Question
How do you handle data layout for multiple backends?

### Answer
Define shared structures in headers included by both HLSL and C++, using matching types and explicit padding, or generate layouts from a schema. Test offsets on each backend, including SPIR-V layout rules.

## Question 016

### Question
How do you implement temporal anti-aliasing?

### Answer
Jitter the projection each frame, reproject the previous frame's history using motion vectors, clamp history to the neighborhood color range to reduce ghosting, and blend with the current frame.

## Question 017

### Question
How do you debug GPU hangs caused by shaders?

### Answer
Use Device Removed Extended Data (DRED) for breadcrumbs and page fault information, enable GPU-based validation, check for out-of-bounds UAV writes and infinite loops, and reproduce with smaller workloads.

## Question 018

### Question
What is GPU-based validation?

### Answer
A Direct3D 12 debug layer feature that instruments shaders to detect invalid descriptor access, out-of-bounds resource usage, and incorrect resource states at the cost of performance.

## Question 019

### Question
How do you implement GPU culling?

### Answer
Run a compute shader that tests object bounds against the frustum and a hierarchical depth buffer, writes visible instances to an argument buffer, and issues indirect draws for survivors.

## Question 020

### Question
How do you manage shader compilation time in large projects?

### Answer
Compile in parallel, cache results by hash of source and defines, compile only changed shaders, precompile for release, and reduce permutations.

## Question 021

### Question
How do you handle floating-point precision in accumulation?

### Answer
Accumulate in higher precision where possible, use pairwise or Kahan summation in reductions, and avoid accumulating very small values into large totals in 16-bit types.

## Question 022

### Question
How do you use shader reflection?

### Answer
Query compiled shaders with `ID3D12ShaderReflection` or DXC reflection to get resource bindings, constant buffer layouts, and input signatures, and validate them against engine expectations automatically.

## Question 023

### Question
How do you write reusable HLSL libraries?

### Answer
Use headers with functions and structures, HLSL 2021 templates for generic utilities, consistent naming, and documented conventions for coordinate spaces and units. Compile library code into all shaders that need it.

## Question 024

### Question
How do you port GLSL shaders to HLSL?

### Answer
Translate types (`vec3` to `float3`), matrix multiplication order, texture sampling syntax, built-in variables to semantics, and coordinate conventions such as texture origin and clip-space depth. Tools like SPIRV-Cross help automate.

## Question 025

### Question
How do you verify a compute shader against a CPU implementation?

### Answer
Run both on identical inputs, read back GPU results, compare with per-element tolerances, report maximum errors and their indices, and test edge sizes such as non-multiples of the group size.
