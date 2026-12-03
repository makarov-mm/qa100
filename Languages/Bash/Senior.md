# Bash — Senior

## Question 001

### Question
How would you test a Bash release script's failure handling?

### Answer
Run it in a temporary directory with controlled inputs and a deliberately failing dependency. Check its exit status, cleanup, and whether a previous successful release remains usable.
