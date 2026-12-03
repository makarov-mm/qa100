# PowerShell — Middle

## Question 001

### Question
How do you make a failed native build tool fail a PowerShell deployment step?

### Answer
Capture the tool's exit status in $LASTEXITCODE immediately and handle a nonzero result explicitly. A native process has its own exit-code contract.
