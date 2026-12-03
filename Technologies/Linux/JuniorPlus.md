# Linux — JuniorPlus

## Question 001

### Question
Why can a service read a file in a shell but fail when started automatically?

### Answer
Its user, environment, working directory, or parent-directory permissions may differ. Inspect the running service's actual configuration.
