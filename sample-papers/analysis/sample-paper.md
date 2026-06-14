# DRL Sample Paper: Extracted Questions and Model Answers

## Source Record

- Recording: `2026-06-13 - L08 - Revision and Wrap-up.mp4`
- Paper shown from approximately `01:34:00` to `02:11:00`
- Paper title: Mid Term Regular
- Original examination date visible in the paper: December 21, 2025, 09:00 AM
- Duration: 2 hours
- Total marks: 30
- Pattern: 4 compulsory questions, 7.5 marks each

> Important: This is a previous-semester sample paper shown by the teacher.
> The confirmed June 21, 2026 exam pattern is 5 questions of approximately
> 6 marks each. Use this paper to learn the question style and applications,
> not as confirmation that the current paper will contain four questions.

## Instructions Shown in the Paper

1. Answer all questions. Answer all parts of a question consecutively and
   start each answer on a fresh page.
2. Write answers neatly on A4 paper, scan, and upload.
3. Write your name and sign at the end of all pages.
4. State any assumptions clearly at the beginning of the answer.

## Important Extraction Assumptions

1. In Question 1(c), the initial value function is not stated. The standard
   value-iteration initialization `V_0(s)=0` is used.
2. In Question 3(a), the expression after "Assume" was not visible in the
   shared PDF rendering. The solution uses `Q_0(a)=0` for every action.
3. In Question 4(c), no previous return counts and no epsilon value are
   supplied. The listed `Q` values are treated as arbitrary initialization,
   so each first observed return becomes the new estimate. The improved
   policy is given symbolically and also illustrated using `epsilon=0.1`.

---

# Question 1: RL, Bandits, MDP, and Value Iteration

**Marks: 1.5 + 2 + 4 = 7.5**

## Extracted Question

A mobile health-monitoring wristband must choose among three modes each hour,
based on the current activity `{resting, moderate, high}`:

- Mode A: low power, moderate accuracy
- Mode B: medium power, high accuracy
- Mode C: high power, very high accuracy

The immediate benefit (reward) from each mode changes based on the user's
physical activity.

### (a) [1.5 marks]

State why RL, rather than supervised learning, fits this setting, and give a
one-line distinction between immediate reward and long-term value.

### (b) [2 marks]

Using the same wristband scenario:

- **Case 1:** The user's activity pattern is independent of the selected mode;
  choosing Mode A or B now does not affect future rewards.
- **Case 2:** A firmware adaptation makes prolonged use of Mode C raise battery
  temperature, reducing future rewards for power-hungry modes.

1. Classify Case 1 as a Multi-Armed Bandit or Finite MDP and justify it.
2. Classify Case 2 and explain whether the added dependency changes the
   problem class.

### (c) [4 marks]

For the MDP below, calculate the values of states
`{resting, moderate activity, high activity}`, in that order, using
synchronous value iteration. Mode A and Mode B are available in every state.
Use `gamma=0.1` and perform one iteration.

The transition diagram shown in the paper represents:

| Current state | Action | Next state | Probability | Reward |
|---|---|---|---:|---:|
| Resting | A | Resting | 1.0 | 1 |
| Resting | B | Resting | 0.6 | 1 |
| Resting | B | Moderate | 0.4 | 2 |
| Moderate | A | Moderate | 0.6 | 1 |
| Moderate | A | Resting | 0.4 | 2 |
| Moderate | B | Moderate | 0.4 | 1 |
| Moderate | B | High | 0.6 | 2 |
| High | A | High | 0.5 | 1 |
| High | A | Moderate | 0.5 | 1 |
| High | B | High | 1.0 | 1 |

## Model Answer

### (a)

RL fits because the wristband must learn through interaction and evaluative
rewards which mode works best for each activity, rather than learning from
labelled examples containing the correct mode.

- **Immediate reward:** benefit received directly after selecting a mode.
- **Long-term value:** expected discounted sum of current and future rewards
  from a state or state-action pair.

### (b)

1. **Case 1 is a contextual or associative bandit.** The current activity is
   context, but the chosen mode does not alter the next situation or future
   rewards. If forced to choose only MAB or MDP, classify it as MAB.
