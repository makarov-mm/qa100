# ASP.NET Core — Middle

## Question 001

### Question
How should an endpoint handle cancellation during a database read?

### Answer
Propagate the request's cancellation token to cooperative operations and release resources on every path. Decide separately how to report partially completed writes.
