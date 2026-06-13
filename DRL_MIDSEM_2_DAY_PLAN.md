# DRL Mid-Semester: Revised Two-Day Plan

## Authoritative Scope

The instructor update dated June 13, 2026 replaces the older syllabus.

- Exam weight: 30%
- Pattern: 5 questions, each worth about 6%
- Mix: conceptual and numerical problems
- Questions may apply expressions, concepts, and algorithms to scenarios not
  shown directly in the slides
- Study sources: lecture slides/notes plus the listed sections of Sutton and
  Barto

Included:

1. Introduction to RL, TB 1.1-1.4
2. MAB, TB 2.1-2.7 and 2.9
3. Finite MDP, TB 3.1-3.8
4. DP, TB 4.1-4.7, aligned with slides/notes
5. MC prediction, action-value estimation, and on-policy first-visit MC
   control for epsilon-soft policies

Excluded:

- Off-policy MC and importance sampling
- Temporal-Difference learning
- MCTS, AlphaGo, deep policy gradients, and Distributed ML

Full marks are the preparation target, not a guarantee.

## Learning Method

Use 50 minutes of study followed by a 10-minute break.

For every concept:

1. See the idea through a diagram or visualization.
2. Explain it aloud in simple language.
3. Define every symbol and derive the expression.
4. Solve one worked example.
5. Solve a similar problem without looking.
6. Write a marks-oriented answer.
7. Complete a closed-book check.

Do not spend the two days passively watching every recording. Use recordings
only to resolve a specific point after consulting slides and textbook sections.

---

# Day 1: Foundations, Bandits, And MDP

## 1:30 PM-1:50 PM: Diagnostic And Setup

Create five notebook sections: RL, MAB, MDP, DP, MC.

For each section, write what you remember without notes and mark it:

- Red: cannot explain
- Yellow: recognize but cannot solve
- Green: can explain and calculate

## 1:50 PM-3:00 PM: Introduction To RL

Textbook: Sections 1.1-1.4.

Learn:

- what makes a problem reinforcement learning
- interaction, trial and error, and evaluative feedback
- delayed consequences
- agent, environment, action, state, reward, and policy
- differences from supervised and unsupervised learning
- applications: games, robotics, recommendations, traffic, healthcare

Visual task:

```mermaid
flowchart LR
    S["State S_t"] --> A["Agent selects A_t"]
    A --> E["Environment"]
    E --> R["Reward R_(t+1)"]
    E --> S2["Next state S_(t+1)"]
    S2 --> A
```

Mastery check:

1. Define RL in your own words.
2. Classify three scenarios as RL or non-RL and justify them.
3. Identify the agent, actions, environment, and reward in two applications.

## 3:10 PM-5:20 PM: MAB Foundations

Textbook: Sections 2.1-2.4.

Learn:

- k-armed bandit definition and applications
- true action value `q_*(a)` versus estimate `Q_t(a)`
- greedy and epsilon-greedy selection
- 10-armed testbed
- sample-average action values
- incremental implementation

Core expressions:

```text
q_*(a) = E[R_t | A_t=a]

Q_(n+1) = Q_n + (1/n)[R_n - Q_n]

P(select unique greedy action)
= (1 - epsilon) + epsilon/k
```

Practice:

- Perform four action-value updates by hand.
- Calculate the probability of selecting the greedy action for different `k`
  and `epsilon`.
- Explain the axes and behavior of average-reward and optimal-action graphs in
  the 10-armed testbed.
- Use the **Bandit Lab** in `DRL_VISUAL_LAB.html`.

## 5:20 PM-6:00 PM: Meal And Walk

## 6:00 PM-7:45 PM: Advanced Bandit Methods

Textbook: Sections 2.5-2.7 and 2.9.

Learn:

- tracking non-stationary action values
- constant step size versus sample average
- optimistic initial values
- UCB action selection
- associative search

Core expression:

```text
A_t = argmax_a [Q_t(a) + c sqrt(ln(t) / N_t(a))]
```

Key distinctions:

- Sample average remembers all past rewards equally.
- Constant `alpha` gives more weight to recent rewards.
- Optimistic initialization encourages early exploration but its effect fades.
- UCB combines current value and uncertainty.
- Associative search uses context to select different actions in different
  situations; ordinary bandits have one repeated situation.

Practice:

- Calculate UCB scores for three actions.
- Explain what happens when `c` increases.
- Convert a restaurant bandit into associative search by adding lunch/dinner
  or location context.