2. **Case 2 is a finite MDP.** Mode C changes battery temperature, which changes
   future rewards. The action therefore affects future state and consequences.

### (c)

The synchronous value-iteration update is

```text
V_(k+1)(s) = max_a sum_(s',r) p(s',r | s,a)
             [r + gamma V_k(s')]
```

Assume `V_0(s)=0` for all states. Therefore, in the first iteration only the
expected immediate rewards contribute.

#### Resting

```text
q(Rest,A) = 1(1 + 0.1(0)) = 1

q(Rest,B) = 0.6(1 + 0.1(0)) + 0.4(2 + 0.1(0))
          = 0.6 + 0.8
          = 1.4

V_1(Rest) = max(1, 1.4) = 1.4
```

#### Moderate activity

```text
q(Moderate,A) = 0.6(1) + 0.4(2) = 1.4

q(Moderate,B) = 0.4(1) + 0.6(2) = 1.6

V_1(Moderate) = max(1.4, 1.6) = 1.6
```

#### High activity

```text
q(High,A) = 0.5(1) + 0.5(1) = 1
q(High,B) = 1(1) = 1

V_1(High) = max(1, 1) = 1
```

**Answer in the requested order:**

```text
V_1 = [1.4, 1.6, 1.0]
```

The greedy actions after this iteration are Mode B in Resting, Mode B in
Moderate, and either mode in High.

---

# Question 2: ICU Ventilator MDP

**Marks: 2.5 + 2 + 1.5 + 1.5 = 7.5**

## Extracted Question

In an ICU, clinicians periodically adjust a patient's ventilator settings to
maintain optimal blood oxygen saturation (`SpO2`). The system is modelled as a
finite MDP. Oxygenation and respiratory indicators are categorized as
`lowO2`, `highO2`, or `OptimalO2`.

The clinician-assist AI may:

- increase pressure,
- decrease pressure, or
- maintain the current settings.

With probability `0.4`, increasing or decreasing pressure does not change the
patient's health. Maintaining the same setting always retains the current
condition. The goal is to stabilize `SpO2` within safe thresholds while
avoiding over-ventilation. The patient is stabilized after `OptimalO2` is
observed for four consecutive recordings.

### (a) [2.5 marks]

Formulate the MDP, state its components clearly, and diagrammatically represent
the model dynamics. Assume equal likelihood for scenarios not explicitly
specified.

### (b) [2 marks]

Analyze the safety impact of these reward designs. Which is preferred and why?
Answer in exactly two statements, covering the behavior encouraged and why one
design is preferable.

- Design A: reward `+10` for moving from `lowO2` to `OptimalO2`.
- Design B: reward `-10` for moving from `OptimalO2` to `highO2`.

### (c) [1.5 marks]

Is the task episodic or continuing? Justify in no more than 30 words.

### (d) [1.5 marks]

If `gamma=0.01`, what is the impact on patient stability? Justify in no more
than 30 words.

## Model Answer

### (a)

#### MDP components

- **Agent:** clinician-assist ventilator controller.
- **Environment:** patient and respiratory system.
- **Basic oxygen states:** `L=lowO2`, `O=OptimalO2`, and `H=highO2`.
- **Actions:** `I=increase`, `D=decrease`, and `M=maintain`.
- **Rewards:** positive for achieving and sustaining safe oxygenation; negative
  for hypoxia, hyperoxia, unsafe changes, or over-ventilation.
- **Discount factor:** `gamma` determines the importance of future safety.
- **Terminal condition:** four consecutive `OptimalO2` observations.

Because termination depends on four consecutive observations, oxygen category
alone is not Markov. A complete state should include the current oxygen
category and the current optimal-reading streak:

```text
s = (oxygen category, k), where k is in {0,1,2,3,4}
```

`k=4` is the stabilized terminal state. This preserves the Markov property.

#### Transition model

For an ordinary non-boundary pressure adjustment:

- the intended oxygen-state change occurs with probability `0.6`;
- no health-state change occurs with probability `0.4`;
- maintaining pressure produces a self-transition with probability `1`.

One reasonable boundary interpretation is:

