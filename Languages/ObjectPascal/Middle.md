# Object Pascal (Delphi) — Middle

## Question 001

### Question
Why move numerical logic out of a form event handler?

### Answer
A function operating on explicit inputs can run without a window or message loop. Both the form and an automated reference test can then call it.