## 7:45 PM-8:25 PM: Dinner

## 8:25 PM-10:45 PM: Finite MDP

Textbook: Sections 3.1-3.8.

Learn:

- agent-environment interface
- goals and reward hypothesis
- episodic and continuing tasks
- returns and discount factor
- policies
- state and action values
- transition dynamics
- optimal values and optimal policies
- optimality and approximation

Core expressions:

```text
G_t = R_(t+1) + gamma R_(t+2) + gamma^2 R_(t+3) + ...

v_pi(s) = E_pi[G_t | S_t=s]

q_pi(s,a) = E_pi[G_t | S_t=s, A_t=a]
```

Practice:

- Formulate a food-delivery problem as an MDP.
- Calculate three discounted returns.
- Distinguish `v_pi`, `q_pi`, `v_*`, and `q_*`.
- Perform one Bellman expectation and one Bellman optimality backup.
- Explain why exact optimality may need approximation in a large state space.

## 10:55 PM-11:25 PM: Day 1 Recall

Without notes:

- Define RL.
- Draw the agent-environment loop.
- Write the bandit incremental update and UCB expression.
- Explain associative versus non-associative bandits.
- Write the MDP return, state-value, and action-value expressions.

Correct missing pieces in another color, then sleep for at least seven hours.

---

# Day 2: Dynamic Programming And On-Policy Monte Carlo

## 7:30 AM-8:00 AM: Retrieval Warm-Up

Reconstruct the Day 1 formula sheet without notes. Spend more time retrieving
than rereading.

## 8:00 AM-10:40 AM: Policy Evaluation And Improvement

Textbook: Sections 4.1-4.2, aligned with slides/notes.

Learn:

- why DP requires a complete model
- iterative policy evaluation
- synchronous sweeps
- policy improvement
- greedy policy construction

Core update:

```text
V_(k+1)(s) =
sum_a pi(a|s) sum_(s',r) p(s',r|s,a)
[r + gamma V_k(s')]
```

Practice:

- Perform two evaluation sweeps on a two-state MDP.
- Calculate every action value used for policy improvement.
- Improve the policy greedily.
- Use **Bellman + DP** in the visual lab.

## 10:50 AM-12:50 PM: Policy Iteration And Value Iteration

Textbook: Sections 4.3-4.4.

Learn:

- complete policy-iteration cycle
- policy stability
- value iteration as truncated evaluation plus improvement
- convergence and stopping threshold

Core update:

```text
V_(k+1)(s) =
max_a sum_(s',r) p(s',r|s,a)
[r + gamma V_k(s')]
```

Comparison:

| Method | Evaluation | Improvement | Stop |
|---|---|---|---|
| Policy iteration | Evaluate current policy | Separate greedy step | Policy stable |
| Value iteration | One optimality backup | Max inside update | Value change small |

## 12:50 PM-1:35 PM: Lunch

## 1:35 PM-2:50 PM: Asynchronous DP, GPI, And Efficiency

Textbook: Sections 4.5-4.7.

Learn:

- synchronous versus asynchronous updates
- in-place and prioritized update intuition
- Generalized Policy Iteration
- interaction between evaluation and improvement
- computational cost and curse of dimensionality
- why DP is useful conceptually but difficult for very large MDPs

Scenario practice:

- Decide whether an update schedule is synchronous or asynchronous.
- Explain how value iteration fits GPI.
- Discuss the memory and computation needed for a large state space.

## 3:00 PM-5:10 PM: Monte Carlo Prediction

Textbook: Chapter 5, on-policy portion only.

Learn:

- learning without a model from complete episodes
- return as the MC target
- first-visit MC prediction
- every-visit comparison
- incremental/sample-average estimation

Core updates:

```text
G <- gamma G + R_(t+1)

V(S_t) <- V(S_t) + [1/N(S_t)][G - V(S_t)]
```

Practice:

- Calculate returns backward through an episode.
- Calculate first-visit and every-visit estimates for a repeated state.
- Explain why MC does not bootstrap and waits for episode completion.

## 5:10 PM-5:35 PM: Break

## 5:35 PM-7:15 PM: MC Estimation Of Action Values

Learn:

- `q_pi(s,a)` as expected return following a state-action pair
- first visit to a state-action pair
- maintaining counts and incremental averages
- why action values enable model-free policy improvement
- need for exploration

Practice:

