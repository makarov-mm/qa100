# HLSL — Senior

## Question 001

### Question
How do you test agreement between HLSL data layout and host-side packing?

### Answer
Upload distinctive values to each field and verify shader reads, using reflection and buffer inspection to identify offset, stride, or matrix convention mismatches.

## Question 002

### Question
How do you design a cross-platform shader pipeline centered on HLSL?

### Answer
Author in HLSL, compile with DXC to DXIL for Direct3D and SPIR-V for Vulkan, translate SPIR-V to MSL with SPIRV-Cross or use Metal Shader Converter for Apple platforms, and reflect bindings for each backend.

## Question 003

### Question
How do you ensure host and shader data layouts stay synchronized over time?

### Answer
Generate both from a single definition, add static asserts on host offsets, validate with reflection at build time, and include automated tests that write and read back sentinel values.

## Question 004

### Question
How do you plan migration from FXC and Shader Model 5 to DXC and Shader Model 6?

### Answer
Compile all shaders with DXC, fix language differences and warnings, validate output equivalence with image and numeric tests, update root signatures and binding models, and adopt new features gradually.

## Question 005

### Question
How do you manage GPU-driven rendering complexity?

### Answer
Define clear data contracts for indirect arguments and instance data, build debugging visualizations, validate buffers in debug builds, and keep CPU fallbacks for diagnosing issues.

## Question 006

### Question
How do you make shader performance decisions across hardware vendors?

### Answer
Profile on representative GPUs from each vendor, avoid vendor-specific assumptions such as wave size, query wave lane counts at runtime, and keep alternative paths for features with uneven performance.

## Question 007

### Question
How do you handle different wave sizes?

### Answer
Use `WaveGetLaneCount()` rather than assuming 32 or 64, write algorithms that work for any power-of-two size, and use `WaveSize` attributes in Shader Model 6.6 when a specific size is required.

## Question 008

### Question
How do you approach numerical verification of GPU solvers?

### Answer
Maintain CPU double-precision references, analytic test cases, convergence studies, and conservation checks, run them on several GPUs, and document tolerances per quantity.

## Question 009

### Question
How do you balance image quality and performance in production?

### Answer
Provide quality tiers, use upscaling technologies like FSR, DLSS, or XeSS, scale effect resolution dynamically, and set frame time budgets per pass.

## Question 010

### Question
How do you manage shader variant budgets?

### Answer
Track the number of compiled variants and their memory and compile costs, prune unused combinations by analyzing content, and prefer dynamic branching when profiling shows acceptable cost.

## Question 011

### Question
How do you approach shader stutter in PC games?

### Answer
Precompile and cache pipeline state objects during loading, use pipeline libraries, avoid creating pipelines on demand during gameplay, and ship pre-warmed caches where possible.

## Question 012

### Question
How do you design a material system on top of HLSL?

### Answer
Use a node-based or parameterized material description compiled to HLSL functions, enforce interfaces for inputs and outputs, limit features per material to control permutations, and validate materials in tooling.

## Question 013

### Question
How do you review HLSL code?

### Answer
Check layout and binding correctness, precision, divergence and loop bounds, out-of-bounds guards, barrier correctness, performance implications, and include captures or benchmarks for changes.

## Question 014

### Question
How do you handle GPU crashes reported by users?

### Answer
Collect DRED data and crash dumps, correlate with GPU vendor and driver versions, reproduce with GPU-based validation, add breadcrumbs, and maintain driver-specific workarounds when necessary.

## Question 015

### Question
How do you decide when to use ray tracing versus rasterization techniques?

### Answer
Use ray tracing for effects where it gives clear quality benefits, such as reflections, shadows, and global illumination, within performance budgets, and keep rasterized fallbacks for hardware without support.

## Question 016

### Question
How do you keep compute workloads deterministic for debugging?

### Answer
Avoid floating-point atomics in critical paths, use deterministic reduction orders, seed random generators consistently, and record inputs for replay.

## Question 017

### Question
How do you onboard engineers to a large shader codebase?

### Answer
Document conventions, provide debugging guides with PIX and RenderDoc, explain the binding model and variant system, and assign small tasks with reviews focused on correctness and performance.

## Question 018

### Question
How do you plan adoption of new Direct3D features like work graphs?

### Answer
Prototype on targeted workloads, measure benefits against existing approaches, check hardware and driver support across your audience, and keep fallbacks until support is broad.

## Question 019

### Question
How do you ensure shader security in user-generated content systems?

### Answer
Do not compile arbitrary user shader code without sandboxing; offer constrained material parameters or node graphs, validate generated code, and guard against infinite loops and excessive resource use.

## Question 020

### Question
How do you test rendering correctness across releases?

### Answer
Maintain reference scenes with golden images, compare with perceptual metrics per platform, review differences, and approve intentional changes explicitly.

## Question 021

### Question
How do you approach memory aliasing for transient resources?

### Answer
Use render graph systems to compute resource lifetimes, alias transient textures and buffers in shared heaps, and insert correct barriers. This reduces memory usage significantly.

## Question 022

### Question
How do you handle precision-sensitive scientific computation in HLSL?

### Answer
Check double-precision support and performance on target GPUs, use mixed precision with careful accumulation, and validate results against references. Consumer GPUs often have slow double precision.

## Question 023

### Question
How do you structure shader code for long-term maintainability?

### Answer
Use modules with clear responsibilities, shared headers for common math and conventions, HLSL 2021 templates where they reduce duplication, consistent naming, and documentation of units and spaces.

## Question 024

### Question
What lessons apply when porting HLSL kernels to other languages?

### Answer
Verify layout rules, matrix conventions, precision differences, and built-in function accuracy, and use shared test vectors to confirm equivalence after each port.

## Question 025

### Question
What does a healthy HLSL codebase look like to you?

### Answer
DXC-compiled, reflected and validated bindings, shared layout definitions, controlled permutations, profiling data for expensive passes, automated image and numeric tests, and clear documentation of conventions.
