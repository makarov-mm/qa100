# OpenGL JuniorPlus Interview Questions

Configure textures, transforms, lighting, and off-screen passes. Unless a question states otherwise, assume desktop OpenGL 3.3 Core.

## Question 001

### Question
Why can binding a different `GL_ARRAY_BUFFER` leave an existing mesh draw unchanged?

### Answer
In the 3.3 attribute API, `glVertexAttribPointer` captures the buffer association in the current VAO. A later bind alone changes the setup binding for future calls. To make that attribute pull from a new buffer, bind the VAO and the new buffer and issue the attribute pointer call again.

## Question 002

### Question
How do you draw part of an index buffer without copying it?

### Answer
Bind the mesh VAO with its element buffer and pass a byte offset as the last argument to `glDrawElements`. Starting at index 12 in an unsigned 16-bit index buffer means offset 24 bytes. The count remains the number of indices to consume, and the declared index type must match storage.

## Question 003

### Question
When is `glVertexAttribIPointer` required?

### Answer
Use it to feed integer shader inputs such as `uvec4` bone indices without a conversion to floats. A normalized eight-bit color bound through `glVertexAttribPointer` can instead map integer storage to floating-point color values from 0 to 1. Choose the function from the shader interface and the meaning of the stored data.

## Question 004

### Question
How would you pass UV coordinates from a vertex shader to a fragment shader?

### Answer
Declare matching outputs and inputs for the linked stages. Default smooth interpolation accounts for perspective, so an oblique textured surface retains the intended mapping. This pair uses GLSL 330 core and a sampler configured by the application.

```glsl
#version 330 core
layout(location = 0) in vec3 position;
layout(location = 1) in vec2 uv;
uniform mat4 clipFromModel;
out vec2 texCoord;

void main() {
    texCoord = uv;
    gl_Position = clipFromModel * vec4(position, 1.0);
}
```

The fragment stage samples at the interpolated coordinates.

```glsl
#version 330 core
in vec2 texCoord;
uniform sampler2D albedo;
layout(location = 0) out vec4 outColor;

void main() {
    outColor = texture(albedo, texCoord);
}
```

The vertex data must supply locations 0 and 1, and the selected unit must have a complete 2D texture.

## Question 005

### Question
What can make a uniform location equal to −1?

### Answer
The name can be wrong, the linker may have eliminated an unused uniform, or the uniform may be a member of a named block accessed another way. Query locations after successful linking and cache them per linked program. Updating location −1 with `glUniform` is ignored, which can hide a typo.

## Question 006

### Question
What happens to uniform state when a program is successfully relinked?

### Answer
The link establishes a new executable and uniform interface. Default-block uniform values are reinitialized to their link-time initial values and old numeric locations cannot be assumed valid. Re-query locations and reapply application-controlled parameters and sampler assignments.

## Question 007

### Question
Why does a new 2D texture with only level zero sometimes sample incorrectly?

### Answer
The default minification filter requires mipmaps. With the default level range, a texture larger than 1×1 with only its base image defined can be incomplete. Generate a full mip chain or use a minification filter such as `GL_LINEAR` that uses the base level alone. Check any bound sampler object too.

## Question 008

### Question
What is the difference between magnification and minification filtering?

### Answer
Magnification occurs when a texel covers more than a screen pixel. Nearest or linear sampling controls the close-up appearance. During minification, one pixel can cover many texels. Mipmaps provide prefiltered lower-resolution levels and trilinear filtering blends between adjacent levels to reduce transitions.

## Question 009

### Question
What changes when a sampler object is bound to a texture unit?

### Answer
Its sampling parameters, such as wrap mode and minification filter, are used for that unit in place of the texture's corresponding parameters. The texture still supplies the images. Two units can sample the same image storage using different filtering or wrap settings.

## Question 010

### Question
Why might an RGB image look diagonally scrambled after upload?

### Answer
For unsigned-byte RGB, a 5-pixel-wide row has 15 bytes. With the default `GL_UNPACK_ALIGNMENT` of 4, OpenGL expects the next row at byte 16. For tightly packed rows use alignment 1 during upload, then restore the expected pixel-store state. Also account for any row stride supplied by the decoder.

## Question 011

### Question
How do the internal format and upload format of a texture differ?

### Answer
In `glTexImage2D`, the internal format describes the GPU image's storage and interpretation. The external format and type describe the supplied pixel layout. For example, an `GL_SRGB8_ALPHA8` texture can receive `GL_RGBA` unsigned bytes. Choose a linear internal format for non-color data such as normals.

## Question 012

### Question
How do orthographic and perspective projections affect apparent size?