- From three episodes, list all first-visit state-action returns.
- Calculate `Q(s,a)` for every observed pair.
- Explain why `V(s)` alone cannot choose the best action without a model.

## 7:15 PM-7:55 PM: Dinner

## 7:55 PM-9:15 PM: On-Policy First-Visit MC Control

Learn:

- on-policy means the policy being improved also generates the episodes
- epsilon-soft policy
- first-visit action-value update
- epsilon-greedy policy improvement
- maintaining exploration while becoming greedy

For `m = |A(s)|` actions:

```text
pi(a|s) =
  1 - epsilon + epsilon/m,  if a is greedy
  epsilon/m,                otherwise
```

Algorithm:

```text
Initialize Q(s,a), counts, and an epsilon-soft policy
Repeat:
  Generate a complete episode using the current policy
  Work backward to calculate returns
  For each first-visited (s,a):
    update Q(s,a) using the sampled return
    improve pi(.|s) to epsilon-greedy with respect to Q
```

Use **On-Policy MC** in `DRL_VISUAL_LAB.html`. Predict the greedy action and
policy probability before running each episode.

Mastery check:

1. Distinguish MC prediction, action-value estimation, and control.
2. Calculate epsilon-soft probabilities.
3. Trace one complete first-visit control update.
4. Explain why the algorithm continues exploring.
5. Explain how the epsilon-soft policy both generates episodes and is improved.

## 9:25 PM-10:40 PM: Five-Question Timed Mock

Use approximately 75 minutes: about 15 minutes per question.

### Question 1: Introduction To RL

- Definition, characteristics, applications, and scenario classification

### Question 2: Multi-Armed Bandits

- Incremental update, 10-armed testbed interpretation, UCB, non-stationarity,
  optimistic values, or associative search

### Question 3: Finite MDP

- Return calculation, policy/value definitions, and Bellman backup

### Question 4: Dynamic Programming

- Policy/value iteration numerical plus asynchronous DP, GPI, or efficiency

### Question 5: Monte Carlo

- First-visit prediction, action-value estimation, and on-policy epsilon-soft
  control

Marking priorities:

- 35% correct calculations
- 25% expressions and algorithms
- 25% conceptual/scenario reasoning
- 15% structure, notation, and interpretation

## 10:40 PM-11:10 PM: Error Repair And Final Sheet

For every error, write:

```text
Error:
Why it happened:
Correct rule:
One new example:
```

Final sheet:

- RL loop and defining characteristics
- Bandit update, epsilon-greedy probability, UCB, associative search
- Return, `v_pi`, `q_pi`, optimal values
- Policy evaluation and value iteration
- Policy iteration, asynchronous DP, GPI, efficiency
- MC first-visit prediction
- MC action-value estimation
- On-policy epsilon-soft control probabilities and algorithm

---

# Exam Morning

Use 60-75 minutes:

1. Rebuild formulas and algorithms from memory: 20 minutes.
2. Solve one bandit/UCB problem: 10 minutes.
3. Solve one return/Bellman backup: 10 minutes.
4. Trace one DP update: 10 minutes.
5. Solve one MC first-visit/action-value update: 15 minutes.
6. Recite the on-policy MC control algorithm: 5 minutes.

Do not open TD or off-policy MC material.

## High-Probability Mistakes

- Confusing immediate reward with return
- Confusing true action value with its estimate
- Forgetting random exploration can select the greedy action
- Using sample averages for a changing problem without discussing recency
- Ignoring context in associative search
- Using `max` inside fixed-policy evaluation
- Forgetting `max` inside value iteration
- Confusing synchronous and asynchronous updates
- Treating first-visit and every-visit MC as identical
- Estimating only `V(s)` when model-free action selection requires `Q(s,a)`
- Making an epsilon-soft policy completely greedy
- Describing behavior and target policies or importance sampling even though
  they are outside the revised scope

## Readiness Checklist

- I can explain RL and classify new scenarios.
- I can interpret the 10-armed testbed.
- I can perform incremental, constant-step, and UCB calculations.
- I can explain optimistic values and associative search.
- I can formulate a finite MDP and calculate returns.
- I can distinguish policy, value, and optimal value functions.
- I can solve policy evaluation and value iteration updates.
- I can explain asynchronous DP, GPI, and DP efficiency.
- I can calculate first-visit MC state and action values.
- I can trace on-policy first-visit MC control for an epsilon-soft policy.
- I can complete five questions in the available exam time.
