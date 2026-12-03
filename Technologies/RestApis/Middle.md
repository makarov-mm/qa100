# REST APIs and JSON — Middle

## Question 001

### Question
How can a client avoid overwriting a concurrent edit?

### Answer
Send a version or entity tag with the update and require it still to match. Return a conflict or precondition failure when the resource changed.
