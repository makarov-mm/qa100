# MySQL — JuniorPlus

## Question 001

### Question
Why can primary-key width affect the space used by InnoDB secondary indexes?

### Answer
Secondary index records carry the primary-key values needed to locate clustered rows. A wide primary key can therefore enlarge several indexes.
