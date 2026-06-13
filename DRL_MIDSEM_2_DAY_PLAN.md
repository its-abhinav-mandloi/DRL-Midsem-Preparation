# DRL Mid-Semester: Two-Day Full-Syllabus Plan

## 1. Exam scope confirmed from the professor's slide

The mid-semester preparation slide in `DRL #6-7 - Monte Carlo Methods (2).pptx`
states:

- Weight: 30%
- Questions: 4, with sub-parts
- Introduction to Reinforcement Learning
- Multi-Armed Bandit Problem
- Markov Decision Process (MDP) framework
- Dynamic Programming solution
- Monte Carlo methods: prediction, control, and incremental MC
- Temporal-Difference learning

Assumption: the two preparation days are Saturday, June 13, 2026 and Sunday,
June 14, 2026, with the exam on or around Monday, June 15, 2026.

Full marks cannot be guaranteed, but this plan is designed to maximize the
score by covering every listed topic and emphasizing worked numericals,
comparisons, and closed-book recall.

## 2. What not to study yet

Do not spend scarce time on these until all mastery checks in this document
are complete:

- Distributed ML slides and HTML visualizations
- MCTS and AlphaGo
- Deep policy gradients
- Advanced importance-sampling proofs
- Full-length passive rewatching of every recording

For MC control, learn on-policy control properly. Also know the basic meaning
of off-policy learning and the purpose of importance sampling, but leave the
long proof until the core syllabus is secure.

## 3. The learning method for every block

Use a 50-minute study and 10-minute break cycle.

Every concept must pass through this sequence:

1. **See it:** draw the process or run a visualization.
2. **Say it:** explain it aloud in simple language without notes.
3. **Write it:** write the central formula and label every term.
4. **Use it:** solve one numerical or trace one algorithm by hand.
5. **Test it:** answer three closed-book questions.

Do not copy complete slides into notes. For each topic, create only:

- One visual diagram
- One formula box
- One worked example
- One comparison table
- Three likely exam questions

## 4. One real-world example connecting the syllabus

Use a food-delivery rider throughout the course.

```mermaid
flowchart LR
    S["State: location, time, battery"] --> A["Action: accept order, wait, recharge"]
    A --> E["Environment changes"]
    E --> R["Reward: income - delay - energy cost"]
    R --> S2["Next state"]
    S2 --> A
```

- **RL:** the rider learns actions that maximize long-term income.
- **MAB:** at one fixed location, choose one of several restaurants without
  considering a changing state.
- **MDP:** location, traffic, time, and battery form states; actions cause
  probabilistic state transitions.
- **DP:** use policy/value iteration when all traffic transition
  probabilities and rewards are known.
- **MC:** estimate values from completed delivery shifts when the model is
  unknown.
- **TD:** update the current state's value after every delivery step without
  waiting for the shift to finish.

## 5. Big-picture concept map

```mermaid
flowchart TD
    RL["Reinforcement Learning"] --> MAB["MAB: one state, repeated choices"]
    RL --> MDP["MDP: sequential states and actions"]
    MDP --> B["Bellman equations"]
    B --> DP["DP: known model, full expectation"]
    MDP --> MC["MC: unknown model, complete sampled episodes"]
    MDP --> TD["TD: unknown model, one-step samples"]
    MC --> C["Prediction and control"]
    TD --> BOOT["Bootstrapping"]
```

The most important conceptual progression is:

`known model -> DP`, `unknown model + complete episode -> MC`,
`unknown model + step-by-step update -> TD`.

---

# DAY 1: Saturday, June 13

## 1:30 PM-1:50 PM: Setup and diagnostic

- Make six blank sections in a notebook: RL, MAB, MDP, DP, MC, TD.
- On a blank page, write everything currently remembered about each topic.
- Mark each section red, yellow, or green.
- Keep the professor's decks and this plan open.
- Put the phone away for each 50-minute block.

Output: a baseline showing what is actually weak.

## 1:50 PM-2:50 PM: Introduction to RL

