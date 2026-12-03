# XAML — JuniorPlus

## Question 001

### Question
Where does a typical WPF binding look for its source?

### Answer
Without an explicit source it uses the element's DataContext, which commonly propagates from its parent. Inspect the actual context when a property path appears empty.
