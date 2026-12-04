# Metal Shading Language (MSL) — Junior

## Question 001

### Question
What does a Metal kernel function do?

### Answer
It defines compute work executed across a dispatched grid. A thread can use its grid position to identify the element it owns.

## Question 002

### Question
What is the Metal Shading Language?

### Answer
A C++-based shading language for Apple's Metal API, used for vertex, fragment, kernel (compute), mesh, and ray tracing functions on iOS, macOS, and other Apple platforms.

## Question 003

### Question
How are Metal shaders compiled?

### Answer
`.metal` files are compiled at build time by Xcode into a `.metallib` library loaded with `MTLDevice.makeDefaultLibrary()`. Source can also be compiled at runtime, at a startup cost.

## Question 004

### Question
What function qualifiers does MSL use?

### Answer
`vertex` for vertex functions, `fragment` for fragment functions, and `kernel` for compute functions. The application looks them up by name in the library to build pipeline states.

## Question 005

### Question
What are MSL's basic types?

### Answer
Scalars like `float`, `half`, `int`, `uint`, `bool`; vectors like `float3` and `half4`; matrices like `float4x4`; and resource types such as `texture2d<float>`, `sampler`, and buffer pointers like `device float*`.

## Question 006

### Question
What are address spaces in MSL?

### Answer
`device` for read-write GPU memory, `constant` for read-only data broadcast efficiently, `threadgroup` for memory shared within a threadgroup, and `thread` for per-thread data. Pointers must specify an address space.

## Question 007

### Question
How do you pass buffers to a shader?

### Answer
Declare parameters like `device Particle* particles [[buffer(0)]]` and bind with `setBuffer(_:offset:index:)` on the encoder using the same index.

## Question 008

### Question
What do attributes like `[[position]]` and `[[stage_in]]` mean?

### Answer
`[[position]]` marks the clip-space position output of a vertex function. `[[stage_in]]` marks a struct of per-vertex inputs described by a vertex descriptor, or interpolated values passed into a fragment function.

## Question 009

### Question
How does a vertex function pass data to a fragment function?

### Answer
The vertex function returns a struct with a `[[position]]` field and other fields; the rasterizer interpolates them, and the fragment function receives the struct as a `[[stage_in]]` parameter.

## Question 010

### Question
How do you sample a texture?

### Answer
Declare `texture2d<float> tex [[texture(0)]]` and a `sampler` (either bound or declared as `constexpr sampler s(filter::linear)`), then call `tex.sample(s, uv)`.

## Question 011

### Question
How is a compute kernel identified with thread positions?

### Answer
Parameters with attributes like `uint gid [[thread_position_in_grid]]`, `[[thread_position_in_threadgroup]]`, and `[[threadgroup_position_in_grid]]` give each thread its indices.

## Question 012

### Question
How do you dispatch a compute kernel?

### Answer
Create a compute pipeline state, set buffers and textures on a compute command encoder, and call `dispatchThreads(_:threadsPerThreadgroup:)` for exact grid sizes or `dispatchThreadgroups` for whole groups.

## Question 013

### Question
What is the difference between `dispatchThreads` and `dispatchThreadgroups`?

### Answer
`dispatchThreads` specifies the exact number of threads, and Metal handles partial threadgroups on supported hardware. `dispatchThreadgroups` launches whole groups, so kernels must guard against threads beyond the data size.

## Question 014

### Question
What is `threadExecutionWidth`?

### Answer
The SIMD group width of a pipeline, typically 32 on Apple GPUs. Choose threadgroup sizes as multiples of it for efficient execution.

## Question 015

### Question
What is `half` precision used for?

### Answer
16-bit floats reduce register usage and bandwidth and are fast on Apple GPUs. Use them for colors and values tolerant of reduced precision, keeping positions and accumulations in `float`.

## Question 016

### Question
How do you share struct definitions between Swift and MSL?

### Answer
Define structs in a C header using SIMD types like `simd_float4`, included by the Metal shader and exposed to Swift through a bridging header, so layouts match.

## Question 017

### Question
What are function constants?

### Answer
Constants declared with `[[function_constant(n)]]` and set when creating a pipeline state, letting the compiler specialize and remove unused code without separate shader sources.

## Question 018

### Question
How do you handle errors in Metal shader compilation?

### Answer
Build-time errors appear in Xcode. For runtime compilation, check the error returned when creating libraries and pipeline states. Enable Metal API validation and shader validation in debug schemes.

## Question 019

### Question
What tools help debug Metal shaders?

### Answer
Xcode's GPU frame capture, shader debugger, performance counters, Metal System Trace in Instruments, and API and shader validation layers.

## Question 020

### Question
What are threadgroup memory and barriers?

### Answer
`threadgroup` memory is shared by threads in a group. Synchronize with `threadgroup_barrier(mem_flags::mem_threadgroup)` before reading values written by other threads.

## Question 021

### Question
How do you write to a texture from a kernel?

### Answer
Declare `texture2d<float, access::write> out [[texture(0)]]` and call `out.write(value, gid)`. Read-write textures require `access::read_write` support.

## Question 022

### Question
What are argument buffers?

### Answer
Buffers containing references to resources such as textures and buffers, allowing shaders to access many resources through one binding and enabling bindless-style rendering.

## Question 023

### Question
How does Metal coordinate space differ from OpenGL?

### Answer
Metal's normalized device coordinate depth range is 0 to 1, and texture coordinates have their origin at the top-left. Projection matrices and texture coordinates from OpenGL code need adjustment.

## Question 024

### Question
What are SIMD-group functions?

### Answer
Operations across threads in a SIMD group, such as `simd_sum`, `simd_shuffle`, and `simd_ballot`, enabling fast reductions and data exchange without threadgroup memory.

## Question 025

### Question
What are Metal Performance Shaders?

### Answer
A framework of optimized kernels for image processing, linear algebra, and neural networks. Use them instead of writing your own kernels for standard operations.
