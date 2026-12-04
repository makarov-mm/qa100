# GLSL — Senior

## Question 001

### Question
How do you isolate a precision problem shared by several shader variants?

### Answer
Reduce to one stage and a known input range, compare intermediate values with a reference, then test on representative implementations before changing the algorithm.

## Question 002

### Question
How do you design a shader system for a large rendering engine?

### Answer
Define material and pass abstractions, generate permutations from feature flags with a controlled variant budget, compile offline to SPIR-V or cached binaries, reflect interfaces automatically, and validate bindings at load time.

## Question 003

### Question
How do you control shader permutation explosion?

### Answer
Limit feature combinations, use dynamic branching on uniforms where performance allows, use specialization constants, track variant counts in CI, and remove unused permutations based on content usage.

## Question 004

### Question
How do you validate numerical results of GPU simulations?

### Answer
Compare against CPU double-precision reference implementations on small cases, check conservation laws and symmetries, test convergence with grid refinement, and run across GPU vendors to detect precision-dependent behavior.

## Question 005

### Question
How do you handle determinism requirements on GPUs?

### Answer
Avoid non-deterministic atomic ordering for floating-point sums, use fixed reduction orders, mark critical computations `precise`, and accept that cross-vendor bitwise determinism is generally impractical.

## Question 006

### Question
How do you approach cross-platform shader authoring?

### Answer
Write in one language such as GLSL or HLSL, compile to SPIR-V, and translate with SPIRV-Cross to MSL or GLSL ES as needed, or use Slang. Test each backend, since translation can change precision and binding behavior.

## Question 007

### Question
How do you plan migration from OpenGL to Vulkan?

### Answer
Port shaders to SPIR-V-compatible GLSL with explicit bindings, restructure resource binding into descriptor sets, adapt clip-space conventions, and build a rendering abstraction so both backends run during transition.

## Question 008

### Question
How do you profile shader performance across hardware?

### Answer
Use vendor tools such as Nsight, Radeon GPU Profiler, and Xcode GPU tools to measure occupancy, ALU versus memory bound behavior, and cache hit rates, and test representative content on low- and high-end GPUs.

## Question 009

### Question
How do you make shader builds reproducible?

### Answer
Pin compiler versions, compile offline in CI, embed hashes of source and options, store compiled artifacts, and validate SPIR-V with spirv-val.

## Question 010

### Question
How do you prevent driver-specific shader bugs from reaching users?

### Answer
Test on a matrix of vendors and driver versions, maintain workarounds keyed by driver identification, report bugs to vendors with minimal reproductions, and monitor crash reports by GPU and driver.

## Question 011

### Question
How do you isolate a precision problem appearing in several shader variants?

### Answer
Find the shared function or input, reproduce with a minimal shader, compare intermediate values against a high-precision reference, test with `precise` and different formulations, and check hardware-specific behavior like denormal flushing.

## Question 012

### Question
How do you design GPU data structures for physics simulations?

### Answer
Use structure-of-arrays layouts, spatial partitioning such as uniform grids or sorted cell lists built with parallel prefix sums, double buffering for state updates, and compact formats tuned to precision needs.

## Question 013

### Question
How do you balance precision and performance with half floats?

### Answer
Use 16-bit floats for storage and intermediate values tolerant of limited precision, like colors, and keep positions, accumulations, and sensitive computations in 32-bit. Measure both error and speedup.

## Question 014

### Question
How do you handle shader hot reload in development?

### Answer
Watch source files, recompile on change, validate before swapping pipelines, and keep the previous version on errors. Keep reload infrastructure out of release builds.

## Question 015

### Question
How do you approach accessibility and comfort in rendering effects?

### Answer
Provide options to reduce motion blur, flashing effects, camera shake, and high-contrast flicker, and ensure color choices remain distinguishable for color-blind users.

## Question 016

### Question
How do you review shader code?

### Answer
Check coordinate spaces and units, precision and NaN handling, divergence and loop costs, binding layouts against host code, variant impact, and include before-and-after images or performance data.

## Question 017

### Question
How do you plan GPU memory budgets?

### Answer
Account for textures, buffers, render targets, and transient allocations per quality level, use compression formats, alias transient resources, and track memory usage in tooling.

## Question 018

### Question
How do you approach ray tracing shaders in GLSL?

### Answer
With Vulkan ray tracing extensions, write ray generation, closest-hit, any-hit, and miss shaders, manage acceleration structures and shader binding tables, and combine with rasterization in hybrid renderers.

## Question 019

### Question
How do you ensure correctness of shader changes in CI?

### Answer
Render reference scenes and compare images with perceptual metrics and tolerances, run compute shader unit tests against CPU references, and flag performance regressions.

## Question 020

### Question
How do you evaluate Slang or other modern shading languages?

### Answer
Consider cross-platform output, modules and generics for code reuse, tooling support, debugging, and team familiarity. Prototype on a subset of shaders before committing.

## Question 021

### Question
How do you mentor engineers on shader development?

### Answer
Teach GPU execution models, memory layouts, coordinate spaces, precision, and profiling, review shaders with visual debugging techniques, and encourage CPU reference implementations for complex math.

## Question 022

### Question
How do you document shader interfaces?

### Answer
Generate documentation from reflection data, describe bindings, units, and coordinate spaces in headers, and keep host and shader structure definitions generated from a single source where possible.

## Question 023

### Question
How do you plan for future GPU features while supporting old hardware?

### Answer
Define capability tiers, implement fallbacks for missing features, detect capabilities at runtime, and test each tier. Keep the core rendering path working on the minimum target.

## Question 024

### Question
What risks arise when porting simulation kernels between shading languages?

### Answer
Different layout rules, precision defaults, integer behaviors, and built-in function accuracy can change results. Use shared test vectors and compare outputs with defined tolerances after each port.

## Question 025

### Question
What does a healthy shader codebase look like to you?

### Answer
Shared, documented functions; explicit layouts verified against host code; controlled variants; offline compilation and validation; automated image and numeric tests; profiling data for critical shaders; and clear conventions for spaces and units.
