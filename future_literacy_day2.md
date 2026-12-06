# Future Literacy Index --- Day 2

## Level 1: Basics · Concepts 6--10

**Topics:** Artificial General Intelligence (AGI), Artificial
Superintelligence (ASI), Multimodal AI, Prompt Engineering and AI Agents

**Learning goals** - Distinguish today's narrow AI from hypothetical AGI
and ASI. - Understand what multimodal systems process and how modalities
can be combined. - Write prompts with clear goals, context, constraints
and output formats. - Explain the architecture and operating loop of an
AI agent. - Identify practical engineering safeguards for tool-using
systems.

------------------------------------------------------------------------

# 6. Artificial General Intelligence (AGI)

## Definition

Artificial General Intelligence is a proposed level of AI capability in
which a system can learn, understand and perform a broad range of
intellectual tasks across different domains, adapting to unfamiliar
situations rather than being limited to one narrow task.

There is no universally accepted definition, benchmark or test that
conclusively establishes AGI. Researchers and organizations may use
different criteria.

## Narrow AI vs AGI

  -----------------------------------------------------------------------
  Narrow AI                           Proposed AGI
  ----------------------------------- -----------------------------------
  Optimized for a bounded task or     Broad competence across many
  task family                         domains

  May fail outside its training or    Expected to adapt to unfamiliar
  design scope                        tasks

  Usually evaluated on defined tasks  Would require broad, robust
                                      evaluation

  Exists in deployed products         Status and definition remain
                                      debated
  -----------------------------------------------------------------------

A system can be very capable at coding, language or image analysis
without that alone proving it is generally intelligent.

## What capabilities might AGI require?

Depending on the definition, proposed capabilities could include: -
Learning new tasks with limited examples. - Transferring knowledge
between domains. - Planning over long horizons. - Reasoning under
uncertainty. - Using tools and correcting mistakes. - Adapting to
unfamiliar environments. - Maintaining coherent goals and context.

## A conceptual architecture

``` text
                 General-purpose AI system
                           |
       +-------------------+-------------------+
       |                   |                   |
   Perception          Memory / learning     Reasoning
       |                   |                   |
       +-------------------+-------------------+
                           |
                    Planning / goals
                           |
                    Tool interaction
                           |
                 Feedback and adaptation
```

This is a conceptual sketch, not a known blueprint for AGI. No single
agreed architecture is known to guarantee general intelligence.

## Why it matters

If systems become broadly capable, they could accelerate research,
education, engineering and scientific discovery. They could also create
challenges involving reliability, concentration of power, labour
transitions, security and control.

**Key takeaway:** AGI is a proposed broad capability level, not simply a
chatbot that answers many kinds of questions.

------------------------------------------------------------------------

# 7. Artificial Superintelligence (ASI)

## Definition

Artificial Superintelligence is a hypothetical AI capability level at
which a system substantially exceeds the strongest human performance
across nearly all relevant intellectual domains, potentially including
scientific research, strategy, engineering and social reasoning.

ASI has not been demonstrated. Discussions about it are scenarios and
forecasts, not descriptions of an existing system.

## AGI vs ASI

  -----------------------------------------------------------------------
  AGI                                 ASI
  ----------------------------------- -----------------------------------
  Broad, adaptable competence         Capability far beyond the best
                                      human performance

  Comparable to human generality in   Exceeds human capability across
  some definitions                    many domains

  Still a debated target and concept  More speculative future scenario
  -----------------------------------------------------------------------

## Why some researchers discuss rapid capability growth

One proposed scenario is recursive self-improvement: an AI system helps
design a more capable successor, which in turn improves the next system.
If improvement becomes faster and compounds, progress could accelerate.

``` text
AI system
   |
Helps improve model / tools / research process
   |
Improved successor
   |
Further improvement
   |
Potentially accelerating feedback loop
```

This is a possible scenario, not an inevitable outcome. Real-world
progress may be constrained by data, compute, energy, hardware,
experiments, economics, regulation and the difficulty of validating
improvements.

## Potential benefits and risks

**Potential benefits** - Faster scientific discovery. - Better modelling
of complex systems. - New engineering and medical research
capabilities. - Assistance with difficult global problems.

**Potential risks** - Systems pursuing objectives in unintended ways. -
Human oversight becoming ineffective. - Misuse by malicious actors. -
Concentration of economic or political power. - Competitive deployment
before adequate testing.

## Alignment and control questions

-   How do we specify objectives correctly?
-   How do we detect deceptive or unsafe behaviour?
-   Can we reliably interrupt or constrain a powerful system?
-   Who is accountable for deployment?
-   How do we distribute benefits and manage risks?

