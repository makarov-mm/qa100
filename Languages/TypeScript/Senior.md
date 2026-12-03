# TypeScript — Senior

## Question 001

### Question
How would you migrate a shared API type without breaking all frontend clients at once?

### Answer
Introduce a compatible representation, validate both versions at the boundary, and migrate callers before removing the old shape. Check runtime fixtures as well as compiler errors.
