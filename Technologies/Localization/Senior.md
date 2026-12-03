# Desktop localization and input methods — Senior

## Question 001

### Question
How would you test localization in a custom renderer before release?

### Answer
Exercise real translated screens, glyph fallback, scaling, clipping, and IME composition. Include installed-build tests because fonts and resources can be missing from the package.
