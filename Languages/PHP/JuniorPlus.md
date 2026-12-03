# PHP — JuniorPlus

## Question 001

### Question
How should a handler pass user-supplied values to a SQL statement?

### Answer
Use a prepared statement and bind data values through the database driver. Treat any selectable column or sort direction as a separate allowlisted choice.
