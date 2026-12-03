# Metal — JuniorPlus

## Question 001

### Question
How does a compute encoder know which kernel to run?

### Answer
Set a compute pipeline state built from the intended function, bind the required resources, and dispatch an appropriate grid.
