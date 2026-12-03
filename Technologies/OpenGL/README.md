# OpenGL

100 interview questions and worked answers for desktop OpenGL. The baseline is OpenGL 3.3 Core with GLSL 330 core. Cards introducing newer features give the core version or extension in the answer. OpenGL ES and WebGL have different feature sets.

| Level | Questions | Practice |
| --- | ---: | --- |
| [Junior](Junior.md) | 25 | Trace a triangle from vertex data to the screen and diagnose a blank frame. |
| [JuniorPlus](JuniorPlus.md) | 25 | Configure texture sampling, lighting, transparency, and off-screen rendering. |
| [Middle](Middle.md) | 25 | Build multi-pass effects, measure GPU time, and synchronize compute output with a draw. |
| [Senior](Senior.md) | 25 | Design resource lifetimes, cross-context handoffs, capability fallbacks, and regression tests. |

### Reading paths

- **First triangle.** Start with the [vertex shader](Junior.md#question-005) and [fragment shader](Junior.md#question-006), then use the [mesh setup and draw](Junior.md#question-025).
- **Incorrect texture.** Compare the [shader interface](JuniorPlus.md#question-004), [mipmap completeness](JuniorPlus.md#question-007), and [upload row alignment](JuniorPlus.md#question-010).
- **Intermittent corruption.** Trace the [compute producer](Middle.md#question-020), the [vertex-fetch barrier](Middle.md#question-021), and [reuse of in-flight storage](Senior.md#question-004).

### Specifications

The [OpenGL 3.3 Core specification](https://registry.khronos.org/OpenGL/specs/gl/glspec33.core.pdf) defines the baseline pipeline and object state. The [GLSL 3.30 specification](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.3.30.pdf) covers the language used by the graphics shader examples.

For later core features, consult the [OpenGL 4.6 Core specification](https://registry.khronos.org/OpenGL/specs/gl/glspec46.core.pdf). The extension texts detail the synchronization rules for [persistent buffer storage](https://registry.khronos.org/OpenGL/extensions/ARB/ARB_buffer_storage.txt) and [framebuffer texture feedback](https://registry.khronos.org/OpenGL/extensions/ARB/ARB_texture_barrier.txt).
