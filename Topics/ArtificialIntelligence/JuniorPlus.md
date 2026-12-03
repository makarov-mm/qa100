# Artificial Intelligence — JuniorPlus

## Question 001

### Question
What are a loss function and an evaluation metric, and why can they differ?

### Answer
A loss supplies the optimization signal during training. An evaluation metric measures behavior of interest after training. A classifier can train with cross-entropy while the application tracks recall at a fixed review capacity. Improvement in loss need not improve that operating point.

## Question 002

### Question
How does gradient descent change a model parameter?

### Answer
It moves a parameter in the direction opposite the gradient of the loss, scaled by a learning rate. If the parameter is 2, its gradient is 0.5, and the rate is 0.1, a plain gradient step gives 1.95. Backpropagation computes gradients through a network.

## Question 003

### Question
What happens if the learning rate is too small or too large?

### Answer
Small steps may make little progress within the training budget. Very large steps can overshoot and cause oscillating or increasing loss. Plot training and validation curves across a few rates under comparable conditions before spending the full budget.

## Question 004

### Question
What does regularization do, and how would you choose its strength?

### Answer
It discourages some forms of complexity. An L2 penalty adds a cost for large weights, often trading a little training fit for better generalization. Choose the strength on held-out data. Too much regularization can leave both training and validation performance poor.

## Question 005

### Question
How do minibatch size and the number of epochs affect training?

### Answer
A minibatch supplies examples for one gradient estimate. An epoch is roughly one pass through the training data. For 1,000 examples and batches of 100, a full epoch has 10 updates. Changing batch size also changes update count at a fixed epoch count.

## Question 006

### Question
What problem can class weights solve, and what must you check afterward?

### Answer
A class-weighted loss makes mistakes on a minority class contribute more to learning. It may raise recall while increasing false alarms or changing score calibration. Evaluate the final threshold on a validation set with a class mix representative of deployment.

## Question 007

### Question
Why might exact keyword retrieval and embedding retrieval find different documents?

### Answer
Keyword search rewards shared terms and can excel at exact product codes. Embedding search can match paraphrases such as “money back” and “refund.” Compare both on realistic queries, including rare names, exact codes, and ambiguous requests.

## Question 008

### Question
How does cosine similarity compare two embeddings?

### Answer
It divides their dot product by the product of their lengths, measuring directional alignment. For nonzero vectors (1, 0) and (2, 0), cosine similarity is 1. Use a similarity metric suited to the embedding model; scores from different models need not be comparable.

## Question 009

### Question
How does retrieval-augmented generation answer a question about a manual?

### Answer
Retrieve relevant passages from the manual and include them in the model's context with the question. Ask for an answer supported by the passages. If the correct page was never retrieved, changing the wording of the generator prompt may leave the main failure untouched.

## Question 010

### Question
How does chunk size affect retrieval from a manual?

### Answer
A tiny chunk may separate a rule from its exception, while a large chapter may dilute relevance and consume the context budget. Preserve headings, lists, and table structure where possible. Test retrieval on questions that require both the rule and its exception.

## Question 011

### Question
What can sampling temperature change during generation?

### Answer
Temperature rescales token scores before sampling. Lower positive values concentrate probability on high-scoring choices. Higher values spread it across more choices. Reducing temperature can stabilize wording but does not check whether the chosen words are true.

## Question 012

### Question
What is the difference between few-shot prompting and fine-tuning?

### Answer
Few-shot prompting includes example inputs and outputs in the request, consuming context each time. Fine-tuning uses training examples to update model parameters or adapters. Compare held-out performance and maintenance cost when deciding whether repeated examples should become training data.

## Question 013

### Question
Why can a valid JSON response still fail an extraction task?

### Answer
JSON validity checks syntax. A syntactically valid object may contain the wrong amount, currency, or invoice ID. Validate the schema and field semantics, then compare values with labeled examples, including missing fields and ambiguous documents.

## Question 014

### Question
What does a context window limit, and how can a long conversation exceed it?

### Answer
The model can process a bounded number of tokens in a request, with room also needed for the response according to the model's limits. History, instructions, and retrieved text all consume space. Retain the source for consequential facts when summarizing older turns.

## Question 015

### Question
How would you construct a small evaluation set for a support assistant?

### Answer
Sample common intents and deliberately include ambiguous, unsupported, and rare high-impact questions. Label acceptable answers or the source evidence, reserve cases outside prompt development, and report results by intent. Twenty paraphrases of the same question provide little coverage.

## Question 016

### Question
When is an explicit fallback preferable to a guessed answer?

### Answer
If the source does not cover a consequential exception, a grounded assistant can quote what is known, identify the missing information, and route the case for review. Measure both unsupported claims and needless abstentions so a system cannot appear reliable by declining every request.
