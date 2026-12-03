# OpenGL Senior Interview Questions

Reason about synchronization, renderer architecture, portability, and measured performance. Each scenario asks for the guarantee or observation that would justify a design decision.

## Question 001

### Question
How would you design a desktop renderer that supports a 3.3 core minimum and an optional 4.5 path?

### Answer
Build a capability record from the actual context version, extension strings, loaded entry points, and relevant limits. Select complete feature paths at startup. For example, use bind-to-edit operations on 3.3 and direct state access where supported. Exercise the minimum path on a genuine restricted configuration as part of release testing.

## Question 002

### Question
What does direct state access simplify, and which state still matters for drawing?

### Answer
Core 4.5 functions such as `glCreateBuffers` and `glNamedBufferStorage` configure objects by name and reduce accidental edits through stale bindings. A draw still uses context state such as the active program, bound VAO and framebuffer, and depth or blend configuration. Keep pass setup explicit even when resource creation uses DSA.

## Question 003

### Question
How would you specify the contract of a render pass so optional effects can be reordered?

### Answer
Declare the input images and buffers, output attachments and subresources, dimensions, sample counts, clear or preservation requirements, and depth or blend policy. Infer dependencies before scheduling passes and detect illegal feedback. Test by disabling a neighboring pass and checking that the remaining pass still establishes every state it relies on.

## Question 004

### Question
How would you build a persistently mapped upload ring that survives GPU lag?

### Answer
Persistent mapping is core in 4.4 or available through `ARB_buffer_storage`. Allocate and map storage with compatible write and persistent flags. Assign each submission a non-overlapping byte range and place a fence after its last consuming command. On wraparound, reclaim only signaled ranges. Under pressure, wait, grow within budget, or defer the upload.

## Question 005

### Question
Which guarantees do coherent mapping, explicit flushing, and fences provide?

### Answer
For a CPU-written persistent mapping, coherent access makes completed CPU writes visible to subsequent GL commands without a range flush. With a non-coherent mapping, use explicit-flush mapping and flush modified ranges before submitting their consumers. In both paths, an in-flight GPU reader may still need the old bytes. A fence after the last read tells the allocator when it can recycle them.

## Question 006

### Question
How do you read GPU-written results through a persistent CPU mapping?

### Answer
On the 4.4 buffer-storage path, use storage and mapping flags that permit reading. For a non-coherent persistent mapping, issue `glMemoryBarrier(GL_CLIENT_MAPPED_BUFFER_BARRIER_BIT)` after the server writes, then fence and wait for completion before reading the mapped bytes. Coherence removes that visibility barrier requirement, but the CPU still needs evidence that the GPU has finished.

## Question 007

### Question
How do `glFlush`, `glFinish`, a fence, and a memory barrier differ?

### Answer
Flush pushes queued work toward execution. Finish waits for all preceding commands in that context to complete. A fence identifies a point whose completion a client or another GL command stream can wait for. A memory barrier specifies visibility and ordering for particular classes of memory access, such as vertex fetch after shader stores. Choose from the producer, consumer, and ownership transition.

## Question 008

### Question
How would you upload a texture on a worker context and consume it on the render context?

### Answer
Create contexts in a share group and keep each current on its owning thread. Upload on the producer, insert a fence, flush the producer context, and publish the handle and sync object through a thread-safe CPU handoff. On the consumer, issue `glWaitSync` before rebinding and using the shared texture. Reuse or delete the sync only after all intended waits have been issued.

## Question 009

### Question
Which objects or state would you duplicate per context in a shared renderer?

### Answer
Texture, buffer, and program objects can be shared within a compatible share group. VAOs and FBOs are context-local containers, so recreate their associations in each context. Keep current bindings and the renderer's state cache per context too. A numeric object name alone cannot identify a context-local container across contexts.

## Question 010

### Question
How would you hot-reload shaders while keeping a working renderer after a failed edit?

### Answer
Build and link a separate candidate program. Check its info logs, required inputs, output types, uniform blocks, and resource bindings against the material contract. Initialize the candidate's uniforms and switch at a controlled frame boundary only after validation. On failure retain the last good program and identify the edited stage and variant in the diagnostic.

## Question 011

### Question
How do you prevent a renderer's state cache from diverging from actual OpenGL state?

### Answer
Route state changes through one owner per context. At an external UI or plugin boundary, restore a documented contract or invalidate the affected cached entries before the next internal draw. Verify selected state at debug boundaries and compare captures when ordering changes reveal a discrepancy. Querying every binding on every draw adds avoidable overhead.

## Question 012

### Question
How do you tell whether a slow frame is CPU submission-bound or GPU-bound?

### Answer
Measure CPU update, submission, and present separately and collect delayed GPU timer queries for passes. Many cheap draws with a long CPU submission interval suggest driver or application overhead. GPU pass time that falls sharply at half resolution suggests pixel-related work. Control swap interval, warm-up, and scene content before interpreting either experiment.

## Question 013

### Question
What should you measure before adopting multi-draw indirect for a scene?

### Answer
Core 4.3 multi-draw indirect can submit many draws sharing compatible state through a command buffer. Measure CPU submission, command generation, culling, GPU time, and changes in material ordering. In indexed indirect commands `firstIndex` counts index elements, whereas the `glDrawElements` pointer offset is in bytes. Test with nonzero offsets to catch layout mistakes.