**Key takeaway:** ASI is a hypothetical system far beyond human
intellectual capability. The central questions are not only capability,
but also alignment, governance and control.

------------------------------------------------------------------------

# 8. Multimodal AI

## Definition

Multimodal AI can process, connect or generate information across more
than one modality---for example, text, images, audio, video and sensor
data.

A text-only model receives and produces text. A multimodal system may
accept a photo plus a question, interpret speech, summarize a video or
generate audio.

## Modalities

  Modality                Example input/output
  ----------------------- --------------------------------------------
  Text                    Questions, documents, code
  Image                   Photos, diagrams, screenshots
  Audio                   Speech, music, sound events
  Video                   Frames plus temporal information
  Sensor / spatial data   Motion, depth, location or device readings

## High-level architecture

``` text
Text --------> Text encoder --------\
Image -------> Vision encoder -------\
Audio -------> Audio encoder --------+--> Shared / aligned
Video -------> Frame + time encoder -/    representation
                                           |
                                  Fusion / reasoning model
                                           |
                           Text, speech, labels or actions
```

Actual systems vary: some use separate encoders, some process
modality-specific tokens, and some use unified architectures. The
diagram is a conceptual model.

## Example: a user asks about a meal photo

1.  The app captures a photo and a text question.
2.  The backend authenticates the user and checks permission.
3.  The vision pathway extracts visual information.
4.  The model combines image evidence with the text instruction.
5.  It returns a structured estimate or explanation.
6.  The application validates the output and asks the user to confirm
    uncertain details.

A photo alone may not reveal exact portion weight, ingredients or
cooking oil. The system should express uncertainty and allow correction
rather than pretending to know exact nutrition values.

## Example: workout video analysis

A multimodal system could combine video frames, spoken instructions and
timestamps to identify exercise phases or summarize a session. Any
safety-critical coaching needs careful validation.

## Product architecture example

``` text
Expo app
  |-- image / audio / text input
  |
Next.js API
  |-- authentication and authorization
  |-- file validation and secure storage
  |-- size / rate / cost limits
  |
Multimodal model service
  |-- vision / audio / text processing
  |
Schema validation + confidence / uncertainty handling
  |
User confirmation and saved result
```

## Applications

Accessibility, document understanding, visual search, voice assistants,
video summarization, industrial inspection, education and robotics.

## Limitations

-   A model can misread small text or visual details.
-   Audio and video can be ambiguous or noisy.
-   Temporal relationships may be missed.
-   Inputs can contain private or sensitive information.
-   Outputs can sound certain while being wrong.

**Key takeaway:** Multimodal AI connects multiple forms of information.
It is useful when the task depends on more than text alone.

------------------------------------------------------------------------

# 9. Prompt Engineering

## Definition

Prompt Engineering is the practice of designing and refining
instructions and input context so an AI model is more likely to produce
useful, accurate and appropriately formatted outputs.

A prompt is not merely a clever sentence. It can specify the task, role,
context, evidence, constraints, examples and expected output.

## A practical seven-part prompt framework

``` text
1. ROLE             Who should the model act as?
2. OBJECTIVE        What exactly must it do?
3. CONTEXT          What background does it need?
4. INPUT            What material should it use?
5. CONSTRAINTS      What must it avoid or obey?
6. OUTPUT FORMAT    What shape should the answer take?
7. SUCCESS CRITERIA How will we judge the result?
```

## Weak vs stronger prompt

**Weak:** "Make me a workout plan."

**Stronger:** "Act as a fitness-programming assistant. Create a
beginner-friendly three-day full-body plan. The user has access to
standard gym equipment and wants balanced strength development. Include
exercise, sets, reps, rest time and one technique cue per exercise.
Avoid medical claims. If essential information is missing, ask one
concise question. Return a Markdown table."

The stronger prompt reduces ambiguity and defines a usable output.

## Common prompting techniques

### 1. Zero-shot prompting

Ask directly without providing examples.

### 2. Few-shot prompting

Provide a few examples of the desired input-output pattern.

### 3. Structured-output prompting

Request JSON or another schema so software can validate the result.

### 4. Decomposition / prompt chaining

Break a complex task into smaller stages, such as extract facts →
analyze → draft → verify.

### 5. Context-grounded prompting

Provide trusted source material and instruct the model to base its
answer on that material. This reduces unsupported claims but does not
eliminate them.

### 6. Reasoning-oriented instructions

Ask the model to compare options, state assumptions, check edge cases or
provide a concise rationale. Such instructions do not guarantee
correctness.

## Prompt engineering vs context engineering

-   **Prompt engineering:** How instructions are written.
-   **Context engineering:** How the right information is selected,
    organized, retrieved and supplied to the model, including history,
    tools, memory and documents.

A beautifully written prompt cannot compensate for missing or incorrect
context.

