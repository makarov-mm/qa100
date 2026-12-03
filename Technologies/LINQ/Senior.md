# LINQ — Senior

## Question 001

### Question
How do you diagnose a slow LINQ query backed by a database?

### Answer
Inspect the generated SQL, payload, round trips, and server plan for representative parameters. Confirm that a rewrite preserves null and grouping semantics.
