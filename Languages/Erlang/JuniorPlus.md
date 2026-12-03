# Erlang — JuniorPlus

## Question 001

### Question
What happens to an unmatched message in a selective receive?

### Answer
It stays in the mailbox while the receive searches for a matching message. Persistent unmatched traffic can grow the mailbox and increase search cost.