Learn:

- Agent, environment, state, action, reward
- Policy, value function, action-value function, model
- Agent-environment interaction loop
- Immediate reward versus long-term return
- Episodic versus continuing tasks
- Prediction versus control
- Exploration versus exploitation

Visual task: redraw the food-delivery loop and label
`S_t, A_t, R_(t+1), S_(t+1)`.

Core formulas:

```text
Return:
G_t = R_(t+1) + gamma R_(t+2) + gamma^2 R_(t+3) + ...

State value:
v_pi(s) = E_pi[G_t | S_t = s]

Action value:
q_pi(s,a) = E_pi[G_t | S_t = s, A_t = a]
```

Real examples:

- Chess: sparse terminal reward
- Robot navigation: negative reward per step, positive goal reward
- Recommendations: click or purchase reward
- Delivery rider: income minus travel cost

Mastery check:

1. Explain RL without using the words "machine learning."
2. Distinguish reward, return, value, and policy.
3. Give one episodic and one continuing task.
4. Explain why maximizing the next reward may produce a bad policy.

## 3:00 PM-5:10 PM: MDP framework

Learn:

- Markov property
- MDP tuple `(S, A, P, R, gamma)`
- Transition probability and expected reward
- Trajectory and episode
- Terminal state
- Discount factor
- State-value and action-value functions
- Bellman expectation equation
- Bellman optimality equation

Visual task: draw a 3-state delivery map:

```text
[Restaurant] --deliver--> [Customer] --return--> [Restaurant]
      |                         |
   recharge                  traffic
      v                         v
 [Charging] <-------------- [Delayed]
```

Assign probabilities and rewards to at least four arrows.

Core formulas:

```text
Bellman expectation for a fixed policy:
v_pi(s) = sum_a pi(a|s) sum_(s',r) p(s',r|s,a)
          [r + gamma v_pi(s')]

Bellman optimality:
v_*(s) = max_a sum_(s',r) p(s',r|s,a)
         [r + gamma v_*(s')]

Connection:
v_pi(s) = sum_a pi(a|s) q_pi(s,a)
```

Hand-worked numerical:

- Create two non-terminal states and one terminal state.
- Use `gamma = 0.9`.
- Give each action two possible next states.
- Calculate one Bellman backup by hand.
- Repeat after changing one transition probability.

Mastery check:

1. State the Markov property in plain language.
2. Name and explain all five components of an MDP.
3. Explain what changes when `gamma = 0`, `gamma` is near 1, or the task is
   episodic.
4. Starting from the definition of return, explain the intuition behind the
   Bellman equation.
5. Distinguish `v_pi`, `q_pi`, `v_*`, and `q_*`.

## 5:10 PM-5:50 PM: Meal and walk

No screen and no lecture. Let the MDP material settle.

## 5:50 PM-8:00 PM: Dynamic Programming

Learn:

- DP requires a complete environment model
- Iterative policy evaluation
- Policy improvement
- Policy iteration
- Value iteration
- Synchronous sweeps and convergence intuition
- Prediction versus control in DP

Algorithm pictures:

```mermaid
flowchart LR
    P["Initial policy"] --> E["Policy evaluation"]
    E --> I["Greedy policy improvement"]
    I --> C{"Policy stable?"}
    C -- No --> E
    C -- Yes --> O["Optimal policy"]
```

```mermaid
flowchart LR
    V["Initial V(s)"] --> B["Optimality backup with max"]
    B --> D{"Values stable?"}
    D -- No --> B
    D -- Yes --> G["Extract greedy policy"]
```

Core updates:

```text
Policy evaluation:
V_(k+1)(s) = sum_a pi(a|s) sum_(s',r) p(s',r|s,a)
             [r + gamma V_k(s')]

Value iteration:
V_(k+1)(s) = max_a sum_(s',r) p(s',r|s,a)
             [r + gamma V_k(s')]
```

Hand-worked numerical:

