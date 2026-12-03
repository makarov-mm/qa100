# Python — JuniorPlus

## Question 001

### Question
Why can a default argument of an empty list leak data between calls?

### Answer
Python evaluates the default once when defining the function. Use None as a sentinel and create a fresh list inside when each call needs its own collection.
