# Transact-SQL (T-SQL) — Senior

## Question 001

### Question
How would you diagnose one stored procedure that is fast for most tenants and slow for one?

### Answer
Compare input sizes, actual plans, estimates, and logical reads for representative tenant IDs. Test a targeted change across both common and extreme cases.