- Use the small MDP created in the previous block.
- Start every non-terminal value at zero.
- Perform two complete policy-evaluation sweeps.
- Improve the policy greedily.
- Perform two value-iteration sweeps.
- Compare the selected action after each sweep.
- Open `DRL_VISUAL_LAB.html`, select **Bellman + DP**, and repeat the sweeps
  while changing `gamma` and the fixed policy.

Essential comparison:

| Method | Evaluation | Improvement | Stops when |
|---|---|---|---|
| Policy iteration | Evaluate current policy, often to convergence | Greedy update | Policy is stable |
| Value iteration | One optimality backup per sweep | Max is inside update | Values change below threshold |

Mastery check:

1. Why is DP called model-based?
2. Distinguish policy evaluation, policy improvement, and control.
3. Trace one policy-iteration cycle.
4. Explain why value iteration combines evaluation and improvement.
5. Solve one two-state update without looking at formulas.

## 8:00 PM-8:40 PM: Dinner

## 8:40 PM-10:50 PM: MAB foundations

Use:

- `Materials/DRL #6- Multi-Armed Bandits.pptx`
- `Materials/Complete_EnE.ipynb`

Learn:

- A bandit is a one-state decision problem
- True action value `q_*(a)` versus estimate `Q_t(a)`
- Greedy, random, and epsilon-greedy selection
- Exploration-exploitation dilemma
- Sample-average action values
- Incremental update
- Stationary versus non-stationary rewards
- Constant step size versus sample-average step size

Real example:

An app must repeatedly select one of four advertisements. Each ad has an
unknown click probability. Exploitation displays the currently best ad;
exploration gathers information about uncertain ads.

Core formulas:

```text
True action value:
q_*(a) = E[R_t | A_t = a]

Sample estimate:
Q_t(a) = sum of rewards from action a / number of times action a was chosen

Incremental update:
Q_(n+1) = Q_n + alpha_n [R_n - Q_n]

For sample average:
alpha_n = 1/n

For non-stationary rewards:
alpha_n = a small constant
```

Important epsilon-greedy probability:

```text
With k actions and one unique greedy action:
P(select greedy action) = (1 - epsilon) + epsilon/k

Example from the professor's slides:
k = 2, epsilon = 0.5
P(greedy action) = 0.5 + 0.5/2 = 0.75
```

Visual lab:

1. Open `DRL_VISUAL_LAB.html` and select **Bandit Lab**.
2. Run pure exploration, pure exploitation, and epsilon-greedy.
3. Inspect cumulative reward, average reward, and arm-selection counts.
4. Change `epsilon` from `0.1` to `0`, `0.5`, and `1.0`.
5. Predict each result before running it.
6. Use `Complete_EnE.ipynb` later if its Python dependencies are available.

Mastery check:

1. Why can a greedy agent permanently choose a bad arm?
2. Why is pure random selection also poor?
3. Calculate four incremental action-value updates by hand.
4. Calculate the probability of selecting the greedy action for arbitrary
   `epsilon` and `k`.
5. Explain why constant `alpha` is useful in a non-stationary problem.

## 11:00 PM-11:30 PM: Day 1 closed-book recall

On one blank sheet:

- Draw the RL loop.
- Write the MDP tuple.
- Write Bellman expectation and optimality equations.
- Write policy-evaluation and value-iteration updates.
- Write the incremental bandit update.
- State the difference among DP, MC, and TD in one sentence each.

Circle every missing part. These circles become the first review items on
Day 2. Stop by 11:30 PM and sleep for at least seven hours.

---

# DAY 2: Sunday, June 14

## 7:30 AM-8:00 AM: Retrieval warm-up

- Recreate the Day 1 formula sheet without notes.
- Correct it in a different color.
- Spend at most ten minutes rereading; use the remaining time to retrieve.

## 8:00 AM-10:10 AM: MAB advanced strategies and numericals

Learn:

- Decaying epsilon
- Optimistic initial values
- Upper Confidence Bound (UCB)
- Softmax action selection and temperature
- Gradient bandit intuition
- Basic Thompson-sampling intuition only after the above topics

