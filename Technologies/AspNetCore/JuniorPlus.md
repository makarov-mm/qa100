# ASP.NET Core — JuniorPlus

## Question 001

### Question
Why use a scoped dependency for request-specific data?

### Answer
A request scope gives consumers within one request the same scoped instance and separates different requests. Avoid capturing it in a longer-lived singleton.
