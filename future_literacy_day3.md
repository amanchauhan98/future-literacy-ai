# Future Literacy Index --- Day 3

## Level 1 · Concepts 11--15

**Topics:** AI Hallucinations, Open-Source AI, Virtual Reality (VR),
Augmented Reality (AR), Mixed Reality (MR)

**Learning goals:** Understand AI reliability; distinguish open-source
from open-weight models; explain VR/AR/MR architecture; design an AI +
XR concept with appropriate safeguards.

------------------------------------------------------------------------

# 11. AI Hallucinations

## Definition

An AI hallucination occurs when an AI system generates false,
fabricated, unsupported or evidence-inconsistent information while
presenting it as if it were true. Example: an AI coding assistant
confidently names a `validateUserSession()` function in your repository
even though that function does not exist.

Hallucination is not necessarily intentional deception. A language model
generates outputs from learned patterns; fluent language is not the same
as verified knowledge.

## Why hallucinations happen

1.  **Missing knowledge:** the model lacks the required information.
2.  **Ambiguous prompts:** the question has several interpretations.
3.  **Weak context:** supplied documents do not contain enough evidence.
4.  **Outdated information:** learned knowledge may not reflect recent
    changes.
5.  **Statistical generation:** a plausible continuation can still be
    wrong.
6.  **Poor retrieval:** RAG retrieves irrelevant or misleading
    documents.
7.  **Tool failures:** an API returns incomplete, stale or erroneous
    information.

## Technical flow

``` text
User question
     |
     v
Prompt + available context
     |
     v
Retrieval / tool results (if used)
     |
     v
LLM inference
     |
     +---------------------+
     |                     |
     v                     v
Evidence-grounded       Unsupported
response                plausible response
     |                     |
     v                     v
Verify sources          Hallucination risk
```

## Reducing hallucinations

**1. Retrieval-Augmented Generation (RAG)**

``` text
Question -> Search / embedding
         -> Retrieve relevant documents
         -> Check relevance and permissions
         -> Question + evidence sent to LLM
         -> Generate answer
         -> Validate claims and citations
```

RAG can reduce unsupported answers when retrieval is relevant and
sources are reliable. It does not guarantee correctness.

**2. Tool calling:** use a trusted tool for exact or changing facts.
Examples: weather API for current weather, package registry for latest
versions, authenticated database query for a user's workout history.

**3. Structured-output validation:** use a schema to check response
shape and types.

``` ts
import { z } from "zod";

const WorkoutSchema = z.object({
  exercise: z.string(),
  sets: z.number().int().positive(),
  reps: z.number().int().positive(),
});

const result = WorkoutSchema.safeParse(aiResponse);
if (!result.success) throw new Error("Invalid AI response");
```

Schema validation does not prove factual correctness.

**4. Explicit uncertainty:** distinguish verified facts, estimates,
assumptions and unknowns. Do not force an answer when evidence is
missing.

**5. Human verification:** important health, financial, legal,
safety-related or irreversible decisions need appropriate human review.

## Software-engineering example

When asking AI to fix an authentication bug: inspect the actual
repository; require exact file/function references; verify the code
path; run tests, lint and type checks; review authorization and security
implications.

**Implications:** Generated code needs review; students must verify
claims; businesses face financial/reputational risk; synthetic
misinformation can spread; trustworthy AI needs evidence, transparency,
accountability and oversight.

**Key takeaway:** RAG supplies evidence, tools supply external facts,
validation checks structure and humans provide oversight. These
safeguards complement one another.

------------------------------------------------------------------------

# 12. Open-Source AI

## Definition

Open-Source AI refers to AI systems and related components made
available for people to inspect, use, modify, adapt or redistribute
under specified terms. An open-source software library is not
automatically the same as an openly available AI model.

An AI release may provide model weights, inference code, training code,
training data or descriptions, documentation and evaluation results.
Some releases provide only a subset.

