# ASP.NET Web Forms — Senior

## Question 001

### Question
How could you replace one Web Forms workflow without rewriting the whole application?

### Answer
Extract the business operation from page events, cover it with tests, and put the new entry point alongside the old one until users can switch safely.
