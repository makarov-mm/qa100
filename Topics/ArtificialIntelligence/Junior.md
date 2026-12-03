# Artificial Intelligence — Junior

## Question 001

### Question
How do AI, machine learning, and deep learning relate?

### Answer
AI includes systems that solve tasks such as planning, recognition, or language generation. Machine learning builds some of these systems by fitting patterns from data. Deep learning is a family of machine-learning methods based on multilayer neural networks. A rule-based route planner can use AI search without learning any parameters.

## Question 002

### Question
What are features and labels in a supervised learning problem?

### Answer
A feature is information available to make a prediction. A label is the outcome used to teach or evaluate it. To predict delivery time at checkout, distance can be a feature and the eventual duration a label. The actual arrival timestamp is unavailable at checkout.

## Question 003

### Question
How would you distinguish classification from regression using support tickets?

### Answer
Predicting which queue should receive a ticket is classification because the answer is a category. Predicting how many minutes resolution will take is regression. Even when a queue is stored as an integer code, the differences between codes have no numerical meaning.

## Question 004

### Question
What can an unsupervised model learn from unlabeled documents?

### Answer
It can discover groups of documents with similar representations or identify unusual examples. A cluster of refund messages may be useful for exploration, but the algorithm does not know the business meaning of a cluster. Read examples before naming it or routing customers by it.

## Question 005

### Question
What makes learning self-supervised?

### Answer
The training target is derived from the data itself. A text model can predict the next token from preceding tokens, using the observed continuation as its target. This creates a learning signal without requiring people to label every sentence.

## Question 006

### Question
What changes during training, and what happens during inference?

### Answer
Training uses examples and an objective to update learned parameters. In ordinary inference those parameters stay fixed while the model computes an output for a new input. A chatbot can use earlier messages supplied in its context without learning them in its weights.

## Question 007

### Question
Why separate training, validation, and test examples?

### Answer
Fit parameters on training data and use validation data to choose models and settings. Reserve the test set for a final estimate after choices are fixed. If many tickets come from the same conversation, keep that conversation together when the goal is performance on new conversations.

## Question 008

### Question
How can you recognize overfitting from two learning curves?

### Answer
If training loss continues to fall while validation loss rises on comparable examples, the model may be fitting idiosyncrasies of the training set. Try a simpler model, regularization, or early stopping chosen on validation data. Check split quality before interpreting the curves.

## Question 009

### Question
Why compare a text classifier with a simple baseline?

### Answer
A baseline shows how much the model adds over an easily deployed rule, such as always choosing the most common queue. If 90% of tickets go to billing, 90% accuracy is attainable without reading the ticket. Inspect minority-category recall as well.

## Question 010

### Question
A tagger flags 10 tickets, 8 correctly. There are 20 relevant tickets in total. What are its precision and recall?

### Answer
Precision is 8/10 = 80%, the fraction of flagged tickets that are relevant. Recall is 8/20 = 40%, the fraction of all relevant tickets it found. The 12 missed tickets matter if every relevant request needs follow-up.

## Question 011

### Question
What is a token, and how does it differ from a word?

### Answer
A tokenizer maps text to units the model can process. A word can produce several tokens, and punctuation or whitespace can participate in tokens. Count with the model's tokenizer when sizing a prompt because character or word counts give only an estimate.

## Question 012

### Question
What does a text embedding represent?

### Answer
An embedding maps a text into a vector. Training determines which relationships proximity tends to represent. Similar vectors can help retrieve a refund policy for a paraphrased question, but two sentences differing only in a critical negation may also be close.

## Question 013

### Question
What does a language model learn to predict during next-token training?

### Answer
Given a prefix, it assigns probabilities to possible next tokens. Repeating that prediction generates a continuation. A plausible continuation can include an incorrect date, so fluency alone does not establish that a factual answer is correct.

## Question 014

### Question
What is a prompt, and what makes an instruction testable?

### Answer
A prompt supplies the task and context. For extraction, specify the field, its format, and what to return when it is absent. “Return the invoice date as YYYY-MM-DD or null if missing” can be checked on documents with and without dates.

## Question 015

### Question
What is a hallucination in a grounded question-answering task?

### Answer
It is a generated claim presented as supported when the provided evidence does not establish it. If a policy lists a return period but no handling fee, inventing a fee is an error. Ask for the supporting passage and allow an explicit “not specified” response.

## Question 016

### Question
How do generative and discriminative models differ?

### Answer
A generative model can model or produce samples of data, such as possible ticket texts. A discriminative classifier learns a decision boundary or a conditional label distribution for a given ticket. A generative language model can also perform classification when asked to output a label.