## Developer example: structured output

``` ts
const prompt = `
You are a nutrition logging assistant.
Use only the information supplied by the user.
If portion size is unclear, return needs_confirmation: true.
Return:
{
  "food_name": "string",
  "estimated_quantity": "string",
  "needs_confirmation": true,
  "questions": ["string"]
}
`;
```

In production, use provider-supported structured output or a runtime
schema validator. A prompt that says "return JSON" is not, by itself, a
guarantee of valid JSON.

## Good prompting habits

-   State the task and audience clearly.
-   Provide relevant, trustworthy context.
-   Define constraints and output format.
-   Ask the model to flag missing information.
-   Use examples where consistency matters.
-   Validate outputs in code.
-   Evaluate prompts on a representative test set.
-   Treat prompt injection and untrusted input as security concerns.

**Key takeaway:** Prompt engineering improves the instructions; reliable
applications also need good context, validation, evaluation and
security.

------------------------------------------------------------------------

# 10. AI Agents

## Definition

An AI agent is a system that uses a model to pursue a goal by observing
context, deciding what to do and, when permitted, taking actions through
tools. It may repeat this cycle based on tool results and feedback.

A chatbot primarily responds to messages. An agent can also select
tools, execute steps and adapt its plan. The boundary is not absolute:
products can combine chat and agent behaviour.

## Core components

``` text
                 USER GOAL
                    |
              Instructions
                    |
             Model / planner
                    |
             Choose next step
                    |
          +---------+----------+
          |                    |
       Answer             Call a tool
                               |
                      Tool execution layer
                               |
                         Tool result
                               |
                       Update context
                               |
                       Continue / stop
```

Typical components: 1. **Model:** Interprets context and selects a next
step. 2. **Instructions:** Define role, goal, boundaries and policies.
3. **Tools:** APIs or functions the agent is allowed to call. 4.
**Memory / state:** Relevant information retained across steps. 5.
**Orchestrator:** Manages the loop, limits, retries and execution. 6.
**Feedback:** Tool results or user responses used to decide what happens
next.

Not every agent needs persistent memory or multiple agents.

## The agent loop

``` text
Observe -> Reason / plan -> Act -> Observe result
    ^                                  |
    |                                  |
    +----------- repeat ---------------+
                   |
             Stop / respond
```

The loop must have stopping conditions and limits. Otherwise an agent
may repeat actions, waste money or run indefinitely.

## Example: personal fitness assistant

A user asks: "Summarize my training week and suggest a realistic next
session."

The agent might: 1. Call `getUserProfile()`. 2. Call
`getWorkoutHistory()`. 3. Call `getTrainingPreferences()`. 4. Summarize
completed sessions. 5. Draft a suggestion within the user's constraints.
6. Ask for confirmation before saving or changing a plan.

The agent should only access the authenticated user's records. The
backend must enforce authorization; a prompt instruction alone is not a
security boundary.

## Chatbot vs agent

  Chatbot-style flow                 Agent-style flow
  ---------------------------------- --------------------------------------
  Responds to a user message         Works toward a goal
  Often one response per turn        May execute multiple steps
  Usually no external action         Can call permitted tools
  Context may be conversation-only   May use state, memory and tools
  Output is mainly a response        Output may include completed actions

## Common agent patterns

-   **Tool-using agent:** Calls APIs, databases or search.
-   **Planning agent:** Breaks a goal into steps.
-   **ReAct-style loop:** Alternates reasoning-oriented planning with
    actions and observations.
-   **Multi-agent system:** Several specialized agents coordinate. This
    adds complexity and is not automatically better.

## Example TypeScript-style tool design

``` ts
const tools = {
  getWorkoutHistory: async ({ userId, days }: {
    userId: string;
    days: number;
  }) => {
    // Query only records belonging to this authenticated user.
    return db.workoutSession.findMany({
      where: { userId },
      take: days
    });
  }
};
```

The authenticated `userId` should come from trusted server-side session
context, not from an arbitrary model-generated argument. Validate tool
arguments and permissions before executing.

## Essential safeguards

-   **Least privilege:** Give each tool only the access it needs.
-   **Authorization:** Enforce access on the server for every request.
-   **Validation:** Validate tool inputs and outputs.
-   **Human approval:** Require confirmation for consequential actions.
-   **Limits:** Cap steps, time, retries, tokens and spend.
-   **Audit logs:** Record actions and results safely.
-   **Idempotency:** Prevent duplicate effects when a call is retried.
-   **Prompt-injection defence:** Treat retrieved documents and
    user-provided content as untrusted data.
-   **Failure handling:** Make timeouts, partial completion and rollback
    explicit.

## When should you use an agent?

