# HLSL — JuniorPlus

## Question 001

### Question
How does a constant buffer differ from a per-vertex input?

### Answer
A constant buffer supplies parameters shared across invocations of a draw, such as a view matrix. Vertex input can provide different positions and attributes per vertex.

## Question 002

### Question
What are the constant buffer packing rules?

### Answer
Members are packed into 16-byte registers; a member cannot straddle a 16-byte boundary, so a `float3` followed by a `float` share a register but a `float2` after a `float3` starts a new one. Arrays align each element to 16 bytes.

## Question 003

### Question
How do you make host structs match HLSL constant buffers?

### Answer
Order members to respect 16-byte boundaries, add explicit padding fields, use `alignas(16)` on the host, and verify offsets with shader reflection.

## Question 004

### Question
What is the difference between `StructuredBuffer` and `ByteAddressBuffer`?

### Answer
Structured buffers have a fixed element stride and typed elements. Byte address buffers are raw memory accessed with `Load` and `Store` at byte offsets, offering flexibility for variable layouts and atomics.

## Question 005

### Question
What are wave intrinsics?

### Answer
Shader Model 6.0+ operations across threads in a wave (32 or 64 lanes), such as `WaveActiveSum`, `WavePrefixSum`, `WaveReadLaneAt`, and `WaveActiveBallot`. They enable fast reductions without groupshared memory.

## Question 006

### Question
How do you guard out-of-range threads in a compute dispatch?

### Answer
Dispatch enough groups to cover the problem size rounded up, then return early when `SV_DispatchThreadID.x >= count`. Without the guard, threads read or write beyond buffer bounds.

## Question 007

### Question
How do you implement atomics in HLSL?

### Answer
Use `InterlockedAdd`, `InterlockedMin`, `InterlockedCompareExchange`, and similar functions on UAVs or groupshared memory. Float atomics have limited support, so integer encodings are sometimes used.

## Question 008

### Question
What is the difference between `Sample`, `SampleLevel`, and `SampleGrad`?

### Answer
`Sample` computes mip level from derivatives in pixel shaders, `SampleLevel` uses an explicit level and works in any stage, and `SampleGrad` uses provided gradients, useful in non-uniform control flow.

## Question 009

### Question
Why must derivatives be used in uniform control flow?

### Answer
Derivatives are computed from neighboring pixels in a 2x2 quad. If some pixels in the quad take a different branch, derivative values are undefined, causing artifacts with `Sample`.

## Question 010

### Question
What are static versus dynamic branches?

### Answer
Branches on compile-time constants are removed by the compiler. Branches on constant buffer values are uniform across a draw and cheap. Per-pixel branches may diverge within a wave and cost both paths.

## Question 011

### Question
How do you organize shader permutations in HLSL?

### Answer
Use preprocessor defines to enable features, compile variants offline, store them by key, and select at runtime. Keep permutation counts under control.

## Question 012

### Question
What is resource binding in Shader Model 6.6 dynamic resources?

### Answer
`ResourceDescriptorHeap[index]` and `SamplerDescriptorHeap[index]` give shaders direct indexed access to descriptor heaps, enabling bindless rendering without large descriptor tables in root signatures.

## Question 013

### Question
How do you compute normals from a height map?

### Answer
Sample neighboring heights, compute finite differences for gradients in x and y, and build a normal with `normalize(float3(-dx, -dy, 1))` scaled by height range and texel size.

## Question 014

### Question
How do you implement gamma and tone mapping in a pixel shader?

### Answer
Compute lighting in linear space using sRGB-format textures, render to an HDR target, then apply tone mapping and write to an sRGB render target or apply the transfer function manually.

## Question 015

### Question
How do you implement a blur efficiently?

### Answer
Use a separable Gaussian blur with horizontal and vertical passes, use linear sampling between texels to reduce fetches, or a compute shader with groupshared tiles to reuse loaded data.

## Question 016

### Question
What are the compilation flags you commonly use?

### Answer
`-T` for target profile, `-E` for entry point, `-O3` or `-Od` for optimization, `-Zi` for debug info, `-Qstrip_debug` for release, `-enable-16bit-types`, and `-HV 2021` for the HLSL 2021 language version.

## Question 017

### Question
What does HLSL 2021 add?

### Answer
Templates, operator overloading for user types, stricter logical operator semantics with `and`, `or`, and `select`, and bitfields. It makes HLSL closer to C++ for reusable code.

## Question 018

### Question
How do you pass per-draw data efficiently in Direct3D 12?

### Answer
Use root constants for small values like an object index, which then index into a structured buffer of per-object data, minimizing descriptor updates.

## Question 019

### Question
How do you handle texture arrays and cube maps?

### Answer
Use `Texture2DArray` with a third UV coordinate for the slice index and `TextureCube` sampled with a direction vector. They suit terrain layers and environment lighting.

## Question 020

### Question
What is the purpose of `SV_InstanceID` and `SV_VertexID`?

### Answer
They give the current instance index and vertex index, enabling instanced rendering and generating geometry procedurally without vertex buffers, such as a full-screen triangle.

## Question 021

### Question
How do you use HLSL with Vulkan?

### Answer
Compile with DXC to SPIR-V using `-spirv`, map registers to descriptor sets with `[[vk::binding(x, set)]]` attributes or command-line options, and check Vulkan-specific semantics.

## Question 022

### Question
How do you avoid NaNs and infinities in shaders?

### Answer
Guard divisions and normalizations, clamp inputs to `sqrt` and `acos`, check for zero-length vectors, and validate input data. Post-processing can spread a single NaN pixel across the screen.

## Question 023

### Question
What is the difference between `min16float` and `half`?

### Answer
`min16float` is a minimum precision hint allowing the driver to use 16-bit or higher precision. `half` with 16-bit types enabled guarantees 16-bit storage and arithmetic semantics.

## Question 024

### Question
How do you reduce register pressure?

### Answer
Limit live variables, avoid large local arrays, use 16-bit types where suitable, split complex shaders, and check occupancy reported by profiling tools.

## Question 025

### Question
How do you test HLSL shader output?

### Answer
Render known inputs in a test harness, read back results, compare against CPU references within tolerances, and use image comparison for visual shaders.
