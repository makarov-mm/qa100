# REST APIs and JSON — JuniorPlus

## Question 001

### Question
Why can an HTTP retry create duplicate orders?

### Answer
The server may have committed the first request before its response was lost. A stable operation key and a persisted outcome can make a retry safe.
