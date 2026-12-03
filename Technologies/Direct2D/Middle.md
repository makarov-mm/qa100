# Direct2D — Middle

## Question 001

### Question
What should happen when a legacy Direct2D render target reports D2DERR_RECREATE_TARGET?

### Answer
Release target-dependent resources and rebuild them with the new target. Retain the logical scene needed to redraw.
