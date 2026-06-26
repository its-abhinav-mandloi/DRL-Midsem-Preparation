# DRL Mid-Semester: One-Day Rescue Plan

## Purpose

This plan replaces the earlier two-day timetable after Day 1 was lost. It is
designed so that each major topic can be studied in a separate project chat
while all chats share progress through `STUDY_PROGRESS.md`.

- Exam date: June 21, 2026, 09:00 AM
- Exam weight: 30%
- Expected pattern: 5 questions, each about 6% weight
- Expected mix: conceptual, scenario-based, and numerical questions
- Latest instructor clarification: portions end at Monte Carlo on-policy
  methods; off-policy methods are excluded
- Preparation target: full marks, not a guarantee

## Confirmed Scope

1. Introduction to RL: definition and applications, Sutton and Barto Sections
   1.1-1.4
2. Multi-Armed Bandits: k-armed Bandits, action-value methods, 10-armed
   testbed, incremental implementation, non-stationarity, optimistic initial
   values, UCB, and associative search, Sections 2.1-2.7 and 2.9
3. Finite MDPs: agent-environment interface, rewards, returns, policies,
   values, optimal values, and approximation, Sections 3.1-3.8
4. Dynamic Programming: evaluation, improvement, policy iteration, value
   iteration, asynchronous DP, GPI, and efficiency, Sections 4.1-4.7; align
   notation and examples with lecture slides/notes
5. Monte Carlo Methods: prediction, action-value estimation, and on-policy
   first-visit MC control for epsilon-soft policies; use Chapter 5 only up to
   the listed on-policy methods

Do not study off-policy MC, importance sampling, TD learning, SARSA,
Q-learning, MCTS, AlphaGo, or deep policy gradients for this exam.

---

## How To Use Separate Chats

Open one project chat for each block below. At the start of that chat, use a
request such as:

```text
Teach me Block 2: Multi-Armed Bandits from the one-day rescue plan.
Follow the drl-midsem-tutor workflow, use the sample paper where relevant,
assess me, and update STUDY_PROGRESS.md with actual evidence.
```

Each topic chat must:

1. Read `PROJECT_CONTEXT.md`, `STUDY_PROGRESS.md`, and its block below.
2. Inspect relevant instructor material and sample-paper analysis.
3. Use lecture slides/notes first, then Sutton and Barto's relevant sections;
   use external explanations only for supporting intuition.
4. Teach intuition, visualization, notation, derivation, and one worked example.
5. Give the learner a similar problem to solve independently.
6. Solve the matching sample-paper part after teaching the required concept.
7. Finish with a closed-book check.
8. Update `STUDY_PROGRESS.md` only from assessed evidence.
9. Update `practice/topic-wise-question-table.md` for every completed topic,
   question, quiz, mock, or sample-paper subpart.

Do not treat passive acknowledgement such as "understood" as mastery.

---

## One-Day Timetable

Use 50 minutes of focused study followed by a 10-minute break. The exact clock
time may shift; preserve the order and approximate duration.

| Block | Duration | Topic |
|---|---:|---|
| Setup | 20 min | Diagnostic and formula baseline |
| 1 | 40 min | Introduction to RL and problem classification |
| 2 | 2 hr | Multi-Armed Bandits |
| 3 | 1 hr 40 min | Finite MDPs |
| Meal | 40 min | Food and short walk |
| 4 | 2 hr 20 min | Dynamic Programming |
| 5 | 2 hr 10 min | Monte Carlo methods |
| 6 | 75 min | Five-question timed mock |
| Repair | 45 min | Error log and final formula reconstruction |

The timetable is intensive. Protect at least seven hours of sleep rather than
extending study with low-quality late-night reading.

---

# Setup: Diagnostic And Baseline

## Objective

Determine what can already be recalled and create a baseline without spending
more than 20 minutes.

## Tasks

Without notes:

1. Define RL and draw the agent-environment loop.
2. Write any remembered Bandit, return, Bellman, DP, or MC formula.
3. Classify one problem as an ordinary Bandit, associative Bandit, or MDP.
4. Mark each syllabus area:
   - Red: cannot explain
   - Yellow: recognize but cannot solve
   - Green: can explain and solve

Do not delay the schedule to repair every diagnostic mistake immediately.
Record the weaknesses and begin Block 1.

---

# Block 1: Introduction To RL

## Time Budget

40 minutes.

## Essential Content

- RL definition and applications
- agent, environment, state, action, reward, and policy
- trial-and-error and evaluative feedback
- delayed consequences and long-term reward
- RL versus supervised and unsupervised learning
- ordinary Bandit versus associative Bandit versus MDP

## Connecting Example

Use a food-delivery rider:

- agent: rider or decision-making app
- environment: traffic, restaurants, customers, weather, and battery
- state: location, traffic, time, and battery
- action: accept, reject, recharge, or choose a route
- reward: earnings minus delay, energy, and penalties

## Required Practice

1. Classify three unfamiliar scenarios as RL or non-RL.
2. Identify all RL components in one practical scenario.
3. Explain why the largest immediate reward may not produce the best
   long-term outcome.
