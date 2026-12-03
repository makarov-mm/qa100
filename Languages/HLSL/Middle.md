# HLSL — Middle

## Question 001

### Question
Why guard the last group of a compute dispatch?

### Answer
The dispatched thread count can exceed the element count when work-group sizes do not divide it evenly. Check the global index before accessing the resource.
