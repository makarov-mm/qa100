# Python — Senior

## Question 001

### Question
How do you keep a Python reference implementation independent from a production solver?

### Answer
Derive it from a separate formulation or analytic case, use small inspectable inputs, and test known limits. Translating the production code line by line can preserve the same error.
