# Future Literacy Index --- Day 1

## Level 1: Basics · Concepts 1--5

**Topics:** Artificial Intelligence (AI), Machine Learning (ML), Deep
Learning, Generative AI, Large Language Models (LLMs)

**Learning goals** - Explain how AI, ML, deep learning, generative AI
and LLMs relate. - Distinguish rule-based programming from
learning-based systems. - Describe the basic ML lifecycle and
neural-network training. - Explain at a high level how an LLM generates
text. - Identify practical uses, limitations and engineering
responsibilities.

------------------------------------------------------------------------

# 1. Artificial Intelligence (AI)

## Definition

Artificial Intelligence is the field of computer science concerned with
building systems that perform tasks normally associated with human
intelligence: perception, language understanding, prediction, planning,
reasoning, learning and decision-making.

AI is the broad umbrella. It includes rule-based systems, machine
learning, deep learning, generative models, robotics and more. Not every
AI system learns from data.

## A short timeline

-   **1950:** Alan Turing explored the question of whether machines can
    demonstrate intelligent behaviour.
-   **1956:** The Dartmouth research project helped establish AI as a
    named research field.
-   **1960s--70s:** Symbolic reasoning, search and rule-based approaches
    received significant attention.
-   **1980s:** Expert systems were adopted in some commercial and
    specialist settings.
-   **1997:** IBM Deep Blue defeated world chess champion Garry
    Kasparov.
-   **2012:** AlexNet showed the power of deep neural networks for image
    recognition.
-   **2017:** The Transformer architecture was introduced in "Attention
    Is All You Need."
-   **2022 onward:** Generative AI assistants became widely accessible;
    multimodal models and tool-using agents advanced quickly.

## Two broad approaches

**Rule-based AI:** Humans write explicit rules. It can be predictable
and auditable, but brittle when the real world contains cases the rules
did not anticipate.

``` python
def detect_spam(email):
    spam_words = ["win money", "free prize", "click here"]
    return "SPAM" if any(w in email.lower() for w in spam_words) else "NOT SPAM"
```

**Learning-based AI:** A model is trained on examples and learns
statistical patterns. It can generalize to new cases, but can also make
mistakes and inherit problems from its data.

## Capability categories: ANI, AGI and ASI

-   **Artificial Narrow Intelligence (ANI):** Systems built for a
    bounded task or family of tasks, such as recommendations,
    translation or image classification. Most deployed AI today is
    narrow AI.
-   **Artificial General Intelligence (AGI):** A debated and
    hypothetical capability involving broad, adaptable competence across
    many domains. There is no universally accepted definition or test.
-   **Artificial Superintelligence (ASI):** A hypothetical system that
    substantially exceeds the best human capabilities across virtually
    all relevant intellectual domains.

These labels describe capability levels. They should not be treated as a
guaranteed sequence or as proof that AGI/ASI already exists.

## Applications

-   Recommendation engines in shopping and streaming.
-   Fraud and anomaly detection.
-   Medical-image analysis support.
-   Translation, transcription and accessibility.
-   Route planning, forecasting and industrial maintenance.
-   Software development assistance and robotics.

## Why it matters to software engineers

AI can help with requirement analysis, code suggestions, debugging, test
generation, documentation and operational monitoring. The engineer
remains responsible for correctness, security, privacy, maintainability
and the final product decision.

**Key takeaway:** AI is the broad discipline of building systems that
perform intelligent tasks. It is not another name for ChatGPT.

------------------------------------------------------------------------

# 2. Machine Learning (ML)

## Definition

Machine Learning is a subset of AI in which algorithms learn patterns
from data and use those patterns to make predictions, classifications or
decisions.

## Traditional programming vs ML

``` text
TRADITIONAL PROGRAMMING
Data + Human-written rules  --->  Program  --->  Output

MACHINE LEARNING
Examples + Learning algorithm ---> Trained model
New input + Trained model ------> Prediction
```

In traditional programming, the developer writes the decision logic. In
ML, the developer designs the learning process and supplies data;
training estimates the model parameters.

## Example: house-price prediction

