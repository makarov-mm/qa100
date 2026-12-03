# OpenCL — Middle

## Question 001

### Question
How should an out-of-order queue handle a kernel that depends on a buffer upload?

### Answer
Make the kernel wait on the upload event or another valid dependency. Submission order alone is insufficient in an out-of-order queue.
