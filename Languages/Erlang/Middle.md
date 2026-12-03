# Erlang — Middle

## Question 001

### Question
How can a simulation avoid mixing positions from different time steps?

### Answer
Tag messages with a tick number and assign ownership of each entity's current state. Advance the shared simulation step only when its required inputs are available.
