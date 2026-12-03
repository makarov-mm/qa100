# Metal Shading Language (MSL) — Middle

## Question 001

### Question
How should a kernel handle a rounded-up grid size?

### Answer
Compare the thread's grid position with the logical bounds before accessing elements. For kernels using group barriers, keep barrier participation consistent.