## Question 014

### Question
A compute pass writes both a draw command and visible-instance IDs. What must happen before the indirect draw?

### Answer
For a 4.3 path, dispatch culling, then use `glMemoryBarrier` with `GL_COMMAND_BARRIER_BIT` for indirect command fetch. Add `GL_SHADER_STORAGE_BARRIER_BIT` if the vertex shader reads IDs through an SSBO, or the vertex-attribute barrier bit for attribute fetch. Bound the number of generated entries by capacity and make the empty-scene command valid.

## Question 015

### Question
How would you choose between forward, deferred, and clustered forward lighting?

### Answer
Measure visible surface complexity, light overlap, transparency, MSAA requirements, and bandwidth on target hardware. Deferred lighting can amortize lighting over visible samples but adds G-buffer traffic. Clustered forward limits per-fragment light lists and can handle translucent shading directly, at the cost of list construction. Test high-overlap scenes and define overflow behavior.

## Question 016

### Question
How do you estimate the memory and bandwidth cost of a new render target?

### Answer
A 1920×1080 `GL_RGBA16F` attachment uses eight nominal bytes per pixel, about 15.8 MiB for one single-sample level. Four samples raise nominal sample storage to about 63.3 MiB. Add resolve targets, history, and mips as applicable. Estimate pass reads and writes separately, then measure hardware traffic because compression, tiling, and caches change it.

## Question 017

### Question
When does reversed-Z improve depth precision, and what must be changed together?

### Answer
A floating-point depth buffer paired with a reversed perspective mapping and zero-to-one clip depth can substantially improve precision at distance. On a 4.5 core path select `GL_ZERO_TO_ONE` with `glClipControl`, construct the matching projection, clear depth to 0, and compare with `GL_GREATER` for ordinary opaque draws. Audit reconstruction, sky depth, shadow comparisons, and depth-pyramid reduction independently.

## Question 018

### Question
When is an in-place texture feedback algorithm legal, and when would you use ping-pong targets?

### Answer
With core 4.5 or `ARB_texture_barrier`, a draw can read and write disjoint texel sets of an attached texture if the full sampling footprint stays disjoint. A narrower exception allows one fragment to read its own destination texel once and write it once, with no overlapping fragments. To sample writes from a previous draw while the texture remains attached, separate the draws with `glTextureBarrier`. A neighborhood blur should use separate source and destination images because fragments can overwrite values their neighbors still need. [Texture barrier specification](https://registry.khronos.org/OpenGL/extensions/ARB/ARB_texture_barrier.txt)

## Question 019

### Question
How would you design screenshots or video capture without blocking the render thread on each frame?

### Answer
Resolve multisample output if needed, select the intended read framebuffer, then enqueue readback into a ring of pixel pack buffers. Associate each with a fence and map completed transfers later. Preserve pack stride, image orientation, and color encoding in the encoder handoff. Decide whether capture may drop frames if the consumer falls behind.

## Question 020

### Question
Why can a GPU capture and an ordinary release run give different timings?

### Answer
Capture tools can add synchronization, change resource lifetimes, or serialize parts of the workload. Use a capture to inspect ordering and resources, then confirm timing with delayed queries in representative release runs. Record resolution, driver, GPU, and frame-pacing conditions, and compare distributions over repeatable frames.

## Question 021

### Question
How would you design visual regression tests that work across drivers?

### Answer
Use deterministic inputs and record dimensions, formats, pass settings, and intended reference images. Test integer IDs or known clear values exactly where exactness is required. For shaded images define tolerances tied to visible error and inspect difference images. Cover more than one implementation and use analytic probes for depth and color-space conventions.

## Question 022

### Question
How would you recover from loss of an OpenGL context in an application that supports reset notification?

### Answer
Where robustness/reset notification is supported and requested, detect a reset using the supported status mechanism. Stop normal submission, coordinate recovery of affected contexts with the platform, and recreate resources from durable CPU assets or recipes. Rebuild context-local containers and invalidate old handles and caches. Exercise recovery while uploads and captures are pending.

## Question 023

### Question
How do you manage resource deletion when C++ wrappers can outlive a render context?

### Answer
Assign objects to a context or share group and queue destruction where a compatible context is current. Drain context-local objects before tearing down their owner. Keep wrapper lifetime, GL name validity, and completion of prior GPU use distinct. A delete call can retire a name while GL retains storage referenced by queued work.

## Question 024

### Question
How would you diagnose intermittent corruption that disappears when `glFinish` is added?

### Answer
Identify the first corrupted resource in a capture or deterministic stress case. Trace every writer, reader, byte range or image level, and the frame when storage is reused. Check fences for CPU/GPU ownership and the correct barrier bits for shader-written data. Increase artificial GPU lag to reproduce the bug and verify a targeted fix without the global wait.

## Question 025

### Question
What evidence would justify shipping a new rendering path over the existing one?

### Answer
Define visual acceptance, frame-time percentiles, memory budget, and the supported hardware matrix. Compare both paths on the same scenes, including resize, transparency, heavy overdraw, and streaming pressure. Record drivers and reproducible failures, keep a capability-based fallback, and verify that the fallback renders correctly when the advanced feature is unavailable.
