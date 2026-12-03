# Bash — Junior

## Question 001

### Question
Why quote a variable expansion used as a path?

### Answer
Double quotes keep the expanded value together, including spaces, and prevent pathname expansion. An unquoted expansion can turn one input into multiple arguments.
