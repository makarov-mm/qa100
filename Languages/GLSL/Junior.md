# GLSL — Junior

## Question 001

### Question
What does a vertex shader write to gl_Position?

### Answer
It writes a homogeneous clip-space position. The pipeline uses it for clipping and the perspective divide before viewport mapping.

## Question 002

### Question
What is GLSL?

### Answer
The OpenGL Shading Language, a C-like language for programs that run on the GPU in OpenGL and, via SPIR-V compilation, in Vulkan. Shaders are compiled for stages such as vertex, fragment, geometry, tessellation, and compute.

## Question 003

### Question
What does the `#version` directive do?

### Answer
It must be the first line and selects the language version and profile, such as `#version 460 core` for desktop OpenGL 4.6 or `#version 300 es` for OpenGL ES 3.0 and WebGL 2.

## Question 004

### Question
What does a fragment shader do?

### Answer
It runs for each fragment produced by rasterization and computes outputs such as color, written to `out` variables bound to framebuffer attachments. It can also discard fragments.

## Question 005

### Question
What are the basic GLSL data types?

### Answer
Scalars `float`, `int`, `uint`, `bool`, `double`; vectors `vec2`–`vec4`, `ivec`, `uvec`, `bvec`; matrices `mat2`–`mat4`; and opaque types like `sampler2D` and `image2D`.

## Question 006

### Question
What is swizzling?

### Answer
Accessing vector components by name and order, like `color.rgb`, `pos.xy`, or `v.zyx`. It reads and writes components concisely; components cannot repeat on the left side of an assignment.

## Question 007

### Question
What are `in` and `out` variables?

### Answer
Stage interface variables. A vertex shader `out vec3 normal;` is matched by a fragment shader `in vec3 normal;`, interpolated across the primitive. Vertex shader inputs come from vertex attributes.

## Question 008

### Question
What is a uniform?

### Answer
A value constant across a draw call, set from the application, such as a transformation matrix or time. Uniforms are read-only in shaders.

## Question 009

### Question
What does `layout(location = N)` do?

### Answer
It assigns explicit locations to vertex inputs, fragment outputs, and interface variables, so the application does not need to query them and stages match reliably.

## Question 010

### Question
How do you sample a texture?

### Answer
Declare a `sampler2D` uniform and call `texture(sampler, uv)`, which applies filtering and wrapping configured on the sampler. `texelFetch` reads exact texels without filtering.

## Question 011

### Question
What coordinate spaces does a vertex shader work with?

### Answer
Typically object, world, view, and clip space. The shader multiplies positions by model, view, and projection matrices and writes clip coordinates to `gl_Position`, which the GPU divides by `w` to get normalized device coordinates.

## Question 012

### Question
What are built-in functions in GLSL?

### Answer
Math functions like `dot`, `cross`, `normalize`, `mix`, `clamp`, `smoothstep`, `pow`, `length`, `reflect`, and texture functions. They map efficiently to GPU instructions.

## Question 013

### Question
How do you implement basic diffuse lighting?

### Answer
Compute `max(dot(normalize(N), normalize(L)), 0.0)` with the surface normal and light direction in the same space, multiply by light and surface colors, and add ambient light.

## Question 014

### Question
Why must normals be transformed differently from positions?

### Answer
Under non-uniform scaling, normals must be transformed by the inverse transpose of the model-view matrix's upper 3x3 part to stay perpendicular to surfaces.

## Question 015

### Question
What does `discard` do?

### Answer
It stops processing the current fragment, so nothing is written for it. It is used for alpha testing but can disable early depth testing optimizations on some hardware.

## Question 016

### Question
How do you check for shader compilation errors?

### Answer
After `glCompileShader`, query `GL_COMPILE_STATUS` and read the info log with `glGetShaderInfoLog`; after linking, check `GL_LINK_STATUS` and the program info log. Validators like glslang catch errors offline.

## Question 017

### Question
What are precision qualifiers?

### Answer
In OpenGL ES and WebGL, `highp`, `mediump`, and `lowp` hint precision for variables. Fragment shaders in ES need a default float precision. Desktop GLSL accepts them but generally ignores them.

## Question 018

### Question
What does `const` mean in GLSL?

### Answer
A compile-time constant value, which the compiler can fold. Function parameters can also be `const` to prevent modification.

## Question 019

### Question
How do parameters `in`, `out`, and `inout` work in functions?

### Answer
`in` copies the argument into the function (default), `out` copies a value back to the caller, and `inout` does both. There are no pointers or references.

## Question 020

### Question
Can GLSL functions be recursive?

### Answer
No. Recursion is not allowed, and all functions are typically inlined by the compiler. Use loops with bounded iteration counts instead.

## Question 021

### Question
What is the difference between `texture` and `textureLod`?

### Answer
`texture` chooses the mipmap level automatically from screen-space derivatives in fragment shaders. `textureLod` uses an explicit level of detail, needed in vertex or compute shaders or in non-uniform control flow.

## Question 022

### Question
How do fragment shader outputs map to framebuffers?

### Answer
Each `out vec4` with `layout(location = N)` writes to color attachment N of the bound framebuffer, enabling multiple render targets.

## Question 023

### Question
What is a compute shader?

### Answer
A shader stage outside the graphics pipeline for general computation, launched with `glDispatchCompute` in work groups sized by `layout(local_size_x = ...)`. It reads and writes buffers and images.

## Question 024

### Question
How do you pass time or animation parameters to shaders?

### Answer
Update a uniform each frame, such as `uniform float uTime;`, and compute animations in the shader. Use uniform buffers for many parameters.

## Question 025

### Question
What tools help debug GLSL shaders?

### Answer
RenderDoc to inspect draw calls, inputs, and outputs per pixel; glslang for offline validation; vendor tools like Nsight Graphics; and writing intermediate values as colors for visual debugging.
