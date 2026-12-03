# Elixir — Middle

## Question 001

### Question
How can a GenServer serialize updates to simulation settings?

### Answer
Give the process ownership of the settings and apply updates in its callbacks. Return immutable snapshots to readers and decide when the solver adopts a new configuration.
