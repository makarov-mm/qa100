# CUDA — Junior

## Question 001

### Question
How do CUDA threads locate the element they should process?

### Answer
A kernel combines block and thread indices according to its layout. Guard the resulting index when the launch covers more elements than the input.
