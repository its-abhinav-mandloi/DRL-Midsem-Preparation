# DRL Sample Questions Topic Wise

Collected from the lecture PPTs inside `DRL/Materials`.

## K-Armed Bandits And Exploration Vs Exploitation
Source: `DRL #6- Multi-Armed Bandits.pptx`

1. What action should the agent take now?
2. Should the agent exploit its current knowledge and select the action with the highest current estimate?
3. Should the agent explore actions that it has not tried enough?
4. When do you know your estimates are good enough?
5. How do we define the best action in a multi-armed bandit problem?
6. How do we maintain the estimate of expected rewards for each action?
7. How do we use the estimate in selecting the right action?
8. In `epsilon`-greedy action selection, for the case of two actions and `epsilon = 0.5`, what is the probability that the greedy action is selected?
9. What happens if the reward variance is larger, say `10` instead of `1`?
10. What if the bandit task is non-stationary?
11. Explain how optimistic initial values can fail to explore adequately in a non-stationary scenario.
12. How do we extend the solution for a non-associative task to an associative task?

## Upper Confidence Bound
Source: `DRL #6- Multi-Armed Bandits_UCB (1).pptx`

1. What are problems whose solutions are modeled as multi-armed bandits?
2. How do we balance exploration and exploitation using UCB?
3. On which time steps did a change definitely occur, and on which time steps could it possibly have occurred?
4. Given `Qn` and the `n`th reward `Rn`, how can the new average reward estimate be computed incrementally?
5. Compare constant step size and variable step size.

## Monte Carlo Methods
Source: `DRL #6-7 - Monte Carlo Methods (2).pptx`

1. What is meant by Monte Carlo in reinforcement learning?
2. How did we solve multi-armed bandit problems, and how does that idea connect to Monte Carlo methods?
3. Can averaging returns over experience be used for multi-state problems as well?
4. What is good about direct evaluation?
5. What is bad about direct evaluation?
6. If two states transition to the same next state with the same probability, how can their values still be different?
7. What about exploration in Monte Carlo methods?

## Additional Multi-Armed Bandit Practice
Source: `New_RL_MAB_3.pptx`

1. How do we define the best levers or actions?
2. How do we maintain the estimate of expected rewards for each action?
3. How do we use the estimate in selecting the right action?
4. What if the reward distribution changes over time?
5. What are the tradeoffs between constant and variable step-size updates?

## Thompson Sampling
Source: `Thompson-Sampling.pptx`

1. What is the Bayesian approach behind Thompson Sampling?
