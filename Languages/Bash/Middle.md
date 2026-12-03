# Bash — Middle

## Question 001

### Question
Why can a pipeline appear successful after its producer fails?

### Answer
By default Bash reports the last command's status for the pipeline. Enable pipefail when an earlier failing stage should affect the overall result and handle expected nonzero statuses.
