# OpenGL Junior Interview Questions

Follow one triangle from CPU memory to a window. The examples use desktop OpenGL 3.3 Core and GLSL 330 core.

## Question 001

### Question
What does OpenGL provide, and what must the window system provide?

### Answer
OpenGL defines rendering commands, objects, and how they act on the current context. A platform API or a library such as GLFW creates a window and context and presents the rendered back buffer. Choosing a monitor or polling keyboard events belongs to the windowing layer.

## Question 002

### Question
What is a context, and when must it be made current?

### Answer
A context holds rendering state and gives a thread access to the GL implementation. Make it current on the rendering thread before loading context-dependent entry points or making rendering calls. A context can be current on at most one thread at a time.

## Question 003

### Question
Why does an old tutorial using `glBegin` fail in a core-profile application?

### Answer
Immediate mode and the fixed-function matrix stack belong to legacy OpenGL and are absent from the 3.3 core profile. A core renderer describes vertex data in buffers, selects a shader program, and issues a draw. Check the actual version and profile of the context when choosing examples.

## Question 004

### Question
Which parts of a simple triangle draw run on the CPU and which run on the GPU?

### Answer
The application prepares data, sets state, and submits a draw. In a hardware renderer, GPU work includes vertex processing, primitive assembly and rasterization, fragment shading, and framebuffer operations. The CPU can return from the draw call while that work is still queued.

## Question 005

### Question
What does the vertex shader produce for a triangle?

### Answer
For each vertex it processes, the shader writes a homogeneous clip-space position to `gl_Position`. It can also provide outputs such as color or texture coordinates for interpolation. This complete vertex shader takes a 2D position at attribute location 0.

```glsl
#version 330 core
layout(location = 0) in vec2 position;

void main() {
    gl_Position = vec4(position, 0.0, 1.0);
}
```

The three position components after promotion are x, y, and zero depth, with w set to one.

## Question 006

### Question
What is a fragment, and what can a fragment shader output?

### Answer
Rasterizing a primitive produces candidate contributions to framebuffer samples. The shader can compute a color or discard its contribution. Tests and blending affect what ultimately reaches the framebuffer. This fragment shader writes the same opaque color for every surviving contribution.

```glsl
#version 330 core
layout(location = 0) out vec4 outColor;

void main() {
    outColor = vec4(1.0, 0.5, 0.0, 1.0);
}
```

The output location selects a draw-buffer slot configured on the framebuffer.

## Question 007

### Question
How do clip space, normalized device coordinates, and window coordinates differ?

### Answer
The vertex shader writes clip coordinates. The pipeline clips primitives and divides x, y, and z by w to produce normalized device coordinates (NDC). The viewport maps x and y to window coordinates. For example, clip coordinates (1, 0, 0, 2) give NDC x = 0.5.

## Question 008

### Question
How do three positions in a buffer become one triangle?

### Answer
With a current linked program and a configured vertex array, `glDrawArrays(GL_TRIANGLES, 0, 3)` consumes three vertices starting at vertex 0. Groups of three form independent triangles. The count is a vertex count, so passing the number of floats would request too many vertices.

## Question 009

### Question
What does a vertex buffer object contain?

### Answer
A buffer stores bytes. When used as a vertex buffer, those bytes might hold interleaved positions, normals, and texture coordinates. Their interpretation comes from vertex attribute state. Uploading six floats does not by itself tell OpenGL whether they are three 2D positions or two 3D positions.

## Question 010

### Question
Which parts of a mesh setup does a vertex array object remember?

### Answer
A VAO stores attribute enables, formats, and the vertex buffer associations used to fetch attributes. It also stores the element-array buffer binding. The current program, textures, and uniforms are separate state, so binding a mesh VAO does not select its material.

## Question 011

### Question
How do stride and offset describe two interleaved attributes?

### Answer
For a record containing two 32-bit position floats followed by three color floats with no padding, adjacent records start 20 bytes apart. Both attributes use a 20-byte stride. Position starts at offset 0 and color at offset 8. For a C or C++ struct, use its actual size and member offsets.

## Question 012

### Question
What is the difference between setting up an attribute and enabling it?

### Answer
`glVertexAttribPointer` records how to fetch one attribute from the buffer bound to `GL_ARRAY_BUFFER` at that moment. `glEnableVertexAttribArray` enables per-vertex fetch for that location in the bound VAO. A disabled attribute uses a current generic attribute value, which can collapse all positions to the same point.

## Question 013

### Question
Why use indexed drawing for a quad?

### Answer
Two triangles can share four vertex records with indices 0, 1, 2, 0, 2, 3. `glDrawElements` takes six indices here. Sharing is possible only when the full set of per-vertex attributes agrees, so a texture seam may need two records with the same position.