## Open-source vs open-weight AI

  -----------------------------------------------------------------------
  Open-source AI                      Open-weight AI
  ----------------------------------- -----------------------------------
  Aims for broader openness under     Makes trained model weights
  applicable definitions              available

  May include code, data information  May not disclose training data or
  and reproducibility materials       full training process

  Supports inspection and             Supports running or fine-tuning
  modification under its terms        weights, subject to license

  Openness depends on the full        Weights alone do not make
  release                             everything open
  -----------------------------------------------------------------------

Always inspect the actual license, including commercial-use
restrictions.

## Self-hosted inference architecture

``` text
Frontend (Expo / React / Web)
          |
          v
Backend API
(authentication, permissions, limits)
          |
          v
Inference server / runtime
          |
          v
Model weights in RAM / GPU VRAM
          |
          v
Tokenize -> model computation -> decode
          |
          v
Generated response
```

Typical flow: obtain weights under the license; load into memory;
tokenize input; run neural-network computations; generate tokens; decode
text; return response.

Local inference does not automatically mean private. Logs, telemetry,
network access and data handling still matter.

## Examples and ecosystems

-   **Llama:** Meta model family; terms vary by release ---
    https://www.llama.com/
-   **Mistral AI:** Mix of open-weight and commercial models ---
    https://mistral.ai/
-   **Qwen:** Language, coding and multimodal model family ---
    https://qwen.ai/
-   **Hugging Face:** Model, dataset and tooling platform ---
    https://huggingface.co/

## Local vs cloud AI

  -----------------------------------------------------------------------
  Local / self-hosted                 Cloud
  ----------------------------------- -----------------------------------
  Runs on your device or              Runs on provider infrastructure
  infrastructure                      

  More control over data location     Data is sent to a remote service

  Can work offline after setup        Usually needs connectivity

  You manage hardware and maintenance Provider manages most
                                      infrastructure

  Performance depends on your         May access large-scale accelerators
  hardware                            
  -----------------------------------------------------------------------

## Example: private coding assistant

``` text
Laptop / phone
      |
Private network (e.g. VPN)
      |
Self-hosted inference API
      |
Open-weight coding model
      |
Response to developer
```

Do not expose an unauthenticated inference endpoint publicly. Add
authentication, network restrictions, resource limits, monitoring and
logging controls.

**Advantages:** deployment control, customization, less provider
dependency, potential data-residency benefits, community
experimentation.

**Challenges:** GPU/RAM requirements, maintenance, licensing
restrictions, security and supply-chain risks, performance limitations,
and responsibility for updates and safeguards.

**Key takeaway:** Open-weight AI can give developers more control, but
openness, licensing, privacy and security must be evaluated separately.

------------------------------------------------------------------------

# 13. Virtual Reality (VR)

## Definition

Virtual Reality places a person inside a computer-generated immersive
environment. A user wears a VR headset and experiences a simulated 3D
world rather than simply looking at a normal screen.

Examples: virtual museums, training simulations, virtual offices and
immersive games.

## Main components

1.  **Head-mounted display (HMD):** screens and lenses in front of the
    eyes.
2.  **Tracking sensors:** track head position and orientation.
3.  **Rendering engine:** generates the 3D scene.
4.  **Controllers / hand tracking:** detect interaction.
5.  **Spatial audio:** creates directional sound.
6.  **Haptics:** provides tactile feedback.

## VR architecture

``` text
Head / body movement + controller input
                  |
                  v
             Tracking
          (IMU, cameras)
                  |
                  v
       VR application / engine
        (Unity, Unreal, WebXR)
                  |
                  v
           3D scene rendering
              /       \
             v         v
        Left-eye    Right-eye
          image       image
             \         /
              v       v
               VR headset
```

The eyes receive slightly different perspectives, creating stereoscopic
depth.

## Six Degrees of Freedom (6DoF)

