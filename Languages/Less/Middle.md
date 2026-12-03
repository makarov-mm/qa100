# Less — Middle

## Question 001

### Question
How can nested rules unexpectedly increase selector specificity?

### Answer
Nesting can emit longer selectors containing multiple ancestor classes. Inspect the compiled selector and compare its specificity with the competing rule.