| State | Increase pressure | Decrease pressure | Maintain |
|---|---|---|---|
| Low | Optimal: 0.6, Low: 0.4 | Low: 1.0 | Low: 1.0 |
| Optimal | High: 0.6, Optimal: 0.4 | Low: 0.6, Optimal: 0.4 | Optimal: 1.0 |
| High | High: 1.0 | Optimal: 0.6, High: 0.4 | High: 1.0 |

After every `OptimalO2` observation, increment `k`. Reset `k` to zero after a
Low or High observation. Transition to the terminal stabilized state at `k=4`.

```mermaid
flowchart LR
    L["Low O2"] -->|"Increase: 0.6"| O["Optimal O2"]
    L -->|"Increase fails: 0.4"| L
    O -->|"Increase: 0.6"| H["High O2"]
    O -->|"Decrease: 0.6"| L
    O -->|"Adjustment fails: 0.4"| O
    H -->|"Decrease: 0.6"| O
    H -->|"Decrease fails: 0.4"| H
    L -->|"Maintain: 1"| L
    O -->|"Maintain: 1"| O
    H -->|"Maintain: 1"| H
    O -->|"Fourth consecutive optimal reading"| T["Stabilized terminal"]
```

### (b)

1. Design A encourages correction of hypoxia, while Design B discourages
   unsafe overshooting from optimal oxygenation into high oxygenation.
2. Design B is preferable for safety because it directly penalizes
   over-ventilation; Design A alone does not discourage excessive pressure
   after the patient becomes optimal.

### (c)

**Answer within 30 words:** It is episodic because an episode terminates when
four consecutive recordings show `OptimalO2`, indicating that the patient has
reached the defined stabilized terminal state.

### (d)

**Answer within 30 words:** With `gamma=0.01`, the agent is almost myopic. It
may prefer immediate reward and undervalue maintaining safe oxygenation across
four readings, reducing stable long-term control.

---

# Question 3: Bandit Action-Value Updates and Exploration

**Marks: 3 + 1.5 + 1 + 2 = 7.5**

## Extracted Question

An online pharmaceutical platform uses a multi-armed bandit to recommend
adherence-support interventions based on a customer's current state, such as
health condition, medication stock, and medicine risk.

The actions are:

- `S`: SMS reminder to refill medication
- `T`: teleconsultation scheduling with a doctor
- `R`: reminder about lab tests
- `C`: counselling call by a pharmacist

Observed `(time, action, reward)` tuples are:

```text
(1,S,7), (2,T,5), (3,R,6), (4,C,4),
(5,S,8), (6,T,6), (7,R,7), (8,C,5)
```

### (a) [3 marks]

Use the exponential recency-weighted update with `alpha=0.5` to revise the
action values and identify the best intervention.

### (b) [1.5 marks]

Using part (a), explain the significance of `alpha`. What happens if
`alpha=1`? Answer in no more than 30 words.

### (c) [1 mark]

Explain the significance of the confidence level in UCB selection, using this
case for illustration. Answer in no more than 30 words.

### (d) [2 marks]

Consider only the first five time steps. On some steps, the epsilon case may
have selected an action randomly.

1. On which time steps did this definitely occur? Why?
2. On which time steps could it possibly have occurred? Why?

## Model Answer

### (a)

Use

```text
Q_new(a) = Q_old(a) + alpha[R - Q_old(a)]
```

Assume `Q_0(a)=0` and `alpha=0.5`.

| Time | Action | Reward | Calculation | New value |
|---:|---|---:|---|---:|
| 1 | S | 7 | `0 + 0.5(7-0)` | 3.5 |
| 2 | T | 5 | `0 + 0.5(5-0)` | 2.5 |
| 3 | R | 6 | `0 + 0.5(6-0)` | 3.0 |
| 4 | C | 4 | `0 + 0.5(4-0)` | 2.0 |
| 5 | S | 8 | `3.5 + 0.5(8-3.5)` | 5.75 |
| 6 | T | 6 | `2.5 + 0.5(6-2.5)` | 4.25 |
| 7 | R | 7 | `3 + 0.5(7-3)` | 5.0 |
| 8 | C | 5 | `2 + 0.5(5-2)` | 3.5 |

Final estimates:

