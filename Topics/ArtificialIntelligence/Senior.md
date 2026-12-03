# Artificial Intelligence — Senior

## Question 001

### Question
How would you decide whether a customer workflow needs a generative model?

### Answer
Define the job, cost of errors, and a baseline such as search or a deterministic form. Test which cases genuinely need language interpretation and whether a human can review high-impact outputs. Choose the simplest design that meets the measured quality, latency, and cost targets.

## Question 002

### Question
What evidence would you require before releasing a multilingual policy assistant?

### Answer
Freeze a representative set of questions with source versions and acceptable answers. Set separate gates for unsupported claims, policy exceptions, access control, and language coverage. Pilot with limited traffic and make rollback restore the prompt, retrieval configuration, and model version together.

## Question 003

### Question
How would you investigate an answer-quality drop when the model did not change?

### Answer
Replay failing requests with the original prompt, index, sources, and permissions when available. Compare retrieved document IDs, text extraction, ranking, truncation, and user mix with an earlier period. A new parser dropping footnotes can remove policy exceptions without changing the model.

## Question 004

### Question
How do you evaluate an agent that uses several tools to complete a task?

### Answer
Define success as the verified final state, such as exactly one rescheduled appointment with the requested date. Also score unauthorized or duplicate actions, tool calls, time, and human interventions. Use resettable fixtures so one run's side effects cannot alter another run's difficulty.

## Question 005

### Question
When should an assistant escalate a decision to a person?

### Answer
Map actions to reversibility and the consequence of a wrong decision. A refund suggestion can be drafted automatically while exceptional payouts require authorized review. Measure case volume, reviewer delay, overrides, and harms after automation to ensure the escalation queue is workable.

## Question 006

### Question
What does an embedding-model migration require besides swapping a model name?

### Answer
Query and document embeddings must live in compatible spaces. Build a separately versioned index, backfill it, and keep up with document changes. Compare retrieval on held-out queries and shadow traffic, then switch the query encoder and index together with a rollback path.

## Question 007

### Question
How would you maintain freshness when a RAG source is corrected or withdrawn?

### Answer
Track source IDs and versions through extraction, chunks, indexes, caches, and citations. Define how quickly updates and deletions must reach serving. Test with a withdrawn document while indexing lags, and suppress obsolete versions on the read path when the freshness requirement demands it.

## Question 008

### Question
How do you choose between a hosted model and a self-operated model?

### Answer
Benchmark both on the same task distribution, including tail latency at peak load and quality in rare but consequential cases. Compare data handling terms, staffing, hardware utilization, and recovery options. A lower per-token quote can still cost more per accepted result if retries or manual corrections increase.

## Question 009

### Question
How would you size a service that generates long answers interactively?

### Answer
Separate prompt processing from token-by-token decoding. Measure time to first token, output tokens per second, total latency, and concurrent context memory across real length distributions. Load-test bursts and long generations together, then set queue limits and an overload response.

## Question 010

### Question
Why can a rise in user approval after a launch be misleading?

### Answer
The new system may receive easier requests, show its feedback prompt more often, or discourage dissatisfied users from responding. Compare randomized eligible traffic with a predefined task-success metric, examine feedback coverage, and review severe errors independently of popularity.

## Question 011

### Question
How should training, evaluation, and production data be versioned for reproducibility?

### Answer
Record data manifests, transformations, sampling policy, label definitions, and model and prompt versions. Preserve approved snapshots or reproducible references subject to retention requirements. Track removals and their effect on reproducibility rather than silently changing the meaning of an old benchmark.

## Question 012

### Question
How do you trade off coverage and correctness for two products using the same model?

### Answer
Plot risk against the fraction of cases answered for each product and evaluate the cost of a wrong answer versus a referral. A drafting tool with human review may tolerate wider coverage than a system sending answers directly to customers. Set and monitor thresholds per workflow.

## Question 013

### Question
How would you distinguish model drift from a change in user requests?

### Answer
Track traffic mix and versioned quality measurements by stable slices. Replay a fixed reference set on both stacks, then score a fresh sample from each time period. Stable reference scores with more difficult live requests point toward distribution shift and may warrant broader evaluation coverage.

## Question 014

### Question
How do you design a fallback for an unavailable model provider?

### Answer
Choose a degraded behavior per workflow, such as showing verified policy excerpts or queuing drafts. Validate that fallback providers meet the same access and data-handling requirements. Test a provider outage at peak traffic and ensure automatic retries cannot overload the fallback.

## Question 015

### Question
Which information belongs in an AI incident review after a fabricated policy answer?

### Answer
Reconstruct the request, versions, authorized passages, output, user impact, and detection delay using appropriately restricted records. Determine whether the correct evidence was available and whether the system could abstain. Add the failure class to regression tests and verify the fix on related cases.

## Question 016

### Question
How would you decide whether to optimize cost through routing to smaller models?

### Answer
Measure end-to-end cost per successfully completed case for each model and candidate routing rule. Include misrouting, retries, human review, and latency. Shadow the router on rare high-impact requests, define when to escalate to the stronger path, and monitor the task mix after launch.
