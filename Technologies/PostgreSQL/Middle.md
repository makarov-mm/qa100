# PostgreSQL — Middle

## Question 001

### Question
Why might a long-running transaction make cleanup harder?

### Answer
An old snapshot can keep row versions potentially visible, delaying reclamation. Inspect active transactions alongside vacuum statistics.
