# .NET — Middle

## Question 001

### Question
What needs extra testing when publishing with Native AOT?

### Answer
Exercise reflection-heavy features, serializers, and dynamically selected code paths in the published binary. Development builds may not expose trimming or ahead-of-time limitations.
