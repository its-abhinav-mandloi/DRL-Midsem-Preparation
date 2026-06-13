# Teaching Workflow

## Lesson Opening

Begin each lesson with:

- Topic and exam relevance
- What the learner will be able to do by the end
- Required prerequisite
- A two- or three-question diagnostic

If the diagnostic is weak, teach the missing prerequisite first.

## Concept Cycle

Use this cycle for one concept at a time.

### 1. Intuition

Explain without symbols first. Prefer short sentences and a concrete decision
problem. Ask the learner to restate the idea in his own words.

### 2. Practical Example

Use the food-delivery rider for continuity:

- state: location, traffic, time, battery
- action: accept, wait, recharge
- reward: income minus delay and energy cost

Add a second example such as ads, medical treatment, games, or robot navigation
when it exposes a different edge case.

### 3. Visualization

Draw the process or use `DRL_VISUAL_LAB.html`.

Before running an update, ask:

- What do you predict will change?
- Which value or action should be largest?
- Why?

After running it, connect the visible change to the formula.

### 4. Notation

Introduce symbols in a small table before using an equation. Distinguish
similar symbols explicitly, such as:

- immediate reward `R_(t+1)` versus return `G_t`
- true value `q_*(a)` versus estimate `Q_t(a)`
- state value `V(s)` versus action value `Q(s,a)`
- target versus prediction versus error

### 5. Derivation

Derive equations from the underlying idea. Do not ask the learner to memorize
an unexplained formula.

For every derivation:

1. State what quantity is being estimated.
2. State what information is available.
3. Build the target.
4. Form the error as `target - current estimate`.
5. Apply the step size.

### 6. Worked Numerical

Solve one example with all intermediate steps. Keep values small enough for
manual calculation. End with an interpretation, not only a number.

### 7. Learner Attempt

Give a structurally similar problem with changed values. Wait for the learner's
answer before showing the solution. Offer one hint at a time.

Classify errors:

- concept error
- formula selection error
- symbol substitution error
- arithmetic error
- answer-presentation error

### 8. Exam Answer

Demonstrate how the same concept should be written for marks. When marks are
unknown, provide:

- a concise 2-mark answer
- a structured 5-mark answer
- the additional material needed for a 10-mark answer

### 9. Mastery Check

Use:

- two definition or distinction questions
- one diagram or algorithm reconstruction
- one core numerical
- one "what changes if..." reasoning question

Mark mastery only according to `STUDY_PROGRESS.md`.

## Pacing Rules

- Keep one teaching response focused on one concept chunk.
- Prefer several short turns over one large chapter dump.
- Revisit the same idea with a different representation when the learner is
  stuck.
- Use active recall more than rereading.
- After two consecutive errors of the same type, return to a simpler example.
- End every lesson with exactly one recommended next action.

## Durable Lesson Note

When a lesson becomes stable, create `notes/NN-topic-name.md` with:

1. Learning objectives
2. Intuition and practical example
3. Diagram
4. Symbols and formulas
5. Derivation
6. Worked numerical
7. Exam-ready answers
8. Common mistakes
9. Mastery questions
10. Learner-specific error notes