### Answer
In an orthographic projection a fixed width in view space maps to the same width on screen at different depths. Perspective projection makes distant objects smaller through the clip-space w and perspective divide. Use an orthographic UI projection for pixel-oriented layouts and perspective for a camera viewing a 3D scene.

## Question 013

### Question
Why does a camera view matrix contain the inverse of the camera's world transform?

### Answer
Scene positions must be expressed relative to the camera. Moving the camera two units to the right makes stationary objects appear two units farther left in view space. Build the view from the inverse pose and ensure the projection uses the same coordinate convention.

## Question 014

### Question
Why transform normals differently from positions under nonuniform scaling?

### Answer
A transformed normal must remain perpendicular to transformed surface tangents. Use the inverse transpose of the invertible 3×3 linear part of the transform into the lighting space, then normalize. A translation does not affect a direction. A singular scale needs separate treatment because the inverse does not exist.

## Question 015

### Question
How do you compute the diffuse term for a directional light?

### Answer
Express the surface normal and the direction toward the light in the same space, normalize both, and use `max(dot(N, L), 0.0)`. The clamp prevents a rear-facing light from adding negative illumination. If the light stores the direction its rays travel, reverse that direction for L.

## Question 016

### Question
How should standard source-over blending be set up for straight-alpha RGB?

### Answer
For ordinary straight-alpha color, enable blending and use source alpha and one minus source alpha for RGB. Red with alpha 0.25 over an opaque blue background gives RGB (0.25, 0, 0.75) in linear space. If destination alpha matters, use separate alpha factors `GL_ONE` and `GL_ONE_MINUS_SRC_ALPHA` to accumulate it correctly.

## Question 017

### Question
Why do transparent objects often need a separate drawing pass?

### Answer
Draw opaque surfaces first with depth testing and writes. For ordinary source-over transparency, draw translucent surfaces back to front with depth testing still on and depth writes disabled, then restore the depth mask. Object-level sorting can still fail for intersecting surfaces whose correct order varies per pixel.

## Question 018

### Question
How would you use a scissor rectangle to clear only one UI panel?

### Answer
Enable `GL_SCISSOR_TEST`, set `glScissor(x, y, width, height)`, then clear the intended buffers. With default desktop coordinates the rectangle is measured in framebuffer pixels from the lower left. Convert top-left UI coordinates and scale for high DPI. A viewport alone does not constrain a clear.

## Question 019

### Question
How can the stencil buffer represent a mask for a later draw?

### Answer
Use a framebuffer with stencil storage, clear stencil with an enabled write mask, and first draw the mask shape with a stencil operation that writes a reference value on the desired samples. In the next draw, require that value with `glStencilFunc` and disable stencil writes. Color and depth settings for each pass must match the intended mask.

## Question 020

### Question
What distinguishes a framebuffer object from its attachments?

### Answer
The FBO describes where rendering reads and writes go. Attached texture images or renderbuffers hold the pixel data. A texture attachment can later be sampled in another pass. A renderbuffer is suitable for a depth or multisample target that need not be sampled as a texture.

## Question 021

### Question
What should you check when an off-screen framebuffer is incomplete?

### Answer
Inspect `glCheckFramebufferStatus` on the framebuffer you configured. Check that the selected mip level has storage, the format suits the attachment, and sample counts agree. For a depth-only 3.3 FBO, set draw and read buffers to `GL_NONE`. A complete FBO still needs an appropriate viewport when drawing.

## Question 022

### Question
What changes when rendering to a half-resolution texture and then to the window?

### Answer
Bind the off-screen framebuffer and set its pixel-sized viewport. On the next pass select the window framebuffer, restore its viewport, and sample the off-screen texture. The viewport is context state and remains at half size until changed. Resize both the texture storage and any matching depth attachment when needed.

## Question 023

### Question
How can one draw call render many copies of a mesh?

### Answer
Use an instanced draw such as `glDrawElementsInstanced`. A vertex attribute with divisor 1 advances once per instance, which can supply a transform or color. Per-vertex mesh attributes keep divisor 0. A matrix occupies multiple attribute locations, each needing its own format and divisor.

## Question 024

### Question
What does multisample antialiasing resolve, and which artifacts can remain?

### Answer
MSAA stores coverage and depth at multiple sample positions, improving polygon edges when resolved to a single image. Default fragment shading can be shared across covered samples of a primitive, so high-frequency texture or specular detail can still shimmer. Check that the render target actually has multisample storage.

## Question 025

### Question
How would you debug a textured mesh that renders as a flat silhouette?

### Answer
Replace the lookup with a constant color to confirm geometry, then display UVs as color to inspect attribute fetch and interpolation. Bind a known checkerboard and check the sampler unit, image level, and minification filter. Change one input at a time so an orientation issue stays distinguishable from missing texture storage.