```text
Q(S)=5.75, Q(T)=4.25, Q(R)=5.00, Q(C)=3.50
```

The best estimated intervention is **S, the SMS refill reminder**, because it
has the largest action-value estimate, `5.75`.

### (b)

**Answer within 30 words:** `alpha` controls recency. At `0.5`, old and new
evidence are blended. At `alpha=1`, each estimate becomes only its latest
reward: `S=8,T=6,R=7,C=5`.

### (c)

**Answer within 30 words:** UCB's confidence bonus is larger for less-tried
interventions. Increasing `c` explores uncertain actions more; decreasing `c`
favors interventions with high current estimated adherence reward.

### (d)

After each of the first four updates:

| Before time | Current greedy action |
|---:|---|
| 1 | All actions tied at zero |
| 2 | S |
| 3 | S |
| 4 | S |
| 5 | S |

1. **Definitely random exploration:** time steps `2, 3, and 4`. The unique
   greedy action was S, but actions T, R, and C were selected.
2. **Possibly random exploration:** time steps `1 and 5`. At time 1 all actions
   were tied, and at time 5 S was greedy; random exploration can still select
   a tied or greedy action.

Strictly, exploration is possible at every time step. The second answer lists
the steps where exploration is possible but cannot be proved from the observed
action.

---

# Question 4: Model-Free Control and First-Visit MC

**Marks: 2 + 2 + 3.5 = 7.5**

## Extracted Question

### (a) [2 marks]

In a model-free MDP, explain why estimating only the state value `v_pi(s)` is
insufficient for selecting actions during control, even if it is estimated
perfectly. Give two or three well-articulated statements.

### (b) [2 marks]

For a deterministic policy that always selects the same action in a state,
explain why first-visit Monte Carlo estimation may fail to reach an optimal
policy. Suggest one precise remedy.

### (c) [3.5 marks]

A chatbot has two states:

- `s0`: user engaged
- `s1`: user disengaged

It has three actions:

- `a1`: ask an open-ended question
- `a2`: recommend a resource
- `a3`: send a fun fact

Initial action values:

| `q_pi(s,a)` | `a1` | `a2` | `a3` |
|---|---:|---:|---:|
| `s0` | 1.0 | 0.5 | 0.0 |
| `s1` | 0.0 | 0.5 | 1.0 |

Initial soft policy:

| `pi(a|s)` | `a1` | `a2` | `a3` |
|---|---:|---:|---:|
| `s0` | 0.5 | 0.3 | 0.2 |
| `s1` | 0.2 | 0.5 | 0.3 |

Episode:

```text
(s0,a1,r=2,s0)
-> (s0,a3,r=0,s1)
-> (s1,a2,r=3,s1)
-> (s1,a2,r=-1,terminal)
```

Using `gamma=0.8`, compute discounted returns with first-visit Monte Carlo.
Produce the revised action-value and policy tables, highlight changes, and
show every computation.

## Model Answer

### (a)

`v_pi(s)` gives the expected return from a state after following the policy,
but it does not separately compare the available actions. In a model-free
problem, transition and reward models are unavailable, so `q_pi(s,a)` is
needed to select the action with the greatest expected return.

### (b)

A deterministic policy repeatedly samples only its selected action, leaving
alternative actions unvisited and their values unknown. It can therefore
remain stuck with a suboptimal action. Use an epsilon-soft policy, or exploring
starts, so every state-action pair continues to be sampled.

### (c)

#### Step 1: Compute returns backward

The reward sequence is:

```text
R1=2, R2=0, R3=3, R4=-1
```

For the first visit to `(s0,a1)` at time 0:

```text
G0 = R1 + gamma R2 + gamma^2 R3 + gamma^3 R4
   = 2 + 0.8(0) + 0.8^2(3) + 0.8^3(-1)
   = 2 + 0 + 1.92 - 0.512
   = 3.408
```

For the first visit to `(s0,a3)` at time 1:

```text
G1 = R2 + gamma R3 + gamma^2 R4
   = 0 + 0.8(3) + 0.8^2(-1)
   = 2.4 - 0.64
   = 1.76
```

For the first visit to `(s1,a2)` at time 2:

