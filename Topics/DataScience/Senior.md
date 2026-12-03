# Data Science — Senior

## Question 001

### Question
A retention model predicts churn accurately. Why might targeting the highest-risk users waste the intervention budget?

### Answer
Risk measures who is likely to leave; uplift measures whose behavior the intervention can change. Some high-risk users will leave under either option. Randomize a holdout, estimate incremental retention and net value, and compare the targeting policy with simple allocation rules.

## Question 002

### Question
How would you design a causal evaluation when marketplace buyers and sellers affect one another?

### Answer
Identify the interference mechanism, such as a discount increasing demand for sellers shared by both arms. Consider market-level assignment or randomized time blocks with washout. Define the market-level estimand and account for fewer independent units, spillovers, and carryover in the analysis.

## Question 003

### Question
When is difference-in-differences credible for a staged rollout?

### Answer
In the absence of treatment, outcomes for treated and comparison groups must plausibly have followed parallel trends for the contrast used. Investigate pretrends, anticipation, concurrent changes, and changing group composition. For staggered adoption and heterogeneous effects use comparisons appropriate to adoption timing.

## Question 004

### Question
What makes a regression discontinuity design informative?

### Answer
A known threshold creates a jump in treatment probability for otherwise similar cases near the cutoff. Check score manipulation, continuity of baseline variables, and sensitivity to bandwidth. The effect applies locally near the cutoff; extending it to far-away cases requires further evidence.

## Question 005

### Question
Why can adjusting for more variables make a causal estimate worse?

### Answer
A variable affected by both treatment and another cause of the outcome can be a collider. Conditioning on it can introduce an association. Draw the timing and causal relationships first, identify pre-treatment confounders, and justify the adjustment set for the chosen effect.

## Question 006

### Question
How would you distinguish a delayed treatment effect from a logging delay?

### Answer
Check outcome maturity by assignment date and compare event time with warehouse availability. Recompute cohorts at a common follow-up horizon and inspect independent source records. Set a finalization lag if late arrival changes estimates, and report provisional and matured results separately.

## Question 007

### Question
How do you handle many metrics and subgroup comparisons in an experiment?

### Answer
Predefine the primary estimand, guardrails, and decision rule. Apply appropriate multiplicity control to confirmatory claims and treat exploratory slices as hypotheses to verify. A subgroup difference needs a comparison of effects, not a significant result in one subgroup and an insignificant result in another.

## Question 008

### Question
How would you evaluate a forecasting system used to place inventory orders?

### Answer
Backtest against simple seasonal forecasts using historical information at each order cutoff. Simulate the replenishment policy with lead times, stockouts, holding costs, and service targets. Sales can be censored by stock availability, so measured sales may understate demand precisely when the decision matters most.

## Question 009

### Question
How should uncertainty enter a staffing decision based on call-volume forecasts?

### Answer
Predict a distribution of demand and evaluate staffing plans against wait-time targets, staffing cost, and understaffing losses. Check interval coverage by shift and during peaks. A plan based on the mean forecast alone may leave unacceptable queues on high-volume days.

## Question 010

### Question
What would you do if model labels arrive months after deployment?

### Answer
Monitor input coverage, score distribution, and operational outcomes that are available sooner while tracking mature label cohorts separately. Validate any early proxy against later outcomes and account for changing delay patterns. A stable feature distribution cannot establish that predictive quality stayed stable.

## Question 011

### Question
How can a deployed decision policy distort the labels used to retrain it?

### Answer
Approving or rejecting a request can determine whether its downstream outcome is ever observed. Training only on approved requests reflects historical selection. Define the counterfactual of interest, assess support for alternatives, and consider a controlled exploration or independent audit sample where appropriate.

## Question 012

### Question
How do you evaluate an offline policy from historical actions?

### Answer
Record the context, chosen action, reward, and assignment probability when available. Importance weighting or doubly robust estimators require assumptions including overlap for actions the new policy would take and adequate control of confounding. Inspect extreme weights and use a controlled online test before large changes.

## Question 013

### Question
How would you choose between a widely used dashboard metric and a better but incompatible definition?

### Answer
Document the decision each metric supports and where the definitions disagree. Recompute both on the same historical periods, explain discontinuities, and provide a parallel reporting window. Version metric definitions and align owners before dashboards or incentives switch.

## Question 014

### Question
How do you detect when an apparent improvement benefits one group at another's expense?

### Answer
Examine denominators, service outcomes, error types, and uncertainty by relevant group, including the intersection of groups when data permits. Check whether a change in group composition explains the average improvement. Agree in advance what trade-offs are acceptable for the decision.

## Question 015

### Question
How would you communicate an inconclusive experiment to a product lead?

### Answer
Report the estimate and interval in decision units and compare the range with the minimum worthwhile effect. If outcomes span both meaningful benefit and harm, the decision remains uncertain. Estimate the cost and time of more evidence and discuss a reversible next step.

## Question 016

### Question
How do you make a high-impact analysis independently reproducible?

### Answer
Version the metric definition, source snapshots or extract manifests, code, environment, exclusions, and randomization settings. Reconcile intermediate counts against trusted sources. Have another analyst reproduce the decision from the recorded inputs and explain any remaining assumptions or unavailable data.
