# TypeScript — Middle

## Question 001

### Question
Why validate JSON even if a TypeScript interface describes the response?

### Answer
Interfaces disappear at runtime. Parse the response as unknown and validate required fields before using it as a typed domain object.
