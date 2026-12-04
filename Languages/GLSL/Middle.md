# GLSL — Middle

## Question 001

### Question
Why can a GLSL uniform block disagree with a host structure?

### Answer
The interface layout sets alignment and stride rules that can introduce padding. Verify member offsets and array strides against the host representation.

## Question 002

### Question
How do you verify that a host structure matches a GLSL block layout?

### Answer
Query offsets with `glGetActiveUniformsiv` or program interface queries, or reflect SPIR-V with SPIRV-Reflect, compare with host `offsetof` values, and write a test buffer with distinct values per field read back by a compute shader.

## Question 003

### Question
What causes floating-point differences between GPUs?

### Answer
Compilers fuse multiply-add operations, use different precision for transcendental functions, flush denormals, and reorder operations. Results can differ across vendors and drivers. Use tolerances and `precise` where reproducibility matters.

## Question 004

### Question
How do you implement a parallel reduction in a compute shader?

### Answer
Each work group loads elements into shared memory, reduces them in a tree with `barrier()` between steps, writes one partial result per group, and a second dispatch or atomic operation combines partial results. Subgroup operations accelerate the final steps.

## Question 005

### Question
What are subgroup operations?

### Answer
Extensions such as `GL_KHR_shader_subgroup` expose operations across invocations in a hardware subgroup, like `subgroupAdd`, `subgroupBallot`, and shuffles, enabling fast reductions without shared memory.

## Question 006

### Question
How do atomics work in GLSL?

### Answer
`atomicAdd`, `atomicMin`, `atomicCompSwap`, and others operate on integers in shared memory, buffers, or images. Float atomics need extensions. Heavy contention on one address serializes invocations.

## Question 007

### Question
How do you avoid race conditions in compute shaders?

### Answer
Give each invocation exclusive outputs where possible, use atomics for shared counters, separate read and write buffers between passes (ping-pong), and use barriers within work groups.

## Question 008

### Question
What is ping-pong buffering in simulations?

### Answer
Using two buffers or textures, reading the previous state from one and writing the next state to the other, then swapping. It prevents invocations from reading partially updated data within a step.

## Question 009

### Question
How do you choose work group sizes?

### Answer
Use multiples of the hardware subgroup size, commonly 32 or 64, balance occupancy against shared memory and register usage, and benchmark. Guard out-of-range invocations when the problem size is not a multiple.

## Question 010

### Question
How do you implement shadow mapping?

### Answer
Render depth from the light's view into a depth texture, then in the main pass transform fragments into light space, compare depths using a comparison sampler, and filter with PCF to soften edges. Bias prevents acne.

## Question 011

### Question
How do you implement deferred shading?

### Answer
Render geometry attributes like albedo, normals, and depth to a G-buffer with multiple render targets, then compute lighting in screen space per light. It handles many lights efficiently but complicates transparency and MSAA.

## Question 012

### Question
What is physically based shading in GLSL?

### Answer
Implementing microfacet BRDFs such as Cook-Torrance with GGX distribution, Smith geometry, and Fresnel-Schlick, using metallic and roughness parameters and image-based lighting with prefiltered environment maps.

## Question 013

### Question
How do you reduce shader cost in fragment-heavy scenes?

### Answer
Move constant computations to the vertex shader or CPU, use lower-resolution passes for expensive effects, reduce texture fetches, avoid divergent loops, and profile with GPU tools to find bottlenecks.

## Question 014

### Question
What is bindless texturing?

### Answer
Extensions like `ARB_bindless_texture` or Vulkan descriptor indexing let shaders access large arrays of textures through handles or indices, reducing binding changes. Non-uniform indices require the `nonuniformEXT` qualifier in Vulkan.

## Question 015

### Question
How do you handle large data sets on the GPU?

### Answer
Use storage buffers with compact layouts, structure-of-arrays organization for coalesced access, half-precision storage where precision allows, and streaming updates instead of full uploads.

## Question 016

### Question
What is the cost of reading textures versus buffers?

### Answer
Textures benefit from caches optimized for 2D locality and hardware filtering. Buffers suit linear or random structured access. Choose based on access pattern and whether filtering is needed.

## Question 017

### Question
How do you test shaders automatically?

### Answer
Render or dispatch with known inputs in a headless context, read back outputs, compare with CPU reference implementations within tolerances, and run tests across driver and GPU combinations in CI where possible.

## Question 018

### Question
How do you port GLSL between OpenGL and Vulkan?

### Answer
Adjust binding declarations to descriptor sets, replace loose uniforms with blocks or push constants, account for clip space differences such as Y direction and depth range 0 to 1, and compile to SPIR-V.

## Question 019

### Question
How do clip space conventions differ between APIs?

### Answer
OpenGL uses a depth range of -1 to 1 in NDC by default and Y up; Vulkan uses depth 0 to 1 and Y down in framebuffer space; Direct3D uses depth 0 to 1. Projection matrices must match the API.

## Question 020

### Question
What is reversed-Z depth, and why use it?

### Answer
Mapping near to 1 and far to 0 with a floating-point depth buffer distributes precision more evenly, greatly reducing z-fighting at distance. It requires adjusted projection matrices and depth compare functions.

## Question 021

### Question
How do you handle precision issues with large world coordinates?

### Answer
Render relative to the camera by subtracting the camera position on the CPU in double precision, keep shader values near the origin, and avoid large offsets in single-precision floats.

## Question 022

### Question
How do you debug a compute shader producing wrong results?

### Answer
Reduce the problem size, write intermediate values to a debug buffer, compare against a CPU implementation step by step, check barriers and bounds, and use RenderDoc's compute debugging.

## Question 023

### Question
How do driver shader caches affect startup?

### Answer
Drivers cache compiled shaders, but first runs or driver updates recompile everything, causing stutter. Precompile pipelines at load time and, in Vulkan, use pipeline caches persisted to disk.

## Question 024

### Question
How do you generate procedural noise in shaders?

### Answer
Use gradient noise such as Perlin or simplex noise implemented with hash functions, combine octaves for fractal noise, and ensure hashes behave consistently across precision levels.

## Question 025

### Question
How do you keep shader code maintainable?

### Answer
Share common functions through include mechanisms provided by your build tooling, define structures for inputs and materials, avoid copy-pasted variants, and document conventions such as coordinate spaces and units.
