# OpenGL Middle Interview Questions

Implement multi-pass rendering and diagnose resource, sampling, and timing problems. Later-version features are identified in their questions or answers.

## Question 001

### Question
How do you make a std140 uniform block layout agree with CPU data?

### Answer
Compute offsets using std140 rules or query active members with `glGetActiveUniformsiv`, including offsets and array or matrix strides. A std140 array of 32-bit floats has a 16-byte stride, so copying a packed four-float C array into it gives the wrong layout. Use explicit padding and verify offsets against the linked program.

## Question 002

### Question
How does a uniform block binding connect a shader program to a buffer range?

### Answer
Obtain the block index from the linked program, assign it to an indexed binding point with `glUniformBlockBinding`, then attach a buffer range there with `glBindBufferRange`. The block index is program-specific. The range offset must meet `GL_UNIFORM_BUFFER_OFFSET_ALIGNMENT`, separately from the layout of members inside the block.

## Question 003

### Question
How do UBOs and shader storage buffers differ?

### Answer
Uniform blocks supply read-only data shared across invocations and are available in the 3.3 baseline. SSBOs are core in 4.3, support writable storage and a runtime-sized final array, and have different size limits and synchronization rules. Query implementation limits before choosing where to store a large light list.

## Question 004

### Question
How can you update dynamic vertices each frame without waiting on the preceding draw?

### Answer
For mutable buffer storage, re-specify the store with `glBufferData` and a null data pointer, then upload the full region needed for the new draw. The driver can keep the old allocation alive for queued commands. Old contents of the new store are undefined. Measure whether this reduces stalls compared with rotating distinct buffers.

## Question 005

### Question
When is `GL_MAP_UNSYNCHRONIZED_BIT` valid for streaming?

### Answer
It directs the implementation to skip synchronization before returning the mapping. The application must ensure that its writes cannot overlap pending GPU accesses, for example by allocating a fresh region or retiring one with a fence. Unmap an ordinary, nonpersistent mapping before issuing a draw that uses the buffer.

## Question 006

### Question
How would you measure a GPU pass without stalling every frame?

### Answer
Enclose the pass in a `GL_TIME_ELAPSED` query and collect its nanosecond result in a later frame after checking availability. Rotate query objects so a pending result is retained. Timing the CPU interval around `glDrawElements` mostly measures submission and any stalls encountered by that call.

## Question 007

### Question
Why can synchronous pixel readback cause a frame hitch?

### Answer
The CPU needs the result of earlier GPU rendering, so a client-memory `glReadPixels` can wait for completion and transfer. Reading into a pixel pack buffer allows later CPU access. Rotate buffers and check a fence before mapping an older one. Mapping immediately can reintroduce the same wait.

## Question 008

### Question
How do multiple render targets form a G-buffer?

### Answer
Attach images to several color attachments of an FBO, route fragment output locations with `glDrawBuffers`, and write attributes such as normals and roughness in a geometry pass. A lighting pass later samples them. Budget bandwidth by bytes per pixel and ensure output types match the attachment classes.

## Question 009

### Question
When does deferred lighting lose its advantage over forward rendering?

### Answer
A G-buffer trades material and depth bandwidth for evaluating lighting on visible samples. At high resolution, with few lights or expensive multisampling, the bandwidth can dominate. Transparent surfaces also need multiple layers of contribution, so many deferred renderers draw them in a separate forward pass.

## Question 010

### Question
How do you avoid sampling an image that is currently being written by the same draw?

### Answer
For an iterative blur, use distinct source and destination texture images, then swap their roles on the next pass. After an ordinary FBO draw, a subsequent ordered draw can sample the result with a different framebuffer configuration. Reading the same attached image during an overlapping draw creates a feedback hazard.

## Question 011

### Question
How do you resolve a multisampled off-screen color target in OpenGL 3.3?

### Answer
Bind the multisample FBO for reading and a single-sample FBO for drawing. Use `glBlitFramebuffer` with same-sized source and destination rectangles and compatible color formats, using `GL_NEAREST` for this resolve. Perform scaling or tone mapping in a separate pass and explicitly select the intended read and draw color buffers.

## Question 012

### Question
Where do sRGB decoding and encoding belong in a lighting pipeline?

### Answer
Use sRGB internal formats for encoded color textures so sampling decodes RGB to linear values. Perform lighting and blending in linear space. For an sRGB-capable destination, enabling `GL_FRAMEBUFFER_SRGB` encodes linear RGB on write and handles destination conversion for blending. Numeric data such as normals and roughness should retain its linear interpretation.

## Question 013

### Question
How would you preserve highlights brighter than display white?

### Answer
Accumulate scene lighting into a floating-point attachment such as `GL_RGBA16F` so values above one survive. Choose exposure and tone-map to the display range in a later pass, then apply the output transfer function once. Inspect the HDR attachment before changing exposure if highlights already appear clipped.

## Question 014

### Question
What causes z-fighting in a conventional perspective depth buffer?

