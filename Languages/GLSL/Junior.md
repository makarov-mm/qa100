# GLSL — Junior

## Question 001

### Question
What does a vertex shader write to gl_Position?

### Answer
It writes a homogeneous clip-space position. The pipeline uses it for clipping and the perspective divide before viewport mapping.
