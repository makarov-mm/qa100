# LINQ — Middle

## Question 001

### Question
Why can a method work on IEnumerable but fail in an IQueryable query?

### Answer
A query provider must translate its expression tree to the target system. A normal .NET method may have no translation there.
