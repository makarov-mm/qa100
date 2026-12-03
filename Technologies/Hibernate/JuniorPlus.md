# Hibernate ORM — JuniorPlus

## Question 001

### Question
Why might a lazy association fail after a session closes?

### Answer
The association needs an active context to fetch data it has not loaded. Fetch or project the required data inside the appropriate transaction.
