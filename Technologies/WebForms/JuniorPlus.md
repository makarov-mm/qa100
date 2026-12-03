# ASP.NET Web Forms — JuniorPlus

## Question 001

### Question
Why can rebinding a list on every Page_Load lose a user's choice?

### Answer
An unconditional bind can replace items or reset selection restored earlier in the lifecycle. Initialize on first load and rebind deliberately when the data changes.
