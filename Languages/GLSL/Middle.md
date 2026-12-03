# GLSL — Middle

## Question 001

### Question
Why can a GLSL uniform block disagree with a host structure?

### Answer
The interface layout sets alignment and stride rules that can introduce padding. Verify member offsets and array strides against the host representation.