Core formulas:

```text
UCB:
A_t = argmax_a [Q_t(a) + c sqrt(ln(t) / N_t(a))]

Softmax:
P(A_t = a) = exp(H_t(a)/tau) / sum_b exp(H_t(b)/tau)
```

Interpretation:

- UCB value estimate = exploitation term + uncertainty bonus.
- Larger `c` creates more exploration.
- High softmax temperature creates a flatter, more exploratory distribution.
- Low temperature makes selection close to greedy.
- Optimistic initial values force early exploration but are weak for
  non-stationary tasks because the initial optimism eventually disappears.

Visual lab:

1. In `DRL_VISUAL_LAB.html`, compare epsilon-greedy, greedy, random, and UCB.
2. Change UCB `c` to `0.1`, `1`, and `5`.
3. Switch among the clear-winner, close-arms, and early-trap environments.
4. Use `Complete_EnE.ipynb` for optimistic values and softmax if its Python
   dependencies are available.
5. Use `DRL_MAB_Codes (1).ipynb` for cumulative regret if its dependencies
   are available.
6. Predict every curve before running it.

Hand-worked numerical:

- Given three arms with specified `Q`, `N`, `t`, and `c`, compute all UCB
  scores and select the action.
- Given three preferences and a temperature, calculate softmax
  probabilities.

Mastery check:

1. Explain every term in UCB.
2. Compare epsilon-greedy and UCB.
3. Explain the role of temperature.
4. Explain optimistic initialization and its limitation.
5. Choose a strategy for stationary and non-stationary ad clicks and justify
   the choice.

## 10:20 AM-12:40 PM: Monte Carlo prediction

Use `Materials/DRL #6-7 - Monte Carlo Methods (2).pptx`.

Learn:

- MC is model-free and sample-based
- MC waits for complete episodes
- Return from time `t`
- First-visit versus every-visit MC
- Policy evaluation/prediction
- Incremental MC
- Sample-average and constant-step updates

Core formulas:

```text
Finite episodic return:
G_t = R_(t+1) + gamma R_(t+2) + ... +
      gamma^(T-t-1) R_T

MC sample-average update:
V(S_t) <- V(S_t) + [1/N(S_t)] [G_t - V(S_t)]

Constant-step incremental MC:
V(S_t) <- V(S_t) + alpha [G_t - V(S_t)]
```

Visual example:

Imagine complete delivery shifts:

```text
Episode 1: Restaurant -> Customer -> Charging -> Terminal
Episode 2: Restaurant -> Traffic  -> Customer -> Terminal
Episode 3: Restaurant -> Customer -> Terminal
```

For each occurrence of a state, move backward from terminal and calculate
its return. Average the observed returns.

Hand-worked numerical:

- Reproduce the professor's first-visit/every-visit example for states A and
  B.
- Create an episode in which A occurs three times.
- Calculate first-visit `V(A)`.
- Calculate every-visit `V(A)`.
- Repeat with `gamma = 0.9`.

Mastery check:

1. Why does MC not need transition probabilities?
2. Why must basic MC wait until the episode ends?
3. Distinguish first-visit and every-visit MC.
4. Perform a backward return calculation without notes.
5. Explain incremental MC in one formula and one sentence.

## 12:40 PM-1:25 PM: Lunch and rest

## 1:25 PM-3:25 PM: Monte Carlo control

Learn:

- Prediction estimates values for a fixed policy
- Control finds an improved or optimal policy
- Estimating `q_pi(s,a)` is more useful for model-free control
- Exploration starts or epsilon-soft policies ensure actions are sampled
- Generalized Policy Iteration idea: evaluation plus improvement
- On-policy versus off-policy definitions
- Importance sampling purpose, at a basic level

Control loop:

```mermaid
flowchart LR
    P["Generate episode using policy"] --> Q["Estimate Q(s,a) from returns"]
    Q --> I["Make policy epsilon-greedy with respect to Q"]
    I --> P
```

