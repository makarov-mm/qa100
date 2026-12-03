# PHP — Middle

## Question 001

### Question
Why escape a stored value when rendering it into HTML?

### Answer
Storage does not establish that text is safe markup. Encode it for its output context so a person's name containing an ampersand or angle bracket displays as text.
