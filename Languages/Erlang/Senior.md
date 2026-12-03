# Erlang — Senior

## Question 001

### Question
What evidence would justify changing process granularity in a BEAM simulation?

### Answer
Compare mailbox growth, scheduler utilization, frame latency, and message volume under the same entity count. Grouping entities can reduce messages while changing isolation and load distribution.
