# Metal Shading Language (MSL) — JuniorPlus

## Question 001

### Question
How does a buffer index connect a Metal shader argument to application code?

### Answer
The shader declares an argument's buffer slot and the encoder binds the intended buffer at that index. Both sides must agree on layout and offset.
