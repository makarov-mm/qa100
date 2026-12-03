# WebGL — JuniorPlus

## Question 001

### Question
Why update canvas drawing-buffer dimensions and the viewport on resize?

### Answer
CSS display size can differ from the drawing buffer. Updating both avoids unintended stretching and keeps the viewport matched to the actual pixel dimensions.