-   **Translation:** X (left/right), Y (up/down), Z (forward/backward).
-   **Rotation:** pitch (tilt up/down), yaw (turn left/right), roll
    (tilt sideways).

3DoF tracks rotation only. 6DoF tracks both position and rotation,
allowing more natural movement through virtual space.

## Why latency matters

If the user turns their head but the scene updates late, the visual
system detects a mismatch between physical movement and displayed
motion. This can cause discomfort or motion sickness. VR therefore needs
low motion-to-photon latency, stable tracking, consistent frame rates
and efficient rendering.

**Applications:** education, healthcare training and rehabilitation,
manufacturing, architecture, gaming and remote collaboration.

**Risks:** cost, motion sickness, fatigue, physical safety,
movement/eye-tracking privacy and possible social isolation.

**Key takeaway:** VR replaces the visible environment with a digital
one. Its goal is immersion and presence.

------------------------------------------------------------------------

# 14. Augmented Reality (AR)

## Definition

Augmented Reality overlays digital information onto the real-world
environment. The physical world remains visible while digital elements
are added.

Examples: virtual furniture in a room, navigation arrows over a camera
view, face filters, repair instructions over machinery.

## How AR works

1.  Camera captures the real-world scene.
2.  Sensors provide motion and orientation.
3.  Computer vision detects features, surfaces or objects.
4.  Tracking estimates device position and movement.
5.  World understanding estimates planes, depth or geometry.
6.  Rendering places digital content in the camera view.

## AR architecture

``` text
Camera + device sensors
          |
          v
Tracking + computer vision
          |
          v
World coordinate system
(position, scale, orientation)
          |
          v
AR rendering engine
          |
          v
Camera view + digital overlay
```

## SLAM

**Simultaneous Localization and Mapping (SLAM)** allows a device to
estimate its own position while building or updating a map of the
surrounding environment.

The device identifies visual features and estimates how it moves
relative to them. This helps keep a virtual object anchored to a
physical location.

## AR tracking methods

  -----------------------------------------------------------------------
  Method                  How it works            Example
  ----------------------- ----------------------- -----------------------
  Marker-based            Recognizes a known      Scan a printed marker
                          visual marker           

  Markerless              Detects surfaces and    Place a virtual chair
                          environmental features  on a floor

  Location-based          Uses GPS, compass and   Location-aware
                          location                navigation

  Object-based            Recognizes a specific   Product information
                          object                  overlay
  -----------------------------------------------------------------------

## Example: AR furniture application

``` text
Open mobile camera
       |
Scan room
       |
Detect floor / surfaces
       |
Select 3D sofa model
       |
Place object in world coordinates
       |
Move / rotate / resize sofa
       |
View placement in the real room
```

The sofa should remain anchored in the same physical location as the
user moves the phone.

## Development technologies

-   **ARKit:** Apple's AR framework.
-   **ARCore:** Google's AR platform for supported Android devices.
-   **WebXR:** Web APIs for immersive and augmented experiences,
    depending on browser/device support.
-   **Unity / Unreal Engine:** Real-time 3D development engines.

For React Native / Expo, AR often needs native platform capabilities or
compatible libraries. It is not simply a React component with a camera
background.

**Applications:** retail visualization, navigation, tourism, industrial
repair, education, healthcare visualization, marketing and fitness cues.

**Risks:** incorrect overlays, camera privacy, distraction, device
compatibility and tracking failures in difficult environments.

**Key takeaway:** AR adds digital content to the real world while
keeping the physical environment visible.

------------------------------------------------------------------------

# 15. Mixed Reality (MR)

## Definition

Mixed Reality combines physical and digital environments so digital
objects can be aware of, positioned within and interact with the
physical world.

Examples: a virtual screen attached to a real wall; a digital ball
rolling across a real table; a virtual character hiding behind a real
sofa; multiple people interacting with the same anchored 3D object.

The AR/MR boundary is not universally standardized. In common usage, MR
implies deeper spatial understanding and interaction.

## MR architecture