4. Complete sample-paper Question 1(a) and 1(b).

## Exit Check

Proceed only after the learner can:

- define RL without notes;
- draw and explain the interaction loop;
- distinguish associative Bandit from MDP using future state dependence.

---

# Block 2: Multi-Armed Bandits

## Time Budget

2 hours.

## Essential Content

- k-armed Bandit and exploration versus exploitation
- true action value `q_*(a)` and estimate `Q_t(a)`
- greedy and epsilon-greedy action selection
- 10-armed testbed interpretation
- sample-average and incremental implementation
- constant step size for non-stationarity
- optimistic initial values
- UCB action selection
- associative search

## Core Expressions

```text
q_*(a) = E[R_t | A_t=a]

Q_(n+1) = Q_n + alpha_n[R_n - Q_n]

P(unique greedy action)
= (1 - epsilon) + epsilon/k

A_t = argmax_a [Q_t(a) + c sqrt(ln(t) / N_t(a))]
```

For a stationary sample average, `alpha_n=1/n`. For a changing problem, use a
constant `alpha` so recent rewards receive greater weight.

## Required Numericals

1. Perform at least four incremental action-value updates.
2. Calculate epsilon-greedy action probabilities.
3. Calculate and compare UCB scores for at least three actions.
4. Explain one non-stationary example and choose the appropriate step size.
5. Interpret average-reward and optimal-action graphs from the testbed.

## Sample-Paper Integration

Complete sample-paper Question 3:

- constant-step action-value updates;
- meaning of `alpha`;
- UCB confidence;
- definite versus possible epsilon exploration.

Also connect Question 1(b) to associative search.

## Exit Check

Proceed only after the learner independently solves:

- one constant-step update sequence;
- one epsilon-greedy probability;
- one UCB action selection;
- one Bandit versus associative Bandit classification.

Use the Bandit section of `DRL_VISUAL_LAB.html`, predicting each update before
running it.

---

# Block 3: Finite Markov Decision Processes

## Time Budget

1 hour 40 minutes.

## Essential Content

- agent-environment interface
- goals and reward hypothesis
- episodic and continuing tasks
- return and discount factor
- policies
- state-value and action-value functions
- transition dynamics
- optimal policies and value functions
- Bellman expectation and optimality ideas
- optimality and approximation

## Core Expressions

```text
G_t = R_(t+1) + gamma R_(t+2) + gamma^2 R_(t+3) + ...

v_pi(s) = E_pi[G_t | S_t=s]

q_pi(s,a) = E_pi[G_t | S_t=s, A_t=a]
```

## Required Numericals

1. Calculate at least three discounted returns.
2. Distinguish `v_pi`, `q_pi`, `v_*`, and `q_*`.
3. Formulate a practical scenario as an MDP.
4. Perform one Bellman expectation backup.
5. Explain why a state must include all information needed for the Markov
   property.

## Sample-Paper Integration

Complete sample-paper Question 2:

- MDP components and dynamics;
- hidden state needed for four consecutive optimal readings;
- reward-design reasoning;
- episodic classification;
- effect of a very small `gamma`.

Question 1(c) belongs primarily to Block 4 but may be previewed here as a
Bellman optimality calculation.

## Exit Check

Proceed only after the learner independently:

- calculates a discounted return;
- defines `v_pi(s)` and `q_pi(s,a)`;
- formulates an MDP with a valid state;
- explains immediate reward versus long-term value.

---

# Block 4: Dynamic Programming

## Time Budget

2 hours 20 minutes.

## Essential Content

- why DP requires a complete model
- iterative policy evaluation
- policy improvement
- policy iteration
- value iteration
- synchronous and asynchronous DP
- Generalized Policy Iteration
- efficiency and curse of dimensionality

## Core Updates

Policy evaluation:

```text
V_(k+1)(s) =
sum_a pi(a|s) sum_(s',r) p(s',r|s,a)
[r + gamma V_k(s')]
```

Value iteration:

```text
V_(k+1)(s) =
max_a sum_(s',r) p(s',r|s,a)
[r + gamma V_k(s')]
```

## Critical Distinction

| Method | Backup |
|---|---|
| Fixed-policy evaluation | weighted average using `pi(a|s)` |
| Value iteration | maximum over actions |

Policy iteration alternates substantial policy evaluation and greedy policy
improvement. Value iteration combines truncated evaluation and improvement by
placing `max` inside every update.

## Required Numericals

1. Perform at least two policy-evaluation sweeps on a small MDP.
2. Calculate action values and greedily improve a policy.
3. Perform at least two value-iteration sweeps.
4. Extract a greedy policy from the final value table.
5. Identify whether a given update schedule is synchronous or asynchronous.

## Required Brief Theory

- GPI: evaluation and improvement interact and drive each other.
- Asynchronous DP: states need not all be updated in identical ordered sweeps.
- Efficiency limitation: time and memory grow rapidly with states and actions.

## Sample-Paper Integration

Complete sample-paper Question 1(c), showing:

1. formula;
2. action-wise expected values;
3. maximum action value;
4. final state-value vector;
5. greedy action interpretation.

## Exit Check

