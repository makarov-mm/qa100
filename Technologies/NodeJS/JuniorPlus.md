# Node.js — JuniorPlus

## Question 001

### Question
Why can a CPU-heavy loop slow unrelated requests?

### Answer
Long synchronous JavaScript occupies the event loop, delaying callbacks for other requests even when their I/O has completed.