Use an agent when the task requires flexible multi-step decisions or
tool selection. Prefer a normal function or deterministic workflow when
the steps are fixed. Agents add latency, cost and failure modes;
autonomy should be earned by testing.

**Key takeaway:** An agent is not just an LLM with a fancy prompt. It is
a controlled system around a model, tools, state, orchestration and
safeguards.

------------------------------------------------------------------------

# Practical assignment: design a personal fitness agent

Design a read-only first version. It can retrieve and summarize
information but cannot modify user data.

Potential tools: - `getUserProfile()` - `getWorkoutHistory(days)` -
`getNutritionSummary(dateRange)` - `getTrainingPreferences()`

Write: 1. The agent's goal and boundaries. 2. The tools it needs and
why. 3. What identity and permissions each tool requires. 4. The
sequence it should follow for a weekly summary. 5. What it should do if
data is missing or conflicting. 6. Which actions, if any, would require
user confirmation. 7. How you would test hallucinations, wrong-user
access, repeated tool calls and timeouts.

**Suggested first release:** Read-only summary + recommendation draft.
Add write actions only after authorization, audit and confirmation flows
are tested.

------------------------------------------------------------------------

# Day 2 assessment

Try the questions before checking the answer key.

1.  What best describes AGI?
    -   A. A model that only classifies images
    -   B. Broad, adaptable competence across many intellectual tasks
    -   C. A database with many records
    -   D. Any chatbot
2.  What best distinguishes ASI from AGI?
    -   A. ASI is a smaller model
    -   B. ASI is hypothetical capability substantially beyond human
        intellectual performance
    -   C. ASI only understands images
    -   D. ASI is another name for automation
3.  What makes an AI system multimodal?
    -   A. It has many users
    -   B. It processes or generates more than one type of modality
    -   C. It uses only text
    -   D. It has multiple servers
4.  Which is a good prompt-engineering practice?
    -   A. Keep the objective vague
    -   B. Omit constraints
    -   C. Specify context, task, constraints and output format
    -   D. Assume every response is correct
5.  What is context engineering mainly concerned with?
    -   A. Choosing and organizing relevant information supplied to the
        model
    -   B. Changing the computer's wallpaper
    -   C. Increasing font size
    -   D. Removing all instructions
6.  What is a defining feature of an AI agent?
    -   A. It must be conscious
    -   B. It can use tools and take steps toward a goal
    -   C. It can only generate poems
    -   D. It never makes mistakes
7.  In an agent architecture, what is a tool?
    -   A. A permitted function or external capability the agent can
        call
    -   B. A model's hidden thought
    -   C. A training dataset only
    -   D. A user password
8.  Where should user-data authorization be enforced?
    -   A. Only in the prompt
    -   B. Only in the mobile UI
    -   C. On the trusted server / tool execution boundary
    -   D. Nowhere if the model is capable
9.  Why should agents have step and cost limits?
    -   A. To make outputs longer
    -   B. To prevent runaway loops and uncontrolled resource use
    -   C. To avoid all tool use
    -   D. To remove the need for testing
10. When is a deterministic workflow often preferable to an agent?

-   A. When the steps are fixed and predictable
-   B. When no one knows the goal
-   C. Whenever a model is available
-   D. Never

## Day 2 answer key with explanations

1.  **B --- Broad, adaptable competence.** AGI refers to a proposed
    general capability across domains, not one narrow task.
2.  **B --- Beyond-human intellectual performance.** ASI is a more
    speculative capability level beyond AGI.
3.  **B --- More than one modality.** Modalities include text, images,
    audio, video and sensor data.
4.  **C --- Specify task, context, constraints and format.** This
    reduces ambiguity and makes outputs easier to evaluate.
5.  **A --- Select and organize model context.** Context engineering
    includes relevant documents, history, tools and memory.
6.  **B --- Tool use toward a goal.** Agents can decide on and execute
    permitted actions in a controlled loop.
7.  **A --- A permitted function or capability.** Examples include
    querying a database or calling an API.
8.  **C --- Trusted server/tool boundary.** Prompts and client-side
    checks are not security enforcement.
9.  **B --- Prevent runaway execution and spend.** Agents need bounded
    loops, retries and budgets.
10. **A --- Fixed and predictable steps.** A normal function or workflow
    is usually simpler, cheaper and easier to test.

## Day 2 self-check

You should now be able to distinguish AGI from ASI, sketch a multimodal
pipeline, write a structured prompt, explain an agent loop and identify
at least five production safeguards.

------------------------------------------------------------------------

# Day 3 preview

11. AI Hallucinations\
12. Open-Source AI\
13. Virtual Reality (VR)\
14. Augmented Reality (AR)\
15. Mixed Reality (MR)
