# OpenCL — Senior

## Question 001

### Question
How would you choose work-group sizes across different OpenCL devices?

### Answer
Query device and kernel limits, benchmark representative sizes, and test boundary handling. Keep a correct fallback for implementations with different resource limits.