A dataset may contain house size, location, number of bedrooms, age and
sale price. A supervised model learns relationships between the input
features and known sale prices. It can then estimate a price for a new
property. The estimate is not a guaranteed valuation.

## Essential vocabulary

-   **Dataset:** A collection of examples.
-   **Feature:** An input variable, such as floor area or location.
-   **Label / target:** The known answer used in supervised learning,
    such as sale price.
-   **Model:** A learned mathematical mapping from inputs to outputs.
-   **Training:** Adjusting model parameters using data.
-   **Inference:** Applying a trained model to new input.
-   **Loss function:** A mathematical measure of model error.
-   **Optimization:** Updating parameters to reduce the loss.
-   **Generalization:** Performance on data the model did not train on.
-   **Overfitting:** The model learns training-specific details and
    performs poorly on new data.

## Three major learning paradigms

### A. Supervised learning

Training examples include labels. - **Classification:** Predict a
category, e.g. spam or not spam. - **Regression:** Predict a number,
e.g. expected delivery time.

### B. Unsupervised learning

The data has no predefined target labels. The algorithm searches for
structure. - Clustering customers into groups. - Finding similar
documents. - Discovering unusual patterns.

### C. Reinforcement learning

An agent interacts with an environment, takes actions and receives
rewards or penalties. It learns a policy for choosing actions. -
**Agent:** The learner / decision-maker. - **Environment:** The world it
interacts with. - **Action:** A choice made by the agent. - **Reward:**
Feedback signal. - **Policy:** Strategy for selecting actions.

## The ML lifecycle

``` text
Collect data
    |
Clean and prepare data
    |
Split into training / validation / test sets
    |
Train model
    |
Evaluate performance
    |
Deploy model
    |
Monitor quality, bias and data drift
    |
Run inference on new inputs
```

A sound workflow also checks privacy, data leakage, bias, robustness,
latency, cost and performance after deployment.

## Tiny code example

``` python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)          # learn from examples
prediction = model.predict([[1400]]) # infer for new input
```

`fit()` trains the model; `predict()` uses the trained model. The
example assumes the input features have been prepared correctly.

**Key takeaway:** ML learns patterns from examples instead of requiring
developers to manually encode every decision rule.

------------------------------------------------------------------------

# 3. Deep Learning

## Definition

Deep Learning is a subfield of machine learning that uses neural
networks with multiple computational layers to learn representations
from data. It is widely used in computer vision, speech, language and
generative AI.

## Neural-network architecture

``` text
INPUT             HIDDEN LAYERS                  OUTPUT
pixels / text ---> [Layer 1] ---> [Layer 2] ---> class / value
                         |              |
                    learned features  more abstract features
```

A simplified neuron computes:

``` text
y = activation(w1*x1 + w2*x2 + ... + b)
```

-   `x`: input values
-   `w`: learned weights
-   `b`: bias
-   `activation`: nonlinear function
-   `y`: output

A network combines many such computations. During training, the weights
and biases are adjusted.

## How training works

1.  **Forward propagation:** Inputs pass through the network to produce
    a prediction.
2.  **Loss calculation:** The prediction is compared with the target
    using a loss function.
3.  **Backpropagation:** Gradients estimate how each parameter
    contributed to the error.
4.  **Optimization:** An optimizer, often a gradient-descent variant,
    updates the parameters.
5.  The process repeats over batches and training steps.

Backpropagation calculates gradients; the optimizer uses those gradients
to update parameters.

## Common architectures

-   **CNN --- Convolutional Neural Network:** Effective for spatial
    patterns, especially in images.
-   **RNN --- Recurrent Neural Network:** Designed for sequential data.
-   **LSTM:** A gated RNN architecture designed to retain useful
    information over longer sequences.
-   **Transformer:** Uses attention mechanisms and underpins many modern
    language and multimodal models.

## Why deep learning advanced

-   More digital data became available.
-   GPUs and specialized accelerators made large-scale training
    practical.
-   Better architectures, optimization methods and training techniques
    emerged.

Deep learning can require substantial data and compute, but the
requirements vary. It is not automatically the best solution for every
problem.

