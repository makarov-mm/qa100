# Node.js — Senior

## Question 001

### Question
How would you distinguish event-loop blocking from a slow database?

### Answer
Measure event-loop delay, database timing, pool waits, and request traces over the same interval. A slow endpoint alone does not identify the bottleneck.
