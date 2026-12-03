# Transact-SQL (T-SQL) — JuniorPlus

## Question 001

### Question
Why does TOP need ORDER BY for a reproducible top-ten report?

### Answer
TOP limits the row count. An explicit sort defines the ranking, and a unique tie-breaker makes selection at the boundary deterministic.
