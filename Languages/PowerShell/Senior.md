# PowerShell — Senior

## Question 001

### Question
What makes a deployment script safe to resume after a partial run?

### Answer
Inspect actual state before each change, keep versioned inputs, and verify postconditions. A rerun should handle an already-created resource without repeating an irreversible effect.
