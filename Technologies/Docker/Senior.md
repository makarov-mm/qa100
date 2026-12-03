# Docker — Senior

## Question 001

### Question
How would you verify that a release image is safe to roll back?

### Answer
Record the image digest and external configuration, then test startup with the current database schema and persisted volumes. An old binary may depend on an obsolete schema.
