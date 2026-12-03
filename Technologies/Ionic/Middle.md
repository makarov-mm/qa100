# Ionic — Middle

## Question 001

### Question
How should a hybrid app behave when connectivity disappears mid-request?

### Answer
Keep the user's input locally when appropriate and expose the pending state. Retry only when the operation has a safe duplicate-handling policy.
