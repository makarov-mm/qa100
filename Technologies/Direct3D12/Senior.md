# Direct3D 12 (DirectX 12) — Senior

## Question 001

### Question
How would you diagnose corruption that appears only with several frames in flight?

### Answer
Trace command allocators, descriptors, and upload ranges to their last GPU use. Reproduce under extra GPU delay and verify fence-based reclamation.
