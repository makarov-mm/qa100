# Elixir — Senior

## Question 001

### Question
When might one GenServer become a bottleneck for a numerical simulation?

### Answer
A single process handles its callbacks sequentially. Measure queue growth and step latency, then partition independent work while keeping the tick boundary explicit.
