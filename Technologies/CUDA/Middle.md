# CUDA — Middle

## Question 001

### Question
What does occupancy tell you about a CUDA kernel?

### Answer
It describes resident active warps relative to the hardware maximum. Register and shared-memory use can limit occupancy, while actual speed also depends on memory traffic and instruction behavior.