### Answer
Nearly coincident surfaces can map to the same representable depth. With a conventional perspective projection, much of the precision lies near the near plane. A tiny near plane and distant geometry can make this worse. Move the near plane outward where feasible, remove coplanar duplicates, or use a controlled polygon offset for overlays.

## Question 015

### Question
How do you reconstruct a view-space position from a sampled depth value?

### Answer
Under the default lower-left convention, default NDC depth range, and default depth range mapping, map normalized screen UV and sampled depth from [0,1] to [-1,1]. Multiply the homogeneous vector (x, y, z, 1) by the inverse projection and divide by its resulting w. Match the precise projection, viewport, and depth convention used when rendering.

## Question 016

### Question
Why do shadow maps show acne or detached shadows?

### Answer
The light pass stores discretized depth. Reprojecting a visible point can produce a slightly different value for the same surface, giving false self-shadow. A modest bias or slope-scaled offset can help. Excessive bias detaches contact shadows. Inspect light-space coordinates, map resolution, and comparison direction before tuning bias.

## Question 017

### Question
How does percentage-closer filtering soften a shadow edge?

### Answer
Take several light-space depth comparisons around the projected receiver and average their visibility outcomes. With a comparison sampler, appropriate hardware filtering can combine comparison results. Filtering raw depth first and performing one comparison generally gives a different result.

## Question 018

### Question
How do tangent-space normal maps interact with mirrored UVs?

### Answer
Decode the map's RGB into signed components, then transform the tangent-space normal through a basis consistent with mesh generation. Mirrored charts can reverse handedness. A stored tangent sign can reconstruct the bitangent from the normal and tangent with the right orientation. Renormalize for lighting.

## Question 019

### Question
When do texture derivatives or explicit gradients matter?

### Answer
Implicit mip selection in a fragment shader uses neighboring invocations to estimate the texture-coordinate footprint. Derivatives can be undefined in non-uniform control flow. If different lanes take different material branches, compute gradients before the divergence and pass them to `textureGrad` where appropriate.

## Question 020

### Question
How does a compute dispatch cover an array whose length is not divisible by the work-group size?

### Answer
Compute shaders are core in 4.3. Dispatch the ceiling of the element count divided by the local size and guard the final partial group. For 130 floats and a local size of 64, three groups launch 192 invocations. Bind the SSBO at index 0 and set the uint uniform to 130.

```glsl
#version 430 core
layout(local_size_x = 64) in;
layout(std430, binding = 0) buffer Samples {
    float values[];
};
uniform uint sampleCount;

void main() {
    uint i = gl_GlobalInvocationID.x;
    if (i < sampleCount) {
        values[i] *= 2.0;
    }
}
```

Each live invocation owns one element. For an empty input the application can skip the dispatch.

## Question 021

### Question
Which memory barrier is needed when vertex fetch consumes values written by a compute shader?

### Answer
In OpenGL 4.3, select the barrier bit for the next consumer. Suppose the compute program above doubles a buffer of per-vertex values and the mesh VAO reads that same buffer as an attribute. With the compute bindings and uniforms already set, submit the work in this order.

```cpp
glUseProgram(computeProgram);
glDispatchCompute(3, 1, 1);  // 130 values, 64 invocations per group
glMemoryBarrier(GL_VERTEX_ATTRIB_ARRAY_BARRIER_BIT);
glUseProgram(drawProgram);
glBindVertexArray(meshVao);
glDrawArrays(GL_POINTS, 0, 130);
```

If the next shader reads the result through an SSBO, use `GL_SHADER_STORAGE_BARRIER_BIT` for that access. Combine bits when several kinds of consumer follow. No CPU readback is needed for either path.

## Question 022

### Question
What do `barrier()` and a second dispatch each accomplish for compute shaders?

### Answer
In a 4.3 compute shader, a work-group barrier lets invocations in that group rendezvous. For communication through shared memory, ensure all participating invocations reach the same barrier in valid control flow. There is no global rendezvous across work groups inside one dispatch. Implement a global second phase as a separate dispatch with an appropriate API memory barrier.

## Question 023

### Question
How can a small object-ID picking pass avoid ambiguous IDs?

### Answer
Render IDs to a single-sample integer color attachment such as `GL_R32UI` using an unsigned integer fragment output. Clear with the matching integer clear function and read using `GL_RED_INTEGER` and `GL_UNSIGNED_INT`. Reuse the scene's visibility rules and convert pointer coordinates to framebuffer pixels before readback.

## Question 024

### Question
How can a debug callback make intermittent API errors easier to locate?

### Answer
Debug output is core in 4.3 and can also be exposed by `KHR_debug`. Request a debug context for development, install a callback, label objects, and group commands by pass. Synchronous output can correlate a message with the generating call. Filter noisy messages and keep heavyweight logging outside performance measurements.

## Question 025

### Question
A pass renders black only after another feature has drawn. How do you find the state leak?

### Answer
Capture one working frame and one failing frame at the affected draw. Compare framebuffer attachments, draw-buffer selection, program, texture and sampler bindings, viewport, and depth, stencil, and color masks. Replace one suspect state with the known-good value, then move the fix to the pass setup that owns it.