Key exam sentence:

`MC prediction evaluates a given policy; MC control repeatedly evaluates and
improves the policy while maintaining exploration.`

For off-policy MC:

- Behavior policy generates data.
- Target policy is the policy being evaluated or improved.
- Importance sampling corrects for the difference between their trajectory
  probabilities.
- Ordinary importance sampling is unbiased but can have high variance.
- Weighted importance sampling is initially biased but usually has bounded,
  lower variance.

Mastery check:

1. Distinguish prediction and control.
2. Why estimate action values instead of only state values in model-free
   control?
3. Why is exploration necessary for MC control?
4. Distinguish on-policy and off-policy learning.
5. Explain the purpose, not the proof, of importance sampling.

## 3:35 PM-5:35 PM: Temporal-Difference learning

Learn:

- TD learns directly from experience
- TD updates after each transition
- TD target
- TD error
- Bootstrapping
- Bias-variance intuition
- TD(0) prediction
- Relationship among DP, MC, and TD

Core formulas:

```text
TD target:
R_(t+1) + gamma V(S_(t+1))

TD error:
delta_t = R_(t+1) + gamma V(S_(t+1)) - V(S_t)

TD(0) update:
V(S_t) <- V(S_t) + alpha delta_t
```

Visual comparison:

```text
MC target:  complete observed return
            R1 + gamma R2 + gamma^2 R3 + ... + terminal

TD target:  one observed reward + estimated next-state value
            R1 + gamma V(next state)
```

Real example:

- MC waits until the delivery shift finishes to judge the starting state.
- TD updates the starting state immediately after seeing the next location
  and its current estimated value.

Hand-worked numerical:

- Given `V(S_t)=4`, `R_(t+1)=2`, `V(S_(t+1))=5`, `gamma=0.9`,
  and `alpha=0.1`, calculate the TD target, TD error, and updated value.
- Repeat for a terminal next state, where its value is zero.
- Compare the update with an MC return of 10.
- Open `DRL_VISUAL_LAB.html`, select **MC vs TD**, and run one slow episode
  before running 20 episodes.

Mastery check:

1. Define bootstrapping.
2. Identify the TD target and TD error.
3. Why can TD learn before an episode terminates?
4. Why is TD usually lower variance but more biased than MC?
5. Solve three TD(0) updates without notes.

## 5:35 PM-6:00 PM: Break

## 6:00 PM-7:15 PM: Master comparison and formula reconstruction

Recreate this table from memory:

| Property | DP | MC | TD |
|---|---|---|---|
| Needs model | Yes | No | No |
| Uses samples | No, full expectation | Complete episode | One-step transition |
| Bootstraps | Yes | No | Yes |
| Update time | Planning sweeps | End of episode | Every step |
| Works naturally for continuing tasks | With model | Basic MC: no | Yes |
| Target | Expected backup | Actual sampled return | Reward + estimated next value |
| Typical variance | Low | High | Lower than MC |
| Typical bias | Depends on current estimates | Return target is unbiased | Bootstrapped target is biased |

Then reconstruct these without notes:

- Return
- Bellman expectation equation
- Bellman optimality equation
- Sample-average incremental update
- UCB
- MC update
- TD target, error, and update

## 7:15 PM-7:55 PM: Dinner

## 7:55 PM-9:25 PM: Four-question timed mock

Use 90 minutes. No notes for the first 70 minutes.

### Question 1: RL and MDP

- Define the RL elements.
- Formulate the delivery problem as an MDP.
- Calculate a return.
- Perform one Bellman expectation backup.
- Distinguish `v_pi` and `q_pi`.

### Question 2: MAB

- Update action values from a reward sequence.
- Calculate epsilon-greedy selection probability.
- Calculate a UCB action.
- Compare epsilon-greedy, UCB, and optimistic initialization.
- Explain stationary versus non-stationary updates.

### Question 3: Dynamic Programming

