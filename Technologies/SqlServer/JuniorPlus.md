# Microsoft SQL Server — JuniorPlus

## Question 001

### Question
Why can a nonclustered index still require lookups?

### Answer
It may identify matching rows without containing all requested columns. Retrieving the missing values from base rows adds work per match.
