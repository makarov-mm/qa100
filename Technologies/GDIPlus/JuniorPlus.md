# GDI+ — JuniorPlus

## Question 001

### Question
Why release owned graphics objects promptly in a desktop application?

### Answer
Bitmaps, graphics contexts, pens, and brushes can hold native resources. Dispose of objects the application owns when their work is complete.
