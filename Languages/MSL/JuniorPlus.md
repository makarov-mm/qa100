# Metal Shading Language (MSL) — JuniorPlus

## Question 001

### Question
How does a buffer index connect a Metal shader argument to application code?

### Answer
The shader declares an argument's buffer slot and the encoder binds the intended buffer at that index. Both sides must agree on layout and offset.

## Question 002

### Question
Why must kernels check grid bounds?

### Answer
When dispatching whole threadgroups, the grid can exceed the data size. Without `if (gid >= count) return;` threads read or write outside buffers, causing corruption or GPU errors.

## Question 003

### Question
How do you choose threadgroup sizes?

### Answer
Use multiples of `threadExecutionWidth`, stay within `maxTotalThreadsPerThreadgroup`, consider threadgroup memory needs, and measure. 2D kernels often use sizes like 16x16 or width by height derived from the execution width.

## Question 004

### Question
What layout rules apply to MSL structs?

### Answer
Types have specific sizes and alignments: `float3` has the size and alignment of `float4` (16 bytes), while `packed_float3` is 12 bytes with 4-byte alignment. Host structs must match exactly.

## Question 005

### Question
When would you use `packed_float3`?

### Answer
To save memory in buffers of three-component vectors, at the cost of possibly slower access. Convert to `float3` for computation inside the shader.

## Question 006

### Question
How do you verify buffer layouts between Swift and MSL?

### Answer
Compare `MemoryLayout<T>.stride` and offsets in Swift with the shader's expectations, use shared C headers, and run a test kernel that writes or reads distinct values for each field.

## Question 007

### Question
How do you update dynamic buffers each frame without stalls?

### Answer
Use triple buffering: keep several buffer instances, write to the one not in use by the GPU, and use a semaphore signaled in command buffer completion handlers to limit frames in flight.

## Question 008

### Question
What storage modes do Metal resources have?

### Answer
`shared` memory accessible by CPU and GPU, `private` GPU-only memory, `managed` on macOS with explicit synchronization, and `memoryless` for transient render targets on tile-based GPUs.

## Question 009

### Question
What is tile-based deferred rendering on Apple GPUs?

### Answer
Apple GPUs render in tiles using fast on-chip memory. Using `memoryless` attachments and appropriate load and store actions avoids unnecessary memory traffic, and tile shaders can process tile memory directly.

## Question 010

### Question
How do load and store actions affect performance?

### Answer
`.clear` or `.dontCare` load actions avoid reading previous contents, and `.dontCare` store actions avoid writing attachments that are not needed afterward, saving bandwidth on tile-based GPUs.

## Question 011

### Question
How do you implement atomics in MSL?

### Answer
Use `atomic_int` or `atomic_uint` types in device or threadgroup memory with functions like `atomic_fetch_add_explicit(&counter, 1, memory_order_relaxed)`. Float atomics are supported on newer hardware.

## Question 012

### Question
How do you implement a reduction in MSL?

### Answer
Use `simd_sum` within SIMD groups, write partial sums to threadgroup memory, synchronize with a barrier, reduce again, and atomically add or write per-group results for a final pass.

## Question 013

### Question
How do you handle precision in simulation kernels?

### Answer
Use `float` for state and accumulation, `half` only where errors are acceptable, avoid fast-math assumptions for sensitive computations by configuring compile options, and validate against references.

## Question 014

### Question
What is fast math in Metal, and when should you disable it?

### Answer
Metal enables fast math by default, allowing reassociation and approximations that can break IEEE behavior with NaNs and infinities. Disable it with compile options or use precise math functions where accuracy and NaN handling matter.

## Question 015

### Question
How do you use function constants to create variants?

### Answer
Declare `constant bool useShadows [[function_constant(0)]];`, branch on it, and set values with `MTLFunctionConstantValues` when creating the function, producing specialized pipelines.

## Question 016

### Question
How do you pass small constant data efficiently?

### Answer
Use `setBytes` for small amounts of data up to 4 KB per call without creating buffers, or constant address space buffers for larger read-only data.

## Question 017

### Question
How do you render to multiple targets?

### Answer
Return a struct from the fragment function with fields marked `[[color(0)]]`, `[[color(1)]]`, and so on, matching color attachments in the render pass descriptor.

## Question 018

### Question
How do you implement depth testing?

### Answer
Create a depth texture, attach it to the render pass, create an `MTLDepthStencilState` with a compare function and write enabled, and set it on the render encoder.

## Question 019

### Question
How do you debug wrong shader results?

### Answer
Capture a GPU frame, inspect buffer contents and texture outputs, step through the shader debugger for specific threads or pixels, and compare with CPU calculations.

## Question 020

### Question
How do you handle resource hazards between passes?

### Answer
Metal tracks hazards automatically for tracked resources by default. For untracked resources or heaps, use fences or events to synchronize passes that write and read the same resources.

## Question 021

### Question
What are heaps in Metal?

### Answer
Memory pools from which resources are suballocated quickly, enabling aliasing of transient resources. Resources from heaps may need explicit hazard tracking.

## Question 022

### Question
How do you load shaders from multiple libraries?

### Answer
Compile separate `.metallib` files and load them with `makeLibrary(URL:)`, or use dynamic libraries and function linking for modular shader code in newer Metal versions.

## Question 023

### Question
How do you port GLSL compute shaders to MSL?

### Answer
Map work group and invocation IDs to thread position attributes, shared to `threadgroup`, barriers to `threadgroup_barrier`, buffers to `device` pointers with indices, and check layout differences such as `vec3` alignment.

## Question 024

### Question
How do you profile Metal shader performance?

### Answer
Use Xcode's GPU counters and shader profiler to see ALU, memory, and occupancy limiters, Metal System Trace for timeline and CPU-GPU overlap, and test on target devices since performance varies across chips.

## Question 025

### Question
How do you organize shared headers for Metal and host code?

### Answer
Keep shared definitions in plain C headers guarded with `#ifdef __METAL_VERSION__` for shader-only parts, and use SIMD types that exist on both sides.
