# Internet Information Services (IIS) — Middle

## Question 001

### Question
Why can an application lose in-process state after deployment?

### Answer
A worker recycle or application restart can discard memory. Store state that must survive outside the worker process.
