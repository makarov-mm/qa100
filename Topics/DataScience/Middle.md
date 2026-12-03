# Data Science — Middle

## Question 001

### Question
What is the estimand in an experiment on onboarding emails?

### Answer
It is the quantity the study aims to estimate. For example, the difference in seven-day activation probability caused by assigning the new email to eligible new users. Specify the population, treatment, comparator, unit, outcome, and window before looking at results.

## Question 002

### Question
Why can analyzing only users who opened an experimental email bias the comparison?

### Answer
Opening happens after assignment and may depend on the subject line or user motivation. Restricting analysis to openers can destroy the balance from randomization. Analyze by assignment for the intent-to-treat effect; an effect among users induced to open needs extra assumptions.

## Question 003

### Question
How does the unit of randomization affect uncertainty estimates?

### Answer
If whole stores receive a treatment, customers within a store share the same assignment and conditions. Treating every purchase as independently randomized understates uncertainty. Analyze at the store level or use a cluster-aware method, and plan power around the number and size of stores.

## Question 004

### Question
What is sample ratio mismatch in an A/B test?

### Answer
The observed split deviates from the allocation expected from random assignment beyond ordinary sampling variation. Investigate eligibility filters, assignment, logging loss, and duplicate counts by variant. A mismatch can indicate selection bias that invalidates a treatment comparison.

## Question 005

### Question
How would you plan experiment size and duration?

### Answer
Choose a primary metric, minimum effect worth detecting, baseline variability, significance level, and target power. Estimate sample size for the actual unit and design, then convert it to time using eligible traffic. Allow enough time for delayed outcomes and cyclical behavior.

## Question 006

### Question
Why is repeatedly checking an ordinary fixed-horizon significance test a problem?

### Answer
Stopping at the first favorable result gives noise repeated opportunities to cross the threshold, inflating the false-positive rate. Precommit to the analysis horizon or use a sequential design with valid stopping rules. A safety stop can have separate predefined criteria.

## Question 007

### Question
How would you estimate uncertainty in revenue per user by bootstrap?

### Answer
Resample users with replacement and carry each sampled user's complete revenue history for the window. Recompute the metric for each replicate and form an interval from the resulting distribution using a suitable method. Resampling purchases independently changes the unit and can understate variation.

## Question 008

### Question
What is Simpson's paradox, and how should you investigate it?

### Answer
An aggregate relationship can reverse within subgroups when their mix differs. A treatment group containing more low-converting markets can look worse overall even if it converts better in every market. Check group sizes, assignment, and the target population before choosing an adjusted summary.

## Question 009

### Question
How do you build point-in-time-correct features for a historical prediction?

### Answer
For each prediction time, include only facts already available to the scoring system then. Track availability or ingestion time as well as event time. An invoice backdated to Monday but uploaded on Wednesday cannot inform a Tuesday prediction.

## Question 010

### Question
How does rolling-origin backtesting work?

### Answer
Choose several past forecast dates. Train or update using information available at each date and score the same horizon required in production. Fit transformations separately per origin and report errors by horizon and season so one easy period does not dominate.

## Question 011

### Question
When can missing data bias an estimate despite a large sample?

### Answer
If high-spending customers are less likely to report income, observed complete cases may systematically differ from the target group. Examine missingness by observed characteristics and data collection path. Choose imputation or weighting under explicit assumptions and test sensitivity to plausible unobserved values.

## Question 012

### Question
How do calibration and discrimination differ?

### Answer
Discrimination measures how well scores rank positives above negatives. Calibration measures whether cases assigned probability 0.2 have an event frequency near 20%. A monotonic score transformation can preserve ranking while changing calibration and expected cost under a fixed decision threshold.

## Question 013

### Question
How would you choose a threshold with explicit false-positive and false-negative costs?

### Answer
For each candidate threshold on validation data, compute false positives times their cost plus false negatives times theirs. Include review capacity or expected benefit if applicable. Confirm the selected threshold on separate data with realistic prevalence and inspect costs by segment.

## Question 014

### Question
How can regularization help with multicollinearity, and what remains uncertain?

### Answer
When predictors move together, many coefficient combinations give similar predictions. Ridge regression can stabilize predictions by shrinking coefficients. Individual coefficient interpretations may remain sensitive to feature choice; predictive stability does not identify a causal effect.

## Question 015

### Question
What is right censoring in a time-to-event dataset?

### Answer
At the observation cutoff, some users have not yet churned, so their event time is known only to exceed their observed follow-up. Survival analysis can use this partial information under assumptions about censoring. Labeling them all permanent non-churners distorts duration estimates.

## Question 016

### Question
How would you audit a metric after a many-to-many join?

### Answer
Compare source units and intended output grain, count matches per key on each side, and reconcile sums before and after the join. If an order has three lines and two payments, joining both children directly creates six rows. Aggregate each child to the order grain first when computing order totals.
