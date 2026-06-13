# Revised Syllabus And Mastery Map

This map follows the instructor update dated June 13, 2026. Do not teach
off-policy MC or TD as mid-semester material.

## 1. Introduction To RL

Textbook: Sutton and Barto Sections 1.1-1.4.

Teach:

- definition and distinguishing characteristics of RL
- trial-and-error interaction and evaluative feedback
- delayed consequences and sequential decision-making
- examples and applications
- relationship to supervised and unsupervised learning
- agent, environment, state, action, reward, and policy at an intuitive level

Mastery evidence:

- classify scenarios as RL or non-RL with justification
- draw and explain the agent-environment loop
- provide two applications and identify their reward signals

## 2. Multi-Armed Bandits

Textbook: Sections 2.1-2.7 and 2.9.

Teach:

- k-armed bandit and applications
- true action value `q_*(a)` and estimate `Q_t(a)`
- greedy and epsilon-greedy action selection
- 10-armed testbed and performance graphs
- sample-average and incremental implementation
- tracking non-stationary problems with constant step size
- optimistic initial values
- UCB action selection
- associative search and contextual information

Core expressions:

```text
Q_(n+1) = Q_n + alpha_n [R_n - Q_n]

P(unique greedy action under epsilon-greedy)
= (1 - epsilon) + epsilon/k

A_t = argmax_a [Q_t(a) + c sqrt(ln(t) / N_t(a))]
```

Mastery evidence:

- perform incremental updates independently
- interpret average reward and optimal-action graphs
- distinguish sample-average and constant-step updates
- compute UCB scores
- explain why associative search differs from a single non-associative bandit

## 3. Finite MDP

Textbook: Sections 3.1-3.8.

Teach:

- agent-environment interface
- goals and reward hypothesis
- returns, discounting, episodes, and continuing tasks
- policies and state/action-value functions
- transition dynamics
- Bellman expectation equations
- optimal policies and optimal value functions
- Bellman optimality equations
- optimality and approximation

Core expressions:

```text
G_t = R_(t+1) + gamma R_(t+2) + ...

v_pi(s) = E_pi[G_t | S_t=s]

q_pi(s,a) = E_pi[G_t | S_t=s, A_t=a]
```

Mastery evidence:

- formulate a practical problem as an MDP
- calculate episodic and discounted returns
- distinguish `v_pi`, `q_pi`, `v_*`, and `q_*`
- solve Bellman expectation and optimality backups
- explain why exact optimality may require approximation in large problems

## 4. Dynamic Programming

Textbook: Sections 4.1-4.7. Align notation and emphasis with lecture
slides/notes.

Teach:

- iterative policy evaluation
- policy improvement
- policy iteration
- value iteration
- asynchronous DP and update-order choices
- Generalized Policy Iteration
- efficiency and computational limitations of DP

Core calculations:

- two policy-evaluation sweeps
- one greedy policy improvement
- two value-iteration sweeps
- compare synchronous and asynchronous updates

Mastery evidence:

- reconstruct policy evaluation and value iteration equations
- trace policy iteration and value iteration
- explain GPI as interacting evaluation and improvement processes
- explain why DP becomes expensive as state/action spaces grow

## 5. Monte Carlo Prediction

Textbook: Chapter 5, restricted to the instructor-listed on-policy material.

Teach:

- learning from complete sampled episodes without a model
- returns as targets
- first-visit MC prediction
- every-visit MC as a useful comparison
- incremental/sample-average estimation

Mastery evidence:

- calculate returns backward from termination
- compute first-visit state-value estimates
- distinguish first-visit and every-visit estimation
- explain why basic MC requires complete episodes and does not bootstrap

## 6. MC Estimation Of Action Values

Teach:

- estimating `q_pi(s,a)` from returns following state-action pairs
- why action values are necessary for model-free control
- first-visit treatment of state-action pairs
- maintaining returns/counts or incremental averages
- need for adequate exploration

Mastery evidence:

- calculate `Q(s,a)` from multiple episodes
- distinguish state-value and action-value estimation
- explain why `V(s)` alone cannot select an action without a model

## 7. On-Policy First-Visit MC Control

Teach only:

- the same policy generates episodes and is improved
- epsilon-soft and epsilon-greedy policies
- first-visit MC action-value updates
- policy improvement toward epsilon-greedy with respect to `Q`
- exploration-exploitation role of epsilon

For `|A(s)|` available actions:

```text
pi(a|s) =
  1 - epsilon + epsilon/|A(s)|,  if a is greedy
  epsilon/|A(s)|,                otherwise
```

Control loop:

```text
Generate episode using current epsilon-soft policy
-> estimate first-visit Q(s,a) from complete returns
-> make the same policy epsilon-greedy with respect to Q
-> repeat
```

Mastery evidence:

- trace one full episode update
- calculate epsilon-soft action probabilities
- improve a policy from a supplied Q table
- explain why exploration is maintained
- distinguish prediction, action-value estimation, and control

## Excluded Material

Do not include in mid-semester lessons, quizzes, or mocks:

- off-policy prediction or control
- behavior/target policy distinction for off-policy learning
- ordinary or weighted importance sampling
- TD prediction
- SARSA, Q-learning, or other TD control methods

## Exam Readiness

Require:

- formula and algorithm sheet reconstructed from memory
- conceptual scenario questions beyond copied slide examples
- at least two numericals for MAB, MDP/DP, and MC
- one five-question timed mock reflecting about 6% per question
- error log with corrected examples
- at least 80% on the final closed-book mastery test
