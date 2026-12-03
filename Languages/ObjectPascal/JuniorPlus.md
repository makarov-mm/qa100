# Object Pascal (Delphi) — JuniorPlus

## Question 001

### Question
How can a Delphi procedure release an owned object if an exception occurs?

### Answer
After successful construction, wrap use in a try/finally block and call Free in finally. Establish who owns the object before adding manual cleanup.