## ML vs deep learning

  -----------------------------------------------------------------------
  Machine Learning                    Deep Learning
  ----------------------------------- -----------------------------------
  Broad field of learning algorithms  Subfield using multi-layer neural
                                      networks

  May use trees, linear models, SVMs, Uses neural-network architectures
  etc.                                

  Often relies on hand-designed       Can learn useful features
  features for some tasks             automatically

  Can work well with smaller datasets Often benefits from large datasets
                                      and compute
  -----------------------------------------------------------------------

**Key takeaway:** Deep learning is ML built around multi-layer neural
networks.

------------------------------------------------------------------------

# 4. Generative AI

## Definition

Generative AI refers to models that create new content---such as text,
images, audio, video, code or structured data---based on patterns
learned during training.

A discriminative model might answer, "Is this image a cat?" A generative
model might create a new image of a cat.

## Common model families

``` text
                    GENERATIVE AI
                         |
        +----------------+----------------+
        |                |                |
       LLMs           Diffusion         Other models
      (text/code)   (often images)    (GANs, VAEs, audio)
```

-   **Autoregressive models / LLMs:** Generate a sequence piece by
    piece, often one token at a time.
-   **Diffusion models:** Learn to reverse a noise process, gradually
    producing a sample from noise or a conditioned input.
-   **GANs:** Use a generator and discriminator trained in competition.
-   **VAEs:** Learn a probabilistic latent representation and generate
    samples from it.

These families are not interchangeable; each has different strengths and
training methods.

## Simplified diffusion process

``` text
Training:  image ---> add noise gradually ---> noisy image
Learning:  model learns how to reverse the noise process
Generation: random noise ---> denoise step by step ---> new image
```

## Applications

-   Drafting, summarization and code generation.
-   Image, music, voice and video creation.
-   Synthetic data for development and testing.
-   Design exploration and prototyping.
-   Personalized tutoring and content adaptation.

## Risks and limitations

Generated content can be inaccurate, biased, copyrighted or misleading.
A fluent output is not proof of truth. Human review, provenance,
permissions, evaluation and safety controls matter.

**Key takeaway:** Generative AI creates new outputs; it does not simply
retrieve a stored answer.

------------------------------------------------------------------------

# 5. Large Language Models (LLMs)

## Definition

A Large Language Model is a neural network trained on large amounts of
text and often code to model language patterns. Most modern
general-purpose LLMs use Transformer-based architectures.

## High-level LLM pipeline

``` text
User prompt
    |
Tokenization
    |
Token IDs + embeddings
    |
Transformer layers (attention + feed-forward computation)
    |
Next-token probability distribution
    |
Token selection / decoding
    |
Generated response
```

## Important building blocks

### 1. Tokenization

Text is split into tokens. A token may be a whole word, part of a word,
punctuation or another text unit. Tokens are not always equal to words
or characters.

### 2. Embeddings

Token IDs are mapped to vectors---lists of numbers---that provide a
numerical representation used by the model.

### 3. Transformer and attention

Attention lets a model weigh relationships between tokens in context. It
helps the model use relevant information from earlier parts of the input
when processing a sequence.

### 4. Next-token prediction

At each generation step, the model estimates a probability distribution
over possible next tokens. A decoding strategy selects one token; the
process repeats until generation stops.

This is why an LLM can produce a paragraph sequentially. It is not
simply looking up a prewritten paragraph.

### 5. Training stages (common pattern)

-   **Pretraining:** Learn broad statistical patterns from large
    datasets, often through next-token prediction.
-   **Supervised fine-tuning (SFT):** Train on curated examples of
    desired input-output behaviour.
-   **Preference / alignment training:** Further shape behaviour using
    human or AI feedback and other techniques. Methods differ between
    systems.

### 6. Inference

Inference is the process of running the trained model to produce an
output. It uses compute and has latency and cost implications.

## Why LLMs can hallucinate

An LLM is optimized to generate plausible continuations, not inherently
to verify every statement against reality. If context is missing,
ambiguous or outside its reliable knowledge, it may produce confident
but incorrect content.

Ways to reduce risk include: - Grounding responses in trusted documents
or databases. - Asking for citations and checking them. - Using tools
for current or exact data. - Constraining outputs with schemas. -
Evaluating on representative test cases. - Requiring human approval for
high-impact actions.