- Perform two policy-evaluation sweeps on a small MDP.
- Improve the policy.
- Perform one value-iteration sweep.
- Compare policy iteration and value iteration.

### Question 4: MC and TD

- Calculate first-visit and every-visit returns.
- Perform an incremental MC update.
- Perform two TD(0) updates.
- Compare DP, MC, and TD.
- Distinguish prediction and control.

Mock marking:

- 40% numerical correctness
- 25% correct formula with all terms identified
- 20% conceptual explanation
- 15% clean structure, diagrams, and comparison

## 9:25 PM-10:25 PM: Error repair

For every mock error, write:

```text
Error:
Why I made it:
Correct rule:
One new example:
```

Redo every incorrect numerical from a blank page. Do not merely read the
solution.

## 10:25 PM-11:00 PM: Final one-page sheet

The sheet should contain only:

- RL loop and MDP tuple
- Return, `v_pi`, and `q_pi`
- Bellman expectation and optimality equations
- Policy iteration versus value iteration
- Incremental action-value update
- Epsilon-greedy probability and UCB
- MC first/every-visit distinction and update
- TD target, error, and update
- DP versus MC versus TD table

Sleep by 11:00 PM. An extra hour of exhausted reading is worth less than
being able to calculate cleanly in the exam.

---

# EXAM MORNING: Monday, June 15

Use 60-75 minutes only:

1. Rebuild the formula sheet from memory: 20 minutes.
2. Solve one MAB update and one UCB selection: 15 minutes.
3. Solve one Bellman backup: 10 minutes.
4. Solve one MC return and one TD update: 15 minutes.
5. Read the DP/MC/TD comparison once: 5 minutes.

Do not start a new topic or watch a full lecture.

## Answer-writing strategy

For every numerical answer:

1. Write the formula.
2. Substitute values clearly.
3. Show intermediate values.
4. Box the final answer.
5. Add one sentence interpreting it.

For every theory comparison:

- Start with a one-line definition.
- Use a table with three to five properties.
- Add one real-world example.
- State one advantage and one limitation.

For every algorithm:

- State input and required knowledge.
- Write initialization.
- Show the repeated update.
- State the stopping condition.
- State the output.

## High-probability mistakes to avoid

- Confusing immediate reward with return
- Forgetting the discount factor
- Using `max` in policy evaluation instead of the policy probabilities
- Forgetting that value iteration has `max` inside the backup
- Updating an unselected bandit arm
- Forgetting the random-selection contribution to the greedy action in
  epsilon-greedy
- Dividing by total steps instead of the number of times that action/state
  was visited
- Treating first-visit and every-visit MC as identical
- Using the MC return as the TD target
- Forgetting that a terminal state's value is zero
- Saying MC bootstraps; basic MC does not bootstrap
- Saying TD needs a model; TD is model-free

## Material priority

1. `DRL_VISUAL_LAB.html`
2. `DRL #6-7 - Monte Carlo Methods (2).pptx`
3. `DRL #6- Multi-Armed Bandits.pptx`
4. `DRL #6- Multi-Armed Bandits_UCB (1).pptx`
5. `Complete_EnE.ipynb` when Python dependencies are available
6. `DRL_MAB_Codes (1).ipynb` when Python dependencies are available
7. `Thompson-Sampling.pptx` only after the core MAB topics
8. Recordings only for a specific unresolved concept

## Final readiness test

You are exam-ready when all of these are true:

- I can draw the agent-environment loop from memory.
- I can formulate a real problem as an MDP.
- I can calculate a discounted return.
- I can perform Bellman expectation and optimality backups.
- I can trace policy iteration and value iteration.
- I can perform incremental bandit updates.
- I can calculate epsilon-greedy probability and UCB scores.
- I can calculate first-visit and every-visit MC estimates.
- I can explain MC prediction and MC control.
- I can perform incremental MC and TD(0) updates.
- I can reproduce the DP/MC/TD table without notes.
- I can complete the four-question mock within 90 minutes.
