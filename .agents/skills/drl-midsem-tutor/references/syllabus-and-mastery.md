# Syllabus And Mastery Map

## 1. RL Fundamentals

Teach:

- agent, environment, state, action, reward
- policy, model, state value, action value
- reward versus discounted return
- episodic versus continuing tasks
- prediction versus control
- exploration versus exploitation

Core calculations:

- finite discounted return
- effect of changing `gamma`

Mastery evidence:

- draw and explain the agent-environment loop
- distinguish reward, return, policy, and value
- independently calculate a discounted return

## 2. MDP And Bellman Equations

Teach:

- Markov property
- tuple `(S, A, P, R, gamma)`
- trajectory, episode, terminal state
- `v_pi(s)`, `q_pi(s,a)`, `v_*(s)`, `q_*(s,a)`
- Bellman expectation and optimality equations

Core calculations:

- formulate a practical problem as an MDP
- one Bellman expectation backup
- one Bellman optimality backup

Mastery evidence:

- explain all MDP components
- distinguish expectation from maximization
- solve a stochastic two-state backup independently

## 3. Dynamic Programming

Teach:

- known-model assumption
- iterative policy evaluation
- policy improvement theorem intuition
- policy iteration
- value iteration
- stopping conditions and convergence intuition

Core calculations:

- two policy-evaluation sweeps
- one greedy improvement
- two value-iteration sweeps

Mastery evidence:

- trace both algorithms
- reconstruct their update equations
- compare policy iteration and value iteration

## 4. MAB Foundations

Teach:

- one-state decision problem
- true action value versus estimate
- greedy, random, epsilon-greedy
- sample-average estimate
- incremental update
- stationary versus non-stationary rewards
- sample-average versus constant step size

Core calculations:

- incremental action-value updates
- probability of selecting the greedy action:
  `(1 - epsilon) + epsilon/k`

Mastery evidence:

- explain exploration-exploitation
- calculate updates and selection probability independently
- choose a suitable step size for stationary and non-stationary cases

## 5. Advanced MAB Methods

Teach:

- decaying epsilon
- optimistic initial values
- UCB and uncertainty bonus
- softmax and temperature
- gradient-bandit intuition
- Thompson sampling only after core methods

Core calculations:

- UCB scores and action choice
- softmax probabilities

Mastery evidence:

- explain every UCB term
- explain high versus low temperature
- compare methods by exploration mechanism and limitations

## 6. Monte Carlo Prediction

Teach:

- model-free learning from complete episodes
- finite return
- first-visit versus every-visit MC
- prediction or policy evaluation
- sample-average and incremental MC

Core calculations:

- backward return calculation
- first-visit and every-visit values
- incremental update

Mastery evidence:

- calculate both visit variants independently
- explain why MC waits for termination
- explain why basic MC does not bootstrap

## 7. Monte Carlo Control

Teach:

- prediction versus control
- estimating `q_pi(s,a)`
- policy evaluation plus improvement
- exploring starts and epsilon-soft policies
- on-policy versus off-policy
- purpose of importance sampling

Core calculations:

- update action values from an episode
- make a policy epsilon-greedy with respect to `Q`

Mastery evidence:

- explain why action values are needed without a model
- trace the MC control loop
- distinguish behavior and target policies

## 8. Temporal-Difference Learning

Teach:

- online sample-based update
- TD target and TD error
- bootstrapping
- TD(0) prediction
- bias and variance intuition
- terminal next-state value

Core calculation:

`V(S_t) <- V(S_t) + alpha[R_(t+1) + gamma V(S_(t+1)) - V(S_t)]`

Mastery evidence:

- independently calculate target, error, and updated value
- explain bootstrapping
- compare TD with MC

## 9. DP Versus MC Versus TD

The learner must reproduce this comparison from memory:

| Property | DP | MC | TD |
|---|---|---|---|
| Needs model | Yes | No | No |
| Data | Full expectation | Complete episode | One-step sample |
| Bootstraps | Yes | No | Yes |
| Update timing | Planning sweep | Episode end | Every step |
| Target | Expected backup | Sampled return | Reward plus next estimate |
| Continuing tasks | With model | Basic MC is unsuitable | Natural fit |

Mastery evidence:

- rebuild the table without notes
- identify the method from a scenario
- explain target, update timing, model need, and bootstrapping

## 10. Exam Readiness

Require:

- formula sheet reconstructed from memory
- at least two numericals per major topic
- four-question timed mock
- error log with corrected examples
- at least 80% on the final closed-book mastery test
