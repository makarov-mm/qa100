# Internet Information Services (IIS) — Senior

## Question 001

### Question
How do you diagnose an IIS deployment that works locally but fails in production?

### Answer
Trace the request through the site binding and worker process, then verify runtime availability, filesystem access, and application logs under the pool identity.