## Practical software-engineering example

A product might send a user question from an Expo app to a Next.js API.
The API authenticates the user, applies rate limits, constructs a prompt
with permitted context, calls an LLM provider, validates the result and
returns a safe response. Secrets stay on the server, not in the mobile
client.

``` text
Expo client
    |
Authenticated Next.js API
    |
Authorization + validation + rate limit
    |
Prompt / context builder
    |
LLM provider
    |
Output validation + logging
    |
Client response
```

**Key takeaway:** An LLM is a language-focused neural model that
generates sequences by repeatedly predicting likely next tokens. It can
be useful without being a guaranteed source of truth.

------------------------------------------------------------------------

# How the five concepts fit together

``` text
Artificial Intelligence (AI)
└── Machine Learning (ML)
    └── Deep Learning
        └── Many Generative AI models
            └── Many modern LLMs
```

This is a useful simplified nesting diagram, not a perfect taxonomy:
generative AI is a family of approaches, and not every generative model
is an LLM.

## Quick comparison

  -----------------------------------------------------------------------
  Concept                 Main idea               Example
  ----------------------- ----------------------- -----------------------
  AI                      Broad field of          Route-planning system
                          intelligent systems     

  ML                      Learn patterns from     Fraud classifier
                          data                    

  Deep Learning           Multi-layer neural      Image recognition
                          networks                network

  Generative AI           Create new content      Image generator

  LLM                     Model language          Chat assistant
                          sequences               
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Practical assignment

Design a small AI-assisted feature for a fitness or productivity app.
Write down: 1. The user problem it solves. 2. Whether it needs rules, ML
prediction, generative AI or a combination. 3. What input data it
requires. 4. What the system returns. 5. Two ways it could fail. 6. How
you would test and monitor it.

**Important engineering note:** Do not assume that an AI feature must
use an LLM. A deterministic calculation or a small conventional ML model
may be cheaper, faster and more reliable.

------------------------------------------------------------------------

# Day 1 assessment

Try the questions before checking the answer key.

1.  Which concept is the broadest umbrella?
    -   A. Deep Learning
    -   B. Artificial Intelligence
    -   C. LLM
    -   D. Generative AI
2.  What is the defining idea of machine learning?
    -   A. Every decision is manually coded
    -   B. Systems learn patterns from data
    -   C. It only works with images
    -   D. It always uses neural networks
3.  What makes deep learning "deep"?
    -   A. It uses the internet
    -   B. It has multiple computational layers in neural networks
    -   C. It stores more files
    -   D. It always has human supervision
4.  Which architecture is central to many modern LLMs?
    -   A. Decision tree
    -   B. Transformer
    -   C. Spreadsheet
    -   D. Database index
5.  Which is a generative AI task?
    -   A. Sorting a list alphabetically
    -   B. Checking whether a field is empty
    -   C. Creating a new image from a text prompt
    -   D. Counting rows in a table
6.  What is the common core training objective of many autoregressive
    LLMs?
    -   A. Predict the next token
    -   B. Sort every sentence
    -   C. Identify the user's identity
    -   D. Retrieve a fixed paragraph
7.  Which learning paradigm uses actions and reward feedback?
    -   A. Supervised learning
    -   B. Unsupervised learning
    -   C. Reinforcement learning
    -   D. Rule-based programming

## Day 1 answer key with explanations

1.  **B --- Artificial Intelligence.** AI is the broad field; ML, deep
    learning and many generative systems sit within it.
2.  **B --- Systems learn patterns from data.** This is the defining
    idea of ML.
3.  **B --- Multiple computational layers.** Deep neural networks learn
    layered representations.
4.  **B --- Transformer.** Transformers and attention are foundational
    to many current LLMs.
5.  **C --- Creating a new image.** Generative systems create new
    content.
6.  **A --- Predict the next token.** Autoregressive LLMs generate
    sequences through repeated next-token prediction.
7.  **C --- Reinforcement learning.** The learner improves its action
    policy using reward feedback.

## Day 1 self-check

You should now be able to explain the AI → ML → deep learning
relationship, distinguish generative AI from LLMs, sketch an LLM
pipeline, and name at least two limitations of generated output.
