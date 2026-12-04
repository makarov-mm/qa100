# HLSL — Junior

## Question 001

### Question
What does a semantic identify on an HLSL stage input or output?

### Answer
It describes how the value connects to the pipeline or another shader stage. For example, SV_Position gives a position its system-defined role.

## Question 002

### Question
What is HLSL?

### Answer
The High-Level Shading Language for Direct3D, used to write vertex, pixel, geometry, hull, domain, compute, mesh, amplification, and ray tracing shaders. It is compiled with DXC to DXIL, and can also target SPIR-V for Vulkan.

## Question 003

### Question
What is a shader model?

### Answer
A version of shader capabilities, such as Shader Model 5.0 for Direct3D 11 and 6.x for Direct3D 12 with features like wave operations, mesh shaders, and ray tracing. You compile for a target profile like `ps_6_6`.

## Question 004

### Question
What are the basic HLSL data types?

### Answer
Scalars `float`, `int`, `uint`, `bool`, `half`, and `double`; vectors like `float3`; matrices like `float4x4`; and resource types such as `Texture2D`, `SamplerState`, `Buffer`, and `RWStructuredBuffer`.

## Question 005

### Question
What does `SV_Position` mean?

### Answer
A system-value semantic. As a vertex shader output it is the clip-space position used for rasterization; as a pixel shader input it contains the pixel's screen position.

## Question 006

### Question
What does `SV_Target` mean?

### Answer
The pixel shader output semantic identifying which render target receives the value, such as `SV_Target0` for the first render target.

## Question 007

### Question
How do you sample a texture in HLSL?

### Answer
Declare `Texture2D tex : register(t0);` and `SamplerState samp : register(s0);`, then call `tex.Sample(samp, uv)`. `Load` reads texels without filtering.

## Question 008

### Question
What are register bindings?

### Answer
Explicit slots for resources: `b` for constant buffers, `t` for shader resource views, `u` for unordered access views, and `s` for samplers, with optional spaces in Direct3D 12 like `register(t0, space1)`.

## Question 009

### Question
What is a constant buffer?

### Answer
A block of constants shared by all invocations in a draw or dispatch, declared with `cbuffer` or `ConstantBuffer<T>`. It holds per-frame or per-object data like matrices.

## Question 010

### Question
How are matrices multiplied in HLSL?

### Answer
`mul(v, M)` treats `v` as a row vector and `mul(M, v)` as a column vector. Matrices default to column-major packing in constant buffers, so host data layout and multiplication order must agree.

## Question 011

### Question
What is a structured buffer?

### Answer
A buffer of structured elements, `StructuredBuffer<Particle>` for reading and `RWStructuredBuffer<Particle>` for read-write access in compute or pixel shaders.

## Question 012

### Question
What is a compute shader in HLSL?

### Answer
A shader with `[numthreads(x, y, z)]` executed in thread groups launched by `Dispatch`. Threads identify themselves with `SV_DispatchThreadID`, `SV_GroupThreadID`, and `SV_GroupID`.

## Question 013

### Question
What is `groupshared` memory?

### Answer
Memory shared by threads in a thread group, declared `groupshared`, faster than device memory. Synchronize access with `GroupMemoryBarrierWithGroupSync()`.

## Question 014

### Question
How do vertex shader inputs connect to vertex buffers?

### Answer
Input structure fields use semantics like `POSITION` and `TEXCOORD0`, matched to the input layout defined by the application, which describes formats and offsets in vertex buffers.

## Question 015

### Question
What are interpolation modifiers?

### Answer
`linear` (default perspective-correct), `nointerpolation` for flat values, `noperspective`, `centroid`, and `sample` control how values are interpolated from vertex outputs to pixel inputs.

## Question 016

### Question
How do you compile HLSL?

### Answer
Use DXC (`dxc -T ps_6_6 -E main shader.hlsl -Fo shader.dxil`) for Shader Model 6, or FXC for older models. Compile offline in builds and load bytecode at runtime.

## Question 017

### Question
What does `clip` do?

### Answer
In pixel shaders, `clip(x)` discards the pixel if any component of `x` is negative, used for alpha testing. It can disable early depth optimizations.

## Question 018

### Question
What are common intrinsic functions?

### Answer
`dot`, `cross`, `normalize`, `lerp`, `saturate`, `clamp`, `smoothstep`, `pow`, `length`, `reflect`, `ddx`, `ddy`, and texture methods. `saturate` clamps to the 0 to 1 range cheaply.

## Question 019

### Question
How do you write structures for shader inputs and outputs?

### Answer
Define `struct VSOut { float4 pos : SV_Position; float2 uv : TEXCOORD0; };` used as the vertex shader return type and pixel shader parameter, keeping stage interfaces consistent.

## Question 020

### Question
What is a root signature in Direct3D 12?

### Answer
It describes which resources and constants shaders can access and how they are bound, through root constants, root descriptors, and descriptor tables. It can be declared in HLSL with attributes or created in code.

## Question 021

### Question
What are UAVs?

### Answer
Unordered access views allow shaders to read and write resources with random access, such as `RWTexture2D` and `RWStructuredBuffer`, used in compute shaders and some pixel shader techniques.

## Question 022

### Question
How do you handle half precision in HLSL?

### Answer
With Shader Model 6.2+ and `-enable-16bit-types`, `half` and `min16float` map to 16-bit arithmetic where supported, saving registers and bandwidth. Without it, `half` is treated as 32-bit.

## Question 023

### Question
How do you debug HLSL shaders?

### Answer
Use PIX for Windows or RenderDoc to capture frames, inspect resources, debug shader invocations step by step, and view pixel history. Compile with debug information during development.

## Question 024

### Question
What is `SV_DispatchThreadID`?

### Answer
The global thread index in a dispatch, computed as group ID times thread group size plus the thread's index within the group, commonly used as an array index.

## Question 025

### Question
How do you write a simple post-processing pixel shader?

### Answer
Draw a full-screen triangle, sample the scene texture at the pixel's UV in the pixel shader, apply the effect such as tone mapping or blur, and write to `SV_Target`.
