# Swift — JuniorPlus

## Question 001

### Question
When does a struct behave differently from a class on assignment?

### Answer
Assigning a struct copies its value semantics. Assigning a class reference makes both variables refer to the same instance, so later mutations may be visible through either reference.
