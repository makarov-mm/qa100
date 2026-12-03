# Docker — Middle

## Question 001

### Question
Why might an application in a container fail to reach a service at localhost?

### Answer
Localhost refers to that container's network namespace. Use a reachable service address and check the network, port, and listener.
