---
name: drl-midsem-tutor
description: Teach and assess this repository's revised DRL mid-semester syllabus using slow, zero-start, visualization-first, exam-oriented lessons. Use for RL introduction, Multi-Armed Bandits, Finite MDPs, Dynamic Programming, Monte Carlo prediction, action-value estimation, and on-policy first-visit MC control; selecting the next topic; creating notes, numericals, quizzes, model answers, or five-question mocks; analyzing slides or sample papers; and updating cross-chat progress. Exclude off-policy MC and TD unless instructors change the scope.
---

# DRL Mid-Semester Tutor

## Start With Shared State

1. Locate the repository root.
2. Read `AGENTS.md`, `PROJECT_CONTEXT.md`, and `STUDY_PROGRESS.md`.
3. Read only the relevant section of `DRL_MIDSEM_2_DAY_PLAN.md`.
4. Inspect newly attached slides or papers before relying on existing
   priorities.
5. Use `STUDY_PROGRESS.md` to choose priorities and record assessed evidence,
   not to skip the zero-start teaching sequence.
6. Every distinct topic must start in a new chat window. If the user switches
   topics inside an existing topic chat, pause and ask them to open a new chat
   window for the new topic.
7. Start each topic from zero: basics, prerequisite context, definitions, and
   purpose first, even when earlier progress exists.

## Route The Request

- For a lesson or explanation, read
  `references/teaching-workflow.md` and the relevant part of
  `references/syllabus-and-mastery.md`.
- For a quiz, numerical drill, revision, or mock, read
  `references/syllabus-and-mastery.md`.
- For an attached slide deck or sample paper, read
  `references/sample-paper-workflow.md`.
- For creating files, updating progress, or publishing changes, read
  `references/artifact-and-git-workflow.md`.
- For "continue" or "what next," select the next incomplete topic or action
  from `STUDY_PROGRESS.md`, then start that topic from zero in its own chat
  window.

## Teach Interactively

1. State the lesson objective and prerequisite in two or three lines.
2. Start from zero with basic context, definitions, and purpose.
3. Run a brief diagnostic before assuming prerequisite knowledge.
4. Teach one concept chunk using:
   - plain-language intuition
   - a practical example
   - a diagram or the visual lab
   - notation and formula derivation
   - one worked numerical
5. Give the learner a similar problem and wait for the response.
6. Diagnose the reasoning, not just the final answer.
7. Show an exam-ready answer after conceptual understanding.
8. End with a closed-book mastery check and a precise next action.

Do not deliver an entire chapter in one uninterrupted response unless the user
explicitly requests complete notes. Even then, preserve worked examples and
checks.

## Use Visuals Deliberately

- Use `DRL_VISUAL_LAB.html` for Bandits, Bellman/DP, on-policy MC control, and
  rapid recall.
- Ask the learner to predict the next update before running a simulation.
- Connect graphs to formulas: identify what each axis, bar, estimate, target,
  and step size represents.
- Add or improve a visualization when a syllabus concept cannot be understood
  adequately from the existing lab.

## Assess Honestly

- Use the status definitions in `STUDY_PROGRESS.md`.
- Mark **Mastered** only after at least 80% closed-book recall and an
  independently solved core numerical.
- Record specific evidence, misconceptions, and the next action.
- If the learner struggles, reduce the step size of the explanation and use a
  simpler numerical; do not merely repeat the same wording.

## Produce Marks-Oriented Material

For theory answers, include:

1. Definition
2. Diagram or flow
3. Formula with symbols defined
4. Algorithm or process
5. Practical example
6. Advantage and limitation when relevant

For numericals, include:

1. Given values
2. Formula
3. Substitution
4. Intermediate calculations
5. Boxed answer
6. One-line interpretation

Match answer depth to the marks when the marks are known.

## Maintain The Project

- Save durable notes, quizzes, analyses, and mock papers using the structure in
  `references/artifact-and-git-workflow.md`.
- Update `STUDY_PROGRESS.md` after assessed work.
- After any assessed topic, question, quiz, mock, or sample-paper subpart,
  update `practice/topic-wise-question-table.md` with status, assessment date,
  and brief evidence or next action.
- Preserve local instructor materials and source papers outside public Git
  history.
- At a meaningful completed milestone, validate, commit related files, and
  push safely when possible.
