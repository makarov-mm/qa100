# GDI+ — Middle

## Question 001

### Question
Why might a shape drawn once disappear after a window is uncovered?

### Answer
The window may repaint its client area. Keep the scene state and redraw from it during painting instead of relying on old screen pixels.
