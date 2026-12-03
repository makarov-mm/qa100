# Docker — JuniorPlus

## Question 001

### Question
Why use a volume for data that must survive replacing a container?

### Answer
A container's writable layer belongs to that instance. A separately managed volume can be mounted into the replacement.
