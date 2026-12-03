# Transact-SQL (T-SQL) — Middle

## Question 001

### Question
How can a T-SQL procedure inspect transaction state after an error?

### Answer
Use TRY/CATCH and inspect XACT_STATE() inside the handler. A value of -1 indicates an active transaction that cannot be committed and requires rollback.
