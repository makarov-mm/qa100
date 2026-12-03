# Data Science — JuniorPlus

## Question 001

### Question
Why does a random train/test split give an optimistic result for some datasets?

### Answer
A model may see other records from the same person, household, or future period during training. Split by the unit and time horizon the deployed model must generalize to. For a forecast, keep test targets later than all training targets.

## Question 002

### Question
Why fit imputation and scaling only on training data?

### Answer
A median, mean, or scale estimated from the test set leaks its distribution into training. Fit every learned preprocessing step within each training fold, then apply those fitted values to validation or test rows. A pipeline helps enforce that sequence. [scikit-learn examples](https://scikit-learn.org/stable/common_pitfalls.html)

## Question 003

### Question
What does standardizing a feature do?

### Answer
Subtract the training mean and divide by the training standard deviation. A value of 15 from a feature with mean 10 and standard deviation 2.5 becomes 2. This changes scale, not distribution shape. Handle constant features separately.

## Question 004

### Question
When is one-hot encoding preferable to assigning integer category IDs?

### Answer
For an unordered feature such as payment method, many models would interpret integer codes as quantities or distances. One-hot features represent categories separately. Define behavior for unseen categories and monitor dimensionality when the vocabulary is large.

## Question 005

### Question
How do MAE and RMSE value large errors differently?

### Answer
For absolute errors of 0 and 4, MAE is 2 and RMSE is about 2.83. Squaring gives the large miss more influence. Use the loss pattern that reflects the decision, and report errors in the target's units.

## Question 006

### Question
How do you read a binary confusion matrix?

### Answer
Choose the positive class and identify true positives, false positives, false negatives, and true negatives. For a churn alert, a false positive triggers unnecessary outreach and a false negative misses a potential intervention. A good threshold depends on the costs and available capacity.

## Question 007

### Question
Why does averaging group rates sometimes give the wrong overall rate?

### Answer
Groups need weights based on their denominators. If one store converts 1 of 10 visitors and another converts 45 of 90, pooled conversion is 46/100 = 46%. The unweighted mean of 10% and 50% is 30%, which describes an equally weighted store average.

## Question 008

### Question
What does a frequentist 95% confidence interval mean?

### Answer
Under the sampling assumptions, about 95% of intervals constructed by the same procedure over repeated samples would contain the fixed parameter. One computed interval describes sampling uncertainty under those assumptions. It does not account for a biased sample frame.

## Question 009

### Question
What does a p-value quantify?

### Answer
Assuming the null model and the test assumptions, it is the probability of a test statistic at least as extreme as observed under the specified test. A small p-value is evidence against that model. It does not measure effect size or the probability that the null is true.

## Question 010

### Question
How do random assignment and random sampling serve different goals?

### Answer
Random assignment helps compare treatment groups by balancing confounders in expectation. Random sampling helps the selected people represent the target population. An experiment among volunteers can have a credible treatment comparison while leaving generalization to all customers uncertain.

## Question 011

### Question
What is a cohort retention table?

### Answer
Group users by a shared starting event, such as signup week, and measure return activity at equal ages since signup. Define what qualifies as active and which time zone applies. Leave an unobserved later week blank for new cohorts rather than recording zero returns.

## Question 012

### Question
Why does a dashboard need both event time and ingestion time?

### Answer
Event time describes when something happened. Ingestion time describes when the warehouse learned about it. A late mobile upload can change yesterday's activity count today. Use a documented cutoff and explain when earlier totals may be revised.

## Question 013

### Question
What does k-fold cross-validation estimate?

### Answer
Each fold serves as validation once while the remaining folds fit the model. Aggregated scores estimate generalization for the chosen splitting scheme. Preserve grouping or temporal order when ordinary shuffled folds would leak related information.

## Question 014

### Question
How do precision-recall curves help with a rare target?

### Answer
They show the trade-off between finding positives and the fraction of alerts that are correct as the threshold varies. Compare precision at the recall or alert budget the product needs. Precision changes with prevalence, so use a realistic evaluation population.

## Question 015

### Question
How would you interpret a linear regression coefficient of 3 for delivery distance?

### Answer
With distance measured in kilometers and duration in minutes, the fitted model predicts three additional minutes per additional kilometer, holding its other included features fixed. This is a conditional model association. A route change may alter traffic and several other variables at once.

## Question 016

### Question
How would you investigate an abrupt rise in daily signups?

### Answer
Check whether the rise appears in raw events, unique accounts, and downstream activation. Segment by source, app version, and geography, and inspect tracking changes or retried events. Validate a real demand shift before treating the number as product growth.
