# GLSL — JuniorPlus

## Question 001

### Question
How does a varying value reach a GLSL fragment shader?

### Answer
The preceding graphics stage writes a matching output. Interpolation rules determine the value observed by each fragment.

## Question 002

### Question
What are interpolation qualifiers?

### Answer
`smooth` (default) interpolates perspective-correctly, `noperspective` interpolates linearly in screen space, and `flat` uses one vertex's value without interpolation, required for integer outputs.

## Question 003

### Question
What is a uniform block?

### Answer
A group of uniforms declared with `uniform Block { ... };` backed by a uniform buffer object. One buffer update can serve many shaders, and blocks are bound to binding points with `layout(binding = N)`.

## Question 004

### Question
What is the std140 layout?

### Answer
A standardized memory layout for uniform blocks with explicit alignment rules: `vec3` and `vec4` align to 16 bytes, and array elements and matrix columns are padded to 16 bytes. Host structures must match these rules exactly.

## Question 005

### Question
How does std430 differ from std140?

### Answer
std430, available for shader storage blocks, removes the 16-byte rounding for arrays of scalars and vec2, so a `float[]` packs tightly. `vec3` still aligns to 16 bytes.

## Question 006

### Question
What are shader storage buffer objects?

### Answer
Buffers declared with `buffer` blocks that shaders can read and write, with large sizes and runtime-sized arrays. They are used for compute workloads and large data sets.

## Question 007

### Question
What are image load/store operations?

### Answer
`image2D` and related types with `imageLoad` and `imageStore` let shaders read and write texels directly without sampling, used in compute shaders. Format qualifiers like `rgba32f` describe the data.

## Question 008

### Question
How do work groups and invocations relate in compute shaders?

### Answer
`glDispatchCompute(x, y, z)` launches work groups, each with `local_size` invocations. `gl_GlobalInvocationID` identifies an invocation globally and `gl_LocalInvocationID` within its group.

## Question 009

### Question
What is shared memory in compute shaders?

### Answer
Variables declared `shared` are visible to all invocations in a work group and are faster than global memory. Synchronize access with `barrier()` and memory barriers.

## Question 010

### Question
Why are `barrier()` and memory barriers both needed?

### Answer
`barrier()` synchronizes execution of invocations in a work group, while `memoryBarrierShared()` and related functions ensure memory writes are visible. In compute shaders, `barrier()` also orders shared memory accesses, but buffer and image writes need explicit memory barriers.

## Question 011

### Question
How do you synchronize between draw or dispatch calls that write and read buffers?

### Answer
Call `glMemoryBarrier` with the appropriate bits, such as `GL_SHADER_STORAGE_BARRIER_BIT`, between a dispatch that writes and a later command that reads, so writes are visible.

## Question 012

### Question
What are derivatives in fragment shaders?

### Answer
`dFdx` and `dFdy` return rates of change of a value across neighboring pixels in a 2x2 quad, and `fwidth` combines them. They are used for antialiasing and mip selection. They are undefined in non-uniform control flow.

## Question 013

### Question
Why can branching be slow on GPUs?

### Answer
Invocations execute in groups (warps or wavefronts); divergent branches force both paths to execute with masking. Uniform branches based on uniforms are cheap; per-pixel divergence costs more.

## Question 014

### Question
How do you implement normal mapping?

### Answer
Sample a tangent-space normal from a texture, build a TBN matrix from tangent, bitangent, and normal, transform the sampled normal to the lighting space, and use it in lighting calculations.

## Question 015

### Question
What is gamma correction in shaders?

### Answer
Lighting should be computed in linear space. Use sRGB textures and framebuffers so the hardware converts automatically, or apply conversions manually. Mixing spaces produces washed-out or dark results.

## Question 016

### Question
How do you handle HDR rendering?

### Answer
Render lighting into floating-point framebuffers, then apply tone mapping such as ACES or Reinhard and gamma correction in a final pass to map to display range.

## Question 017

### Question
What are subroutines or specialization constants used for?

### Answer
GLSL subroutines select functions at runtime in OpenGL. In Vulkan, specialization constants set constant values at pipeline creation so the compiler can optimize shader variants without separate source files.

## Question 018

### Question
How do you organize shader variants?

### Answer
Use preprocessor defines like `#define USE_SHADOWS` injected before compilation, generate variants for needed combinations, and cache compiled programs or SPIR-V. Too many variants increase build time and memory.

## Question 019

### Question
What are invariant and precise qualifiers?

### Answer
`invariant` guarantees identical output computations across shaders for the same inputs, avoiding z-fighting in multi-pass rendering. `precise` prevents the compiler from reordering or fusing operations that change floating-point results.

## Question 020

### Question
How does GLSL handle integer and bit operations?

### Answer
Since GLSL 1.30, integers and bitwise operators like `&`, `|`, `<<` are supported, and functions such as `bitfieldExtract`, `findMSB`, and `bitCount` are available in later versions.

## Question 021

### Question
How do you compile GLSL for Vulkan?

### Answer
Compile to SPIR-V with glslangValidator or shaderc, using Vulkan-specific features like `layout(set = 0, binding = 1)` descriptor bindings and push constants.

## Question 022

### Question
What are push constants?

### Answer
Small amounts of data, typically up to 128 bytes guaranteed, passed directly with command buffers in Vulkan, declared as `layout(push_constant) uniform` blocks. They are fast for per-draw parameters.

## Question 023

### Question
How do you avoid NaN propagation in shaders?

### Answer
Guard divisions and normalizations of near-zero vectors, clamp inputs to functions like `sqrt` and `acos`, and be aware that `pow` with negative bases is undefined. NaNs can spread across pixels through filtering and post-processing.

## Question 024

### Question
How do you visualize data for debugging?

### Answer
Output intermediate values as colors, scaling to visible ranges, use false-color maps for scalars, and inspect specific pixels in RenderDoc's pixel history and shader debugger.

## Question 025

### Question
What limits apply to arrays and loops?

### Answer
Uniform arrays have size limits, loops should have bounds the compiler can reason about on older or ES targets, and dynamic indexing of some resources requires extensions or nonuniform qualifiers.
