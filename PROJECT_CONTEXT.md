# Shared Project Context

## Learner

- The learner missed most DRL lectures and prefers a slower pace.
- He understands best through visualizations, practical scenarios,
  step-by-step derivations, and worked numericals.
- He wants detailed preparation aimed at full marks, although no score can be
  guaranteed.
- Explanations should be interactive rather than dense note dumps.

## Authoritative Exam Update

The DRL instructors supplied a revised syllabus on June 13, 2026. This update
overrides the older slide that included Temporal-Difference learning.

- Exam weight: 30%
- Pattern: 5 questions, each worth about 6% weight
- Expected mix: conceptual and numerical problems
- Required ability: understand expressions, concepts, and algorithms well
  enough to apply them to scenarios beyond the examples in the slides
- Preparation sources: lecture material and slides/notes, supported by the
  relevant sections of Sutton and Barto
- Exam date: June 21, 2026, 09:00 AM
- Instructor clarification: portions are only up to Monte Carlo on-policy
  methods; no off-policy methods

## Confirmed Syllabus

### 1. Introduction to Reinforcement Learning

- Definition and applications of RL
- Sutton and Barto Sections 1.1-1.4

### 2. Multi-Armed Bandits

- k-armed bandit definition and applications
- Action-value methods
- 10-armed testbed
- Incremental implementation
- Tracking a non-stationary problem
- Optimistic initial values
- UCB action selection
- Associative search
- Sutton and Barto Sections 2.1-2.7 and 2.9

### 3. Finite Markov Decision Processes

- Agent-environment interface
- Goals and rewards
- Returns and episodes
- Policies and value functions
- Optimal values and optimal value functions
- Optimality and approximation
- Sutton and Barto Sections 3.1-3.8

### 4. Dynamic Programming

- Policy evaluation
- Policy improvement
- Policy iteration
- Value iteration
- Asynchronous Dynamic Programming
- Generalized Policy Iteration
- Efficiency of Dynamic Programming
- Align details and notation with the lecture slides/notes
- Sutton and Barto Sections 4.1-4.7

### 5. Monte Carlo Methods

- Monte Carlo prediction
- Monte Carlo estimation of action values
- Monte Carlo control
- On-policy first-visit MC control for epsilon-soft policies
- Sutton and Barto Chapter 5, only through the listed on-policy methods

## Explicitly Out Of Scope

- Off-policy Monte Carlo methods
- Importance sampling for off-policy evaluation/control
- Temporal-Difference learning
- SARSA, Q-learning, Expected SARSA
- MCTS, AlphaGo, deep policy gradients, and unrelated Distributed ML material

Do not spend exam-preparation time on excluded topics unless the instructors
issue another explicit update.

## Teaching Strategy

For each concept:

1. Explain intuition in plain language.
2. Connect it to a practical scenario.
3. Show a diagram or interactive visualization.
4. Define notation and derive expressions.
5. Solve one numerical step by step.
6. Ask the learner to solve a similar problem.
7. Show a marks-oriented answer.
8. Test recall and record evidence.

The food-delivery rider remains the connecting example:

- MAB: select among restaurants in one situation.
- Associative search: choose restaurants differently for lunch, dinner, or
  different locations.
- MDP: location, traffic, time, and battery form changing states.
- DP: plan when transition probabilities and rewards are known.
- MC prediction: estimate values from completed delivery shifts.
- On-policy MC control: generate shifts using an epsilon-soft policy, estimate
  action values, and improve that same policy.

## Lesson Order

1. RL definition, characteristics, and applications
2. MAB foundations and the 10-armed testbed
3. Incremental, non-stationary, optimistic, UCB, and associative bandits
4. Finite MDP framework, returns, policies, and value functions
5. Optimal values, Bellman optimality, and approximation
6. Policy evaluation and policy improvement
7. Policy iteration and value iteration
8. Asynchronous DP, GPI, and DP efficiency
9. MC prediction and state-value estimation
10. MC action-value estimation and on-policy first-visit control
11. Five-question timed mock and error repair

## Existing Assets

- `DRL_MIDSEM_2_DAY_PLAN.md`: one-day rescue timetable and per-chat topic route
- `DRL_VISUAL_LAB.html`: Bandit, Bellman/DP, on-policy MC control, and recall
  visualizations
- `STUDY_PROGRESS.md`: cross-chat progress and evidence
- `practice/topic-wise-question-table.md`: question-level tracker with topic,
  difficulty, type, likelihood, completion status, and evidence
- `.agents/skills/drl-midsem-tutor/`: reusable tutoring workflow
- `Materials/` and `Recordings/`: local instructor-provided sources excluded
  from Git

## Repository

- GitHub:
  `https://github.com/its-abhinav-mandloi/DRL-Midsem-Preparation`
- Visibility: private
- Default branch: `main`
- Do not commit recordings, source slides, textbooks, or source sample papers.

## Current State

- The revised instructor syllabus has been recorded as authoritative.
- No syllabus topic has yet been assessed as mastered.
- The next teaching session remains Lesson 1: RL definition and applications.
