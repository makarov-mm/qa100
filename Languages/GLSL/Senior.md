# GLSL — Senior

## Question 001

### Question
How do you isolate a precision problem shared by several shader variants?

### Answer
Reduce to one stage and a known input range, compare intermediate values with a reference, then test on representative implementations before changing the algorithm.
