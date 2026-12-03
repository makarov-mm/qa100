# Model–View–ViewModel (MVVM) — Middle

## Question 001

### Question
How should a command behave during a long-running save?

### Answer
Expose progress and disable or safely handle repeated execution. Report completion or failure on the UI context that owns the bound state.
