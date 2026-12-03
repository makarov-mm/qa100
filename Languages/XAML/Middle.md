# XAML — Middle

## Question 001

### Question
Why can a WPF list show new items but fail to update a property on an existing item?

### Answer
Collection change notifications describe membership. Each item must also notify bindings about its own property changes when the UI should update.