``` text
Physical environment
(room, walls, floor, furniture)
             |
             v
Spatial sensing
(cameras, depth, hand / eye tracking)
             |
             v
Spatial mapping
(mesh, planes, depth, anchors)
             |
             v
MR interaction engine
(physics, occlusion, gestures, audio)
             |
             v
Combined physical + digital experience
```

## Key MR technologies

1.  **Spatial mapping:** builds a representation of walls, floors,
    objects and relationships.
2.  **Spatial anchors:** define a position/orientation where a virtual
    object can stay.
3.  **Occlusion:** one object correctly blocks another. A virtual ball
    behind a real table should be hidden by the table.
4.  **Depth sensing:** estimates distance to physical objects for
    realistic placement.
5.  **Hand and eye tracking:** enables gesture, gaze or controller
    interaction.

## Example: MR fitness training

1.  Headset scans the room.
2.  A virtual exercise trainer appears in the physical space.
3.  A 3D skeleton demonstrates a movement.
4.  The user follows the movement.
5.  Tracking compares movement patterns.
6.  Feedback appears in the environment.

Accurate exercise analysis requires carefully validated tracking and
coaching logic.

## VR vs AR vs MR

  -----------------------------------------------------------------------
  Feature           VR                AR                MR
  ----------------- ----------------- ----------------- -----------------
  Real world        Usually no        Yes               Yes, often
  visible                                               passthrough or
                                                        transparent
                                                        optics

  Digital           Entirely virtual  Overlay           Spatially
  environment                                           integrated

  Physical-world    Not required      Varies            Usually more
  understanding                                         extensive

  Real-surface      Not central       Sometimes         Key capability
  interaction                                           

  Example           Virtual classroom Navigation        Virtual object
                                      overlay           anchored to real
                                                        table
  -----------------------------------------------------------------------

## XR

**Extended Reality (XR)** is an umbrella term commonly used for VR, AR
and MR.

**Applications:** medical training, industrial design, architecture,
education, collaboration, remote assistance, fitness and entertainment.

**Risks:** mapping accuracy, headset cost and comfort, sensitive
eye/hand/room data, ownership of persistent virtual objects and physical
hazards.

**Key takeaway:** MR makes digital objects spatially aware and
interactive with the physical world. It moves computing beyond flat
screens.

------------------------------------------------------------------------

# How concepts 11--15 connect

``` text
AI reliability
   |
   +-- AI Hallucinations
   |      +-- RAG
   |      +-- Tool verification
   |      +-- Evaluation and human review
   |
   +-- Open-Source AI
          +-- Model control
          +-- Self-hosting
          +-- Customization

Immersive computing
   |
   +-- VR: fully virtual environment
   |
   +-- AR: digital overlay on real world
   |
   +-- MR: spatially integrated digital objects
          |
          +-- XR is the broader umbrella
```

AI can be combined with VR, AR and MR. A multimodal assistant could
interpret what a user sees through an MR headset and provide contextual
instructions.

------------------------------------------------------------------------

# Hands-on assignment: AI + XR Fitness Coach

## Project idea

Design a fitness experience where a user wears an MR headset and
receives an interactive exercise demonstration.

## Design questions

1.  How will the system understand the physical environment?
2.  How will it display a virtual exercise trainer?
3.  How will it track body movement?
4.  Where could AI hallucinations create problems?
5.  Would you use an open-weight model or a cloud model? Why?
6.  What information should require human verification?

## Proposed architecture

``` text
MR headset
   |
   +-- Cameras / depth sensors
   +-- Body / hand tracking
   |
   v
MR application (Unity / Unreal)
   |
   +-- Spatial mapping
   +-- 3D exercise visualization
   +-- Movement tracking
   |
   v
Backend API
   |
   +-- Authentication
   +-- Workout history
   +-- Exercise database
   |
   v
AI service
   |
   +-- Movement analysis
   +-- Exercise explanation
   +-- Grounded recommendations
   |
   v
Validated feedback to user
```

