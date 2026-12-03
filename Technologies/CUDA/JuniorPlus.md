# CUDA — JuniorPlus

## Question 001

### Question
Why can transferring data dominate an otherwise fast kernel?

### Answer
A small computation may spend more time moving inputs and outputs than computing. Measure complete iterations as well as isolated kernel time.
