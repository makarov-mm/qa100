# Metal Shading Language (MSL) — Senior

## Question 001

### Question
How would you validate an MSL port of an existing simulation kernel?

### Answer
Compare both implementations on identical initial states and boundary cases, record numerical tolerances, and verify conservation or other problem-specific invariants.

## Question 002

### Question
How do you plan a port of a simulation from CUDA or OpenCL to Metal?

### Answer
Inventory kernels and data structures, define layouts in shared headers, port kernels one at a time with CPU reference tests, adjust for SIMD width and memory model differences, and compare results and performance at each step.

## Question 003

### Question
How do you validate an MSL port of an existing simulation kernel?

### Answer
Use the same inputs and parameters as the original, compare outputs field by field with documented tolerances, check conservation and invariants over many steps, and investigate divergence by comparing intermediate buffers.

## Question 004

### Question
How do you design a cross-platform rendering backend that includes Metal?

### Answer
Abstract devices, resources, pipelines, and command encoding behind an engine interface, author shaders once and translate them to MSL, and design around common concepts like explicit barriers that map to each API.

## Question 005

### Question
How do you handle differences between Metal and Vulkan or Direct3D?

### Answer
Metal tracks hazards by default, uses argument buffers instead of descriptor sets, has different coordinate conventions, and favors tile-based rendering. Engines must map concepts carefully and test performance-specific paths per API.

## Question 006

### Question
How do you ensure consistent performance across Apple devices?

### Answer
Profile on low-end and high-end devices, scale quality settings, use GPU family capability queries, and monitor thermal throttling on mobile devices during sustained workloads.

## Question 007

### Question
How do you manage thermal and power constraints?

### Answer
Limit frame rate where possible, reduce work when thermal state rises using `ProcessInfo.thermalState`, avoid unnecessary GPU work in background, and measure energy impact with Instruments.

## Question 008

### Question
How do you approach shader code generation from a material system?

### Answer
Generate MSL from material graphs or templates, compile offline into libraries, cache pipeline states with binary archives, and validate generated code with tests and visual references.

## Question 009

### Question
How do you keep Swift, C++, and MSL data definitions in sync?

### Answer
Use shared C headers or generate them from a schema, add compile-time checks for sizes and offsets, and run runtime layout verification tests.

## Question 010

### Question
How do you use Metal for machine learning workloads?

### Answer
Use MPSGraph or frameworks like Core ML and MLX for standard models, and write custom kernels only for operations not covered. Fuse operations to reduce memory traffic.

## Question 011

### Question
How do you review Metal shader and host code?

### Answer
Check resource lifetimes and synchronization, buffer layouts, bounds guards, storage modes, load and store actions, precision and fast-math assumptions, and include GPU captures or benchmarks.

## Question 012

### Question
How do you plan memory usage on iOS devices?

### Answer
Track memory footprint including GPU resources, use purgeable resources and heaps, compress textures, release caches on memory warnings, and test on devices with the least memory.

## Question 013

### Question
How do you decide between Metal directly and higher-level frameworks?

### Answer
SpriteKit, SceneKit, RealityKit, and game engines speed development for standard needs. Use Metal directly for custom rendering, simulation, or performance-critical workloads where control matters.

## Question 014

### Question
How do you test rendering correctness in CI for Apple platforms?

### Answer
Run headless rendering tests on macOS CI machines with Apple silicon, compare images to references with tolerances, and run compute tests with numeric comparisons. Device tests catch iOS-specific differences.

## Question 015

### Question
How do you handle precision-sensitive science computations on Apple GPUs?

### Answer
Apple GPUs do not support double precision in Metal shaders, so use float with careful algorithms such as compensated summation or double-float techniques, or compute sensitive parts on the CPU.

## Question 016

### Question
How do you structure a GPU simulation for interactive visualization?

### Answer
Run simulation kernels and rendering in the same command buffer or with events, render directly from simulation buffers without CPU copies, decouple simulation step rate from frame rate, and expose parameters through constant buffers.

## Question 017

### Question
How do you approach debugging rare GPU faults?

### Answer
Enable shader validation and enhanced command buffer errors, add debug markers, reproduce with recorded inputs, reduce workloads to isolate kernels, and check for out-of-bounds access and race conditions.

## Question 018

### Question
How do you mentor engineers new to Metal?

### Answer
Explain command queues, encoders, pipeline states, resources, and synchronization, teach GPU capture and profiling tools, and review code for layout and synchronization correctness.

## Question 019

### Question
How do you plan adoption of new Metal versions?

### Answer
Check minimum OS versions of users, use availability checks and capability queries, implement fallbacks, and adopt features with measurable benefits first.

## Question 020

### Question
How do you document GPU data contracts?

### Answer
Specify layouts, units, coordinate systems, valid ranges, and synchronization rules for each buffer and texture, ideally generated from code and kept next to shared headers.

## Question 021

### Question
How do you approach performance budgets per frame?

### Answer
Allocate milliseconds per pass, measure with GPU timestamps, track regressions in automated tests, and adjust quality dynamically to meet frame time targets.

## Question 022

### Question
What risks arise from fast math defaults when porting kernels?

### Answer
Results may differ from the original due to reassociation, approximate functions, and NaN handling changes. Disable fast math for verification runs and enable it selectively after confirming acceptable error.

## Question 023

### Question
How do you organize shader libraries in large Metal projects?

### Answer
Split shaders into multiple metallibs by feature, share headers, use dynamic libraries for common code where supported, and version libraries alongside host code.

## Question 024

### Question
How do you ensure accessibility and comfort in Metal-rendered apps?

### Answer
Respect system settings like Reduce Motion, avoid flashing effects, provide adjustable visual intensity, and ensure UI overlays remain accessible to VoiceOver.

## Question 025

### Question
What does a healthy Metal codebase look like to you?

### Answer
Shared, verified data layouts; offline-compiled shaders with binary archives; explicit and documented synchronization; profiling data; automated numeric and image tests; and clear separation of simulation, rendering, and platform code.