## Question 014

### Question
What is the difference between compiling a shader and linking a program?

### Answer
Compilation checks an individual stage. Linking assembles stages into a program and checks interfaces and resource limits. Check `GL_COMPILE_STATUS` for each shader and `GL_LINK_STATUS` for the program, and read the appropriate info log on failure. Select the linked program with `glUseProgram` before drawing.

## Question 015

### Question
How does a uniform differ from a per-vertex attribute?

### Answer
A uniform supplies a common value to shader invocations using that program for a draw, such as a view-projection matrix. An enabled ordinary vertex attribute can vary with each vertex. To give each corner a different color in one triangle, supply a color attribute and pass it to the fragment shader.

## Question 016

### Question
Why update the viewport after resizing a window?

### Answer
The viewport maps normalized device coordinates into a rectangle of framebuffer pixels. Set `glViewport(0, 0, pixelWidth, pixelHeight)` for a full-size view and update the projection aspect ratio if needed. On a high-DPI display, framebuffer dimensions can differ from the window's logical dimensions.

## Question 017

### Question
How do you clear the screen to a chosen color?

### Answer
Set the stored clear color with `glClearColor` and call `glClear(GL_COLOR_BUFFER_BIT)` on the intended draw framebuffer. Setting the color alone does not write pixels. A scissor rectangle or color write mask can leave part of the target unchanged.

## Question 018

### Question
What is required for near opaque surfaces to hide farther ones?

### Answer
Use a framebuffer with a depth attachment, enable `GL_DEPTH_TEST`, and allow depth writes for opaque geometry. With the usual `GL_LESS` comparison and default depth range, clear depth to 1 before drawing the scene. The projection must map nearer geometry to smaller depth values for this convention.

## Question 019

### Question
How does back-face culling decide which triangles to skip?

### Answer
OpenGL classifies front faces by the winding of projected vertices. Counterclockwise is the default front-face convention. With `GL_CULL_FACE` enabled and `GL_BACK` selected, back-facing triangles are discarded. Reversing two indices reverses a triangle's winding.

## Question 020

### Question
What do model, view, and projection matrices each represent?

### Answer
The model matrix places an object in world space. The view matrix expresses the world relative to the camera. The projection matrix maps view coordinates to clip space. With column-vector GLSL math, `projection * view * model * position` applies the model transform first.

## Question 021

### Question
What do the coordinates of a `sampler2D` lookup represent?

### Answer
For an ordinary 2D texture, normalized coordinates span its image, with texel centers offset half a texel from the edges. Wrapping controls access beyond the edges and filtering selects or combines texels. The apparent vertical orientation depends on how image rows and mesh coordinates were supplied.

## Question 022

### Question
Why does a shader sampler receive a texture unit number?

### Answer
A sampler uniform refers to a unit where an appropriate texture is bound. For unit 2, select `GL_TEXTURE2`, bind the 2D texture, and set the sampler to integer 2 in the current program. The texture object's name and the enum value `GL_TEXTURE2` serve different roles from that integer.

## Question 023

### Question
What does swapping buffers do in a double-buffered window?

### Answer
Draw the frame into the back buffer, then ask the window system to present it. Swap behavior and pacing depend on the platform and swap interval. Redraw the contents needed for the next frame because preservation of the old back buffer is platform-dependent.

## Question 024

### Question
Which checks would you make first if clearing works but the first triangle is invisible?

### Answer
Check shader compile and link logs, the active program, the bound VAO, and the draw count. Use known clip-space positions, a constant fragment color, and a nonzero viewport. Temporarily disable culling, scissor, and depth testing to isolate state before adding lighting or textures.

## Question 025

### Question
How do you build a minimal core-profile draw using the two shaders above?

### Answer
With a current 3.3 core context, loaded functions, a valid drawable, and the linked program, create the mesh once. The sample uses the positions expected by the vertex shader.

```cpp
const GLfloat positions[] = {
    -0.5f, -0.5f,
     0.5f, -0.5f,
     0.0f,  0.5f
};
GLuint vao, vbo;
glGenVertexArrays(1, &vao);
glBindVertexArray(vao);
glGenBuffers(1, &vbo);
glBindBuffer(GL_ARRAY_BUFFER, vbo);
glBufferData(GL_ARRAY_BUFFER, sizeof(positions), positions, GL_STATIC_DRAW);
glVertexAttribPointer(0, 2, GL_FLOAT, GL_FALSE, 2 * sizeof(GLfloat), nullptr);
glEnableVertexAttribArray(0);
```

For each frame, bind the program and VAO, then call `glDrawArrays(GL_TRIANGLES, 0, 3)` after setting the viewport and clearing the target. Present through the window system. Delete the VAO, buffer, and program when finished while the context is still available.
