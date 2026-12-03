# PostgreSQL — Senior

## Question 001

### Question
How would you rehearse PostgreSQL point-in-time recovery?

### Answer
Restore a suitable base backup and replay the required WAL through a chosen target. Verify both the desired business state and the time to restore service.
