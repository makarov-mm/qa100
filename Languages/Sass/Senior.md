# Sass and SCSS — Senior

## Question 001

### Question
How would you detect a Sass refactor that changes generated CSS behavior?

### Answer
Compare generated selectors, rule order, and resulting computed styles on representative components. Equal design-token values alone do not guarantee the same cascade.
