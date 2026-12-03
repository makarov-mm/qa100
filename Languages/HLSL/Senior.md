# HLSL — Senior

## Question 001

### Question
How do you test agreement between HLSL data layout and host-side packing?

### Answer
Upload distinctive values to each field and verify shader reads, using reflection and buffer inspection to identify offset, stride, or matrix convention mismatches.
