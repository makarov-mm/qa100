# Direct3D 12 (DirectX 12) — Middle

## Question 001

### Question
When can a frame allocator reuse memory referenced by a submitted command list?

### Answer
Only once the queue has completed the work that references that memory. Track completion with a fence before recycling it.
