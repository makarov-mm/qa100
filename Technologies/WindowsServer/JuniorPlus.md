# Windows Server — JuniorPlus

## Question 001

### Question
Why might a service fail to open a file that a developer can open?

### Answer
Its identity, working directory, or network credentials can differ from an interactive session. Test using the service's effective context.