```text
G2 = R3 + gamma R4
   = 3 + 0.8(-1)
   = 2.2
```

The occurrence of `(s1,a2)` at time 3 is ignored because first-visit MC uses
only its first occurrence in this episode.

#### Step 2: Update action values

Treat the supplied values as arbitrary initialization with empty return lists.
Each first observed return is therefore the first sample average.

| `Q(s,a)` after episode | `a1` | `a2` | `a3` |
|---|---:|---:|---:|
| `s0` | **3.408** | 0.5 | **1.76** |
| `s1` | 0.0 | **2.2** | 1.0 |

Changes:

```text
Q(s0,a1): 1.0 -> 3.408
Q(s0,a3): 0.0 -> 1.76
Q(s1,a2): 0.5 -> 2.2
```

If the initial values already summarized earlier returns, their visit counts
would be required to calculate exact new sample averages. Those counts are not
provided in the paper.

#### Step 3: Improve the policy

The new greedy actions are:

```text
s0: a1, because 3.408 is the largest value
s1: a2, because 2.2 is the largest value
```

For three actions, an epsilon-greedy policy is

```text
pi(a|s) =
    1 - epsilon + epsilon/3, for the greedy action
    epsilon/3,             for each non-greedy action
```

Therefore, the general improved table is:

| State | `a1` | `a2` | `a3` |
|---|---:|---:|---:|
| `s0` | `1-epsilon+epsilon/3` | `epsilon/3` | `epsilon/3` |
| `s1` | `epsilon/3` | `1-epsilon+epsilon/3` | `epsilon/3` |

The question does not specify epsilon, so no unique numerical policy table
exists. If `epsilon=0.1` is assumed:

| `pi_new(a|s)` | `a1` | `a2` | `a3` |
|---|---:|---:|---:|
| `s0` | **0.9333** | **0.0333** | **0.0333** |
| `s1` | **0.0333** | **0.9333** | **0.0333** |

This remains exploratory because every action has non-zero probability.

---

# Question Classification

| Question | Main topics | Type | Key command verbs | Difficulty | Suggested time |
|---|---|---|---|---|---:|
| 1 | RL, associative MAB, MDP, value iteration | Conceptual + numerical | state, classify, calculate | Medium | 25 min |
| 2 | MDP formulation, rewards, episodes, discounting | Application + design | formulate, analyze, justify | Medium-hard | 30 min |
| 3 | Constant-step bandits, UCB, epsilon-greedy | Numerical + conceptual | estimate, illustrate, analyze | Medium | 25 min |
| 4 | Model-free control, first-visit MC control | Conceptual + numerical | explain, compute, update | Hard | 35 min |

# Coverage Against the Confirmed Syllabus

| Confirmed topic | Evidence in this sample |
|---|---|
| RL definition and distinction from supervised learning | Q1(a) |
| k-armed or associative bandits | Q1(b), Q3 |
| Incremental constant-step action values | Q3(a), Q3(b) |
| UCB | Q3(c) |
| Epsilon-greedy exploration | Q3(d) |
| Finite MDP formulation | Q1(b), Q2(a) |
| Rewards and returns | Q1(a), Q2(b), Q4(c) |
| Episodic tasks and discounting | Q2(c), Q2(d) |
| Value iteration | Q1(c) |
| MC action-value estimation | Q4(a), Q4(c) |
| On-policy first-visit MC control | Q4(b), Q4(c) |
| Policy evaluation and policy iteration | Not directly tested |
| Asynchronous DP, GPI, and DP efficiency | Not directly tested |
| Optimistic initialization and non-stationarity | Only indirectly related |

# Exam-Style Lessons From This Paper

1. The paper emphasizes applying standard algorithms to unfamiliar healthcare
   and platform scenarios rather than repeating definitions.
2. Small-mark questions impose strict word or sentence limits.
3. A complete answer must identify hidden state requirements, such as the
   four-reading streak needed to preserve the Markov property.
4. Numerical answers require formulas, intermediate values, action
   comparisons, and one-line interpretations.
5. This paper gives strong evidence for revising bandit updates, MDP
   formulation, value iteration, and first-visit MC control. It does not prove
   that the current exam will repeat these exact questions.
