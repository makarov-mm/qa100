# PowerShell — JuniorPlus

## Question 001

### Question
Why use -LiteralPath for a filename containing square brackets?

### Answer
It treats the supplied path literally. Parameters that interpret wildcard syntax may otherwise select a different item or fail to find the intended name.
