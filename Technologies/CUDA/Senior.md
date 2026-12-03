# CUDA — Senior

## Question 001

### Question
How do you validate a faster parallel reduction that produces slightly different sums?

### Answer
Account for floating-point order, compare against a higher-precision reference, test cancellation cases, and define an error tolerance tied to the application.
