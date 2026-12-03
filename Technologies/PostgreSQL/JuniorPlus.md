# PostgreSQL — JuniorPlus

## Question 001

### Question
Why can two SELECT statements in a READ COMMITTED transaction see different results?

### Answer
Each statement obtains a new snapshot. A concurrent commit between them can change the rows or values visible to the second statement.
