# ASP.NET MVC (.NET Framework) — Middle

## Question 001

### Question
How can you avoid accepting unintended fields during a form update?

### Answer
Bind a dedicated input model, validate it, and copy only permitted changes to the domain object. Treat hidden form fields as client-controlled.
