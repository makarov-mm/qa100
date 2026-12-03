# Swift — Senior

## Question 001

### Question
What should you verify before sharing a Swift data layout with a GPU shader?

### Answer
Compare field offsets, alignment, array stride, and scalar widths on both sides. A small buffer with deliberately distinct field values can reveal padding mistakes.
