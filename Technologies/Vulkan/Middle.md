# Vulkan — Middle

## Question 001

### Question
How would you find a missing dependency between a compute pass and a draw?

### Answer
Identify the resource, producing access, and consuming stage. Inspect the barrier or semaphore and verify the data becomes visible before use.
