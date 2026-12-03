# Artificial Intelligence — Middle

## Question 001

### Question
What do queries, keys, and values do in self-attention?

### Answer
Each input position produces a query, a key, and a value through learned projections. Query-key scores determine weights for combining values across permitted positions. In a causal decoder, a mask excludes future positions so training cannot read the token it is supposed to predict. [Transformer paper](https://arxiv.org/abs/1706.03762)

## Question 002

### Question
Why is fine-tuning a poor first fix for a frequently changing policy?

### Answer
Information learned during training can become stale, and updating weights does not give users a verifiable current source. Retrieval from a versioned policy store can supply the applicable text at request time. Fine-tune when the persistent failure concerns following a format, style, or task demonstrated by good examples.

## Question 003

### Question
How would you isolate retrieval failures from generation failures in RAG?

### Answer
Label the passage needed for each test question. Measure whether retrieval returns it, then run generation once with retrieved context and once with the labeled passage. A large gain with the labeled passage points upstream. Wrong answers with the labeled passage expose interpretation or instruction failures.

## Question 004

### Question
Why add a reranker after first-stage retrieval?

### Answer
A first stage cheaply collects likely candidates. A reranker scores each query-passage pair more carefully and orders a smaller final context. It cannot promote a relevant passage absent from the candidate set. Compare candidate recall, final ranking, answer quality, and added latency.

## Question 005

### Question
How would you evaluate retrieval if more than one passage can answer a question?

### Answer
Label acceptable passages or groups of evidence. Hit rate at k measures whether any acceptable passage appears, while recall at k measures the fraction of labeled relevant passages recovered. For questions requiring multiple facts, also score whether the retrieved set covers every required fact.

## Question 006

### Question
How does an approximate nearest-neighbor index trade quality for speed?

### Answer
It examines a selected subset or a compressed representation of vectors to reduce query work. Tune search effort against exact nearest neighbors on a representative sample, measuring recall and tail latency. Then check downstream relevance, since exact vector neighbors can still be poor evidence.

## Question 007

### Question
How do you prevent a document assistant from exposing another team's private documents?

### Answer
Authorize queries and retrieved passages using trusted identity and current permissions before they enter the model context. Scope caches and citations to the same access boundaries. Test with two users asking the same question where only one may read the relevant document.

## Question 008

### Question
What makes a useful semantic cache key for generated answers?

### Answer
Include dimensions that can change the valid result, such as tenant, permissions, source version, model, and prompt version. A similar-sounding question with a different country or effective date may need a different answer. Measure false reuse on pairs where one small detail changes the rule.

## Question 009

### Question
How can you measure whether a confidence score is suitable for abstention?

### Answer
Group predictions by score on held-out examples and measure actual correctness in each group. Plot accuracy or risk among answered cases against the fraction answered as the threshold varies. If low-confidence cases disproportionately come from one language, examine its coverage separately.

## Question 010

### Question
How do you identify data leakage in a fine-tuning benchmark?

### Answer
Trace examples back to their documents, conversations, and creation dates. A near-duplicate of a training answer in the test set can inflate measured capability. Split at the unit the deployment must generalize to and keep benchmark reference answers out of prompts and training artifacts.

## Question 011

### Question
How would you evaluate a summarizer when several summaries are valid?

### Answer
Label the facts that must be preserved, claims contradicted by the source, and details the audience can omit. Have reviewers assess factual support, coverage, and readability using examples of each error. Word overlap alone can reward copied text that misses the main decision.

## Question 012

### Question
What should you check before trusting an automated model-based evaluator?

### Answer
Write a rubric and compare its judgments with independent human labels, including difficult ties and rare errors. Swap answer order to test position bias and hide model identity. Recheck agreement and category-level errors after changing either the evaluator or the candidate models.

## Question 013

### Question
How does quantization change inference, and what should be benchmarked?

### Answer
Quantization represents weights or activations with fewer bits, which can lower memory use and sometimes improve throughput on supported hardware. Benchmark the actual runtime on representative inputs. Include long contexts, exact numbers, and low-frequency languages because aggregate scores can conceal quality losses.

## Question 014

### Question
What is a key-value cache in autoregressive decoding?

### Answer
For a fixed prefix, a decoder can reuse earlier attention keys and values when generating the next token. This reduces repeated computation but consumes memory that grows with sequence length and concurrent requests. It is distinct from storing a completed answer for later requests.

## Question 015

### Question
How would you compare two prompt versions fairly?

### Answer
Use the same frozen inputs, source snapshot, model settings, and scoring procedure. Pair scores per case and repeat stochastic generations where variation matters. Examine examples where one prompt wins and the other fails, and report latency and cost along with quality.

## Question 016

### Question
What makes a model-assisted tool call safe to retry after a timeout?

### Answer
The application validates the proposed operation and authorizes it independently. Give a side effect a durable operation ID, record its outcome, and reconcile ambiguous timeouts before replay. A model that asks twice to create a booking must not create two bookings.