Proceed only after the learner independently:

- chooses the correct evaluation or optimality equation;
- completes one full state backup;
- distinguishes policy iteration and value iteration;
- explains synchronous versus asynchronous updates.

Use the Bellman and DP section of `DRL_VISUAL_LAB.html`.

---

# Block 5: Monte Carlo Methods

## Time Budget

2 hours 10 minutes.

## Essential Content

- learning from complete episodes without a model
- return as the MC target
- first-visit and every-visit prediction
- state-value estimation
- action-value estimation
- why `Q(s,a)` is required for model-free control
- on-policy first-visit MC control
- epsilon-soft and epsilon-greedy policy improvement

Do not enter off-policy methods or importance sampling. If "exploring starts"
appears in a source question, treat it only as a brief exploration contrast and
answer the exam remedy using epsilon-soft on-policy control.

## Core Updates

Backward return:

```text
G <- gamma G + R_(t+1)
```

Incremental value estimate:

```text
V(S_t) <- V(S_t) + [1/N(S_t)][G - V(S_t)]
```

For `m=|A(s)|` actions:

```text
pi(a|s) =
  1 - epsilon + epsilon/m,  if a is greedy
  epsilon/m,                otherwise
```

## Control Loop

```text
Generate a complete episode using the current epsilon-soft policy
-> calculate returns backward
-> update each first-visited Q(s,a)
-> make the same policy epsilon-greedy with respect to Q
-> repeat
```

## Required Numericals

1. Calculate returns backward through one episode.
2. Compare first-visit and every-visit estimates for a repeated state.
3. Estimate `Q(s,a)` from episode data.
4. Calculate epsilon-soft probabilities.
5. Trace one complete on-policy first-visit control update.

## Sample-Paper Integration

Complete sample-paper Question 4:

- why `V(s)` alone is insufficient for model-free action selection;
- why a deterministic policy may fail to explore;
- discounted first-visit state-action returns;
- revised `Q` table;
- improved epsilon-soft policy table.

## Exit Check

Proceed only after the learner independently:

- identifies which repeated visits first-visit MC ignores;
- calculates episode returns;
- updates one `Q(s,a)`;
- improves a policy while keeping every action probability non-zero;
- distinguishes prediction, action-value estimation, and control.

Use the On-Policy MC section of `DRL_VISUAL_LAB.html`.

---

# Block 6: Five-Question Timed Mock

## Time Budget

75 minutes, approximately 15 minutes per question.

## Paper Structure

1. RL definition, application, and problem classification
2. Bandit update, epsilon-greedy, UCB, or non-stationarity
3. MDP formulation, return, policy, or values
4. DP policy/value iteration numerical plus brief theory
5. First-visit MC action values and on-policy epsilon-soft control

Treat each mock question as roughly one 6% exam-weight unit.

## Answering Rules

For numericals:

1. Given values
2. Formula
3. Substitution
4. Intermediate calculations
5. Final answer
6. One-line interpretation

For theory:

1. Direct definition
2. Key distinction or formula
3. Scenario-specific justification
4. Advantage or limitation when relevant

After the mock, record every mistake in `practice/error-log.md` as:

```text
Error:
Why it happened:
Correct rule:
One new example:
```

---

# Final Repair And Formula Sheet

## Time Budget

45 minutes.

Reconstruct from memory:

1. agent-environment loop and RL definition
2. incremental Bandit update
3. epsilon-greedy greedy-action probability
4. UCB equation
5. return, `v_pi`, and `q_pi`
6. policy-evaluation equation
7. value-iteration equation
8. first-visit MC return update
9. epsilon-soft probabilities
10. on-policy MC control loop

Repair only mock errors and missing high-value formulas. Do not begin a new
chapter or watch long general lectures at this stage.

---

# Exam-Morning Revision

Use 60-75 minutes:

1. Rebuild formulas and algorithms from memory: 20 minutes.
2. Solve one Bandit or UCB numerical: 10 minutes.
3. Solve one discounted return or Bellman backup: 10 minutes.
4. Solve one value-iteration update: 10 minutes.
5. Solve one first-visit MC action-value update: 15 minutes.
6. Recite on-policy epsilon-soft control: 5 minutes.

Do not open excluded TD or off-policy material.

## High-Risk Mistakes

- confusing immediate reward with return
- confusing `q_*(a)` with `Q_t(a)`
- forgetting random exploration can select the greedy action
- using sample averages without discussing non-stationarity
- missing context in associative search
- using `max` during fixed-policy evaluation
- forgetting `max` during value iteration
- mixing synchronous and asynchronous values in the same claimed sweep
- treating first-visit and every-visit MC as identical
- using only `V(s)` for model-free action selection
- making an epsilon-soft policy fully greedy
- discussing off-policy or TD methods that are outside the confirmed scope

## Completion Standard

The learner is exam-ready only after:

- all five topic blocks have assessed evidence in `STUDY_PROGRESS.md`;
- at least one independent numerical is completed for Bandits, DP, and MC;
- the timed mock is completed;
- mock errors are repaired with a new example;
- the final formula sheet can be reconstructed largely from memory.