## Deliverables

-   [ ] One architecture diagram.
-   [ ] One user journey.
-   [ ] Three potential failure scenarios.
-   [ ] Five test cases.
-   [ ] A short explanation of privacy and security requirements.

You do not need to build a headset application. The goal is to
understand how the technologies work together.

------------------------------------------------------------------------

# Day 3 assessment

Try answering before checking the key.

1.  What is an AI hallucination?
    -   A. AI becoming conscious
    -   B. AI generating false or unsupported information as if it were
        true
    -   C. AI refusing a request
    -   D. AI processing images
2.  What is the primary purpose of RAG?
    -   A. Make the model physically larger
    -   B. Replace the neural network
    -   C. Retrieve relevant external information and provide it as
        context
    -   D. Guarantee every answer is correct
3.  Which statement about open-weight models is correct?
    -   A. Every open-weight model has fully open training data
    -   B. Open weights always mean unrestricted commercial use
    -   C. Weights are available, but other components and licensing may
        remain restricted
    -   D. They can only run without the internet
4.  What is a major advantage of self-hosting an AI model?
    -   A. You never need hardware
    -   B. You gain greater control over deployment and data handling
    -   C. The model cannot hallucinate
    -   D. It always performs better than cloud models
5.  What does 6DoF mean in VR?
    -   A. Six different screens
    -   B. Six degrees of freedom: three translations and three
        rotations
    -   C. Six virtual users
    -   D. Six dimensions of AI
6.  Why is low latency important in VR?
    -   A. It improves database storage
    -   B. It reduces mismatch between physical movement and displayed
        motion
    -   C. It increases the number of virtual objects
    -   D. It removes the need for tracking
7.  What is SLAM used for in AR?
    -   A. Generating music
    -   B. Compressing images
    -   C. Estimating device location while mapping the surrounding
        environment
    -   D. Training an LLM
8.  What is a key difference between AR and MR?
    -   A. AR is always offline
    -   B. MR generally provides deeper spatial understanding and
        interaction with the physical environment
    -   C. MR cannot display digital objects
    -   D. AR requires a VR headset
9.  What does occlusion mean in MR?
    -   A. A model is being trained
    -   B. A virtual object is deleted
    -   C. One object correctly hides another when it is in front of it
    -   D. A user loses internet access
10. What is XR?

-   A. A new programming language
-   B. An umbrella term for VR, AR and MR
-   C. A type of database
-   D. A machine-learning loss function

## Day 3 answer key with explanations

1.  **B --- False or unsupported information presented as true.**
    Fluency and confidence do not establish correctness.
2.  **C --- Retrieve relevant external information.** RAG supplies
    evidence but cannot guarantee a correct answer.
3.  **C --- Weights can be available while other parts remain
    restricted.** Check the license and release details.
4.  **B --- Greater deployment and data-handling control.** Self-hosting
    also makes you responsible for infrastructure and security.
5.  **B --- Three translations and three rotations.** X, Y, Z plus
    pitch, yaw and roll.
6.  **B --- Reduce movement/display mismatch.** Excessive latency can
    cause discomfort or motion sickness.
7.  **C --- Localization while mapping.** SLAM estimates device position
    and builds or updates a map.
8.  **B --- Deeper spatial understanding.** The AR/MR boundary is not
    perfectly standardized, but MR usually integrates digital objects
    more deeply with real space.
9.  **C --- Correct visual blocking.** A nearer object hides the part of
    a farther object behind it.
10. **B --- Extended Reality.** XR is the umbrella term for VR, AR and
    MR.

## Your Day 3 result

**10/10 --- Excellent work!** Your submitted answers matched all ten
correct answers.

------------------------------------------------------------------------

# Day 4 preview

Concepts 16--20: 1. Robotics 2. Quantum Computing 3. Foundation Models
4. Small Language Models (SLMs) 5. Neural Networks
