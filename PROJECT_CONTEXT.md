# Shared Project Context

## Learner

- The learner missed most DRL lectures.
- The learner describes himself as a slow learner.
- He understands best through visualizations and real-time or practical
  examples.
- He wants detailed, step-by-step teaching aimed at full marks.
- He plans to attach professor slides and sample mid-semester papers in later
  chats.
- Explanations should be patient, concrete, and interactive rather than dense
  lecture-note dumps.

## Time And Exam Pattern

- This context was established on Saturday, June 13, 2026.
- The learner said the exam was in the next two days, so the current working
  assumption is Monday, June 15, 2026. Replace this with the confirmed date
  when evidence is provided.
- The professor's slide states that the mid-semester examination is worth 30%.
- It states that there will be four questions with sub-parts.
- Full marks are the preparation target, not a guaranteed outcome.

## Confirmed Syllabus

1. Introduction to Reinforcement Learning
2. Multi-Armed Bandit Problem
3. Markov Decision Process framework
4. Dynamic Programming solution
5. Monte Carlo methods
   - MC prediction
   - MC control
   - Incremental MC
6. Temporal-Difference learning

## Teaching Strategy

Use the same learning loop for every concept:

1. Explain the intuition in plain language.
2. Connect it to a practical example.
3. Show a diagram or interactive visualization.
4. Introduce and derive the mathematics.
5. Solve one numerical step by step.
6. Ask the learner to solve a similar question.
7. Show how to write the answer for marks.
8. Test recall and record evidence of mastery.

The food-delivery rider is the primary connecting example:

- RL: learn actions that maximize long-term income.
- MAB: choose among restaurants at one fixed location.
- MDP: location, traffic, time, and battery form changing states.
- DP: plan when transition probabilities and rewards are known.
- MC: learn from completed delivery shifts.
- TD: update after each delivery transition.

## Lesson Order

1. RL fundamentals
2. MDP framework and Bellman equations
3. Dynamic Programming
4. MAB foundations
5. Advanced MAB exploration methods
6. Monte Carlo prediction
7. Monte Carlo control
8. Temporal-Difference learning
9. DP versus MC versus TD revision
10. Timed mock examination and error repair

The order may change when sample-paper evidence shows a different priority.

## Existing Assets

- `DRL_MIDSEM_2_DAY_PLAN.md`: full timetable and exam strategy
- `DRL_VISUAL_LAB.html`: interactive Bandit, Bellman/DP, MC/TD, and recall lab
- `STUDY_PROGRESS.md`: cross-chat progress and evidence
- `.agents/skills/drl-midsem-tutor/`: reusable tutoring workflow
- `Materials/`: local professor-provided materials, excluded from Git
- `Recordings/`: local lecture recordings, excluded from Git

## Repository

- GitHub:
  `https://github.com/its-abhinav-mandloi/DRL-Midsem-Preparation`
- Default branch: `main`
- The public repository should contain original preparation resources, not
  redistributed lecture recordings or instructor-provided source files.

## Current State

- Course scope has been extracted from the professor's slides.
- The two-day preparation plan has been created.
- The visual lab has been created and tested on desktop and mobile widths.
- No syllabus topic has yet been assessed as mastered.
- The next teaching session should begin with Lesson 1: RL fundamentals,
  unless the learner attaches a paper that changes the priority.
