# Sprint Mini-Mock 01: Deep Reinforcement Learning

Time: 75 minutes

Practice scoring proxy: 30 marks

Conditions: Closed book. Five questions of 6 practice marks each, mirroring
the official pattern of five questions at about 6% weight each. Show
definitions, formulas, and steps.

Status: Original sprint mini-mock based on the local DRL scope and sample-paper
analysis, not an instructor paper.

## Question 1: RL, Bandit, And MDP Classification [6 practice marks]

A food-delivery app chooses one of three offers for a rider every hour. The
current context includes location, battery, traffic, and order demand.

1. Define agent, environment, state, action, reward, and policy for this
   scenario. [2]
2. Case A: the offer changes only the immediate accepted order, not future
   context. Classify as ordinary bandit, associative/contextual bandit, or MDP.
   [1.5]
3. Case B: repeated long-distance offers drain battery and change future
   availability. Classify and justify. [1.5]
4. Distinguish immediate reward and long-term value. [1]

## Question 2: Bandit Updates And Epsilon-Greedy [6 practice marks]

There are four actions with estimates:

```text
Q(A)=2.0, Q(B)=1.5, Q(C)=2.0, Q(D)=0.5
```

Use `epsilon = 0.2`.

1. If ties among greedy actions are broken uniformly, calculate the probability
   of selecting action `A`. [1.5]
2. Calculate the probability of selecting action `D`. [1]
3. Starting from `Q_1=0`, update one action estimate with rewards
   `R1=2, R2=4, R3=3` using sample average. [1.5]
4. Starting from `Q=5`, update with reward `R=1` and constant step size
   `alpha=0.25`. [1]
5. State when constant step size is preferred over sample average. [1]

## Question 3: UCB And Exploration [6 practice marks]

At time `t=20`, three actions have:

```text
Q(A)=1.8, N(A)=10
Q(B)=1.5, N(B)=4
Q(C)=1.2, N(C)=1
```

Use `c=2` and:

```text
A_t = argmax_a [Q(a) + c * sqrt(ln(t) / N(a))]
```

1. Calculate the UCB score for each action. [3]
2. Select the action. [1]
3. Explain why UCB may select an action with lower current `Q`. [1]
4. Compare UCB exploration with epsilon-greedy exploration. [1]

## Question 4: MDP And Value Iteration [6 practice marks]

An MDP has states `S1` and `S2`, actions `a` and `b`, and `gamma=0.5`.
Assume `V_0(S1)=V_0(S2)=0`.

Transitions and rewards:

```text
S1,a -> S1 with p=1.0, r=1
S1,b -> S2 with p=1.0, r=3
S2,a -> S1 with p=0.5, r=0 and S2 with p=0.5, r=2
S2,b -> S2 with p=1.0, r=1
```

1. Write the value-iteration update. [1]
2. Compute `V_1(S1)`. [1.5]
3. Compute `V_1(S2)`. [1.5]
4. Give the greedy action after this iteration in each state. [1]
5. Explain synchronous update. [1]

## Question 5: Monte Carlo Prediction And Control [6 practice marks]

Episodes under a fixed policy produce these returns from first visits:

```text
Episode 1: first visit to S gives return 5
Episode 2: first visit to S gives return 1
Episode 3: first visit to S gives return 4
```

For action values:

```text
first visit to (S,A) gives returns 3, 7
first visit to (S,B) gives returns 4, 6
```

1. Estimate `V(S)` by first-visit Monte Carlo. [1]
2. Estimate `Q(S,A)` and `Q(S,B)`. [1.5]
3. Give the greedy action from these estimates. [1]
4. Explain prediction versus control. [1]
5. Explain why epsilon-soft policies help on-policy MC control. [1.5]

## Repair Rule

After marking, each wrong question must produce one fresh variant attempt before
the topic is recorded as repaired in `../error-log.md`.
