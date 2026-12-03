# ASP.NET Web Forms — Middle

## Question 001

### Question
Why does a dynamically created control need a stable ID across postbacks?

### Answer
The framework must match incoming state and events to the same control in the reconstructed tree. Recreate it early enough with consistent identity.
