# Data Science — Junior

## Question 001

### Question
What does the grain of a dataset describe?

### Answer
The grain tells you what one row represents, such as an order or an order line. If you join orders to lines, an order's shipping fee may appear several times. Check grain before aggregating amounts or counting customers.

## Question 002

### Question
How do populations and samples differ in a product survey?

### Answer
The population is the group the conclusion concerns, such as all paying customers. Survey respondents are a sample of it. If mostly heavy users reply, increasing the number of replies from heavy users will not make the sample representative of occasional users.

## Question 003

### Question
How do categorical, ordinal, and numerical variables differ?

### Answer
A country code names a category. A satisfaction rating has an order, but adjacent steps need not be equally far apart. Delivery time in minutes has meaningful differences and ratios. Encoding countries as integers does not give the integer distances business meaning.

## Question 004

### Question
When do the mean and median tell different stories?

### Answer
For waits of 2, 3, 3, 4, and 38 minutes, the mean is 10 and the median is 3. The long wait affects total time spent and the mean, while the median describes the middle observation. Report a tail percentile too if long waits have a high cost.

## Question 005

### Question
What does a 95th percentile of response time mean?

### Answer
It locates a point near the upper end of the observed distribution, with roughly 95% of responses at or below it. Different sample quantile definitions can differ on small datasets. State the time window and which responses enter the calculation.

## Question 006

### Question
What do variance and standard deviation measure?

### Answer
They summarize spread around the mean using squared deviations. Standard deviation is the square root of variance and has the original units. Two routes can have the same mean delivery time but different standard deviations if one has more variable traffic.

## Question 007

### Question
Why distinguish a missing value from zero?

### Answer
A zero order amount might be a valid free order. A missing amount may mean a failed import or an unknown value. Filling both with zero understates revenue and conceals the data problem. Check the source definition and report missingness.

## Question 008

### Question
How would you decide whether two similar rows are duplicates?

### Answer
Identify the business event and look for a stable event or transaction ID. Two orders of the same amount at the same time may be distinct. Two deliveries of the same event ID may represent a retry. Preserve evidence before deduplicating.

## Question 009

### Question
What is an outlier, and should it be deleted?

### Answer
It is an observation unusual relative to a relevant group or distribution. Verify the unit, source, and business context. A 20-hour delivery could be a timestamp error or a genuine failure. Show how the conclusion changes if an uncertain record is included.

## Question 010

### Question
Can a correlation between ice cream sales and swimming attendance establish causation?

### Answer
No. Warm weather can affect both, creating an association without either outcome causing the other. A scatterplot can reveal the pattern. Estimating the effect of changing one variable requires a causal design or assumptions beyond the correlation.

## Question 011

### Question
How do you calculate conversion when 80 of 2,000 eligible users buy?

### Answer
User conversion is 80/2,000 = 4%. Count each eligible user once and apply the same observation window to all. Dividing by sessions would answer a different question about visit-level outcomes.

## Question 012

### Question
How do percentage points differ from relative percent change?

### Answer
A conversion rate rising from 4% to 5% gains one percentage point. Relative to the original 4%, the increase is 25%. Report the baseline and both units when the magnitude affects a decision.

## Question 013

### Question
How would you select a chart for category counts, a distribution, and a time trend?

### Answer
Use a bar chart for counts in named categories, a histogram or empirical distribution for numerical spread, and a line chart for values ordered over time. Label units and denominators so readers can tell whether a value is a count, rate, or cumulative total.

## Question 014

### Question
What is exploratory data analysis useful for before fitting a model?

### Answer
Check row counts, units, missingness, data ranges, relationships, and changes over time. For example, an apparent speedup may begin exactly when logging switches from seconds to milliseconds. Resolve such issues before attributing patterns to user behavior.

## Question 015

### Question
What is a baseline forecast for a series with weekly seasonality?

### Answer
Predict each day's value using the same weekday one week earlier. This baseline uses information available at forecast time and preserves a weekly pattern. A more complex model should beat it on later periods using the metric that matters to the business.

## Question 016

### Question
How would you translate “Are customers happier?” into an answerable question?

### Answer
Define who counts as a customer, the time windows, and an observable measure such as a survey score. Record response rates by segment and changes in who was invited. An increase among respondents may not reflect a change across the full customer base.
