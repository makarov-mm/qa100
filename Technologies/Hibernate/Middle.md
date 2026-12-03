# Hibernate ORM — Middle

## Question 001

### Question
How do you diagnose N+1 queries in a Hibernate endpoint?

### Answer
Log the SQL and count statements as the number of parents grows. Select a fetch join, batch strategy, or projection suited to the response.
