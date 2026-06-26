# DRL Topic-Wise Question Table

Purpose: one revision view of the current preparation question pool.

Difficulty tags:

- **Easy:** definition, direct classification, or short conceptual answer.
- **Medium:** one formula, comparison, or small scenario application.
- **Hard:** multi-step numerical, algorithm trace, or concept integration.
- **Very Hard:** full exam-style integrated problem with modelling choices.

Type tags:

- **Theory:** explanation, definition, comparison, classification, or justification.
- **Practical/Sum:** numerical calculation, algorithm trace, table update, or formula substitution.
- **Mixed:** both theory and practical/sum work are required.

Estimated mid-sem likelihood:

- **Very High:** directly matches the confirmed syllabus and repeated paper/mock pattern.
- **High:** important core syllabus item likely to appear in some form.
- **Medium:** useful supporting concept, but less likely as a full standalone question.
- **Low:** secondary detail or narrow prompt.
- **Very Low:** outside the confirmed core scope unless instructors update the scope.

Likelihood is an evidence-based revision priority, not a guarantee or confirmed prediction.

Tracking columns:

- **Status:** `Not started`, `Learning`, `Practiced`, `Mastered`, or `Needs review`.
- **Last assessed:** date of the latest assessed attempt, not passive reading.
- **Evidence / next action:** short proof of performance or the next repair step.

Sources:

- `LP`: lecture prompt bank from `practice/sample_questions_topic_wise.md`
- `MM`: sprint mini-mock from `practice/mocks/sprint-mini-mock-01.md`
- `PP`: previous paper from `sample-papers/analysis/sample-paper.md` and the PDF in `sample-papers/source/`

Counts in this table:

| Source | Counted rows |
|---|---:|
| Lecture prompt bank | 30 |
| Sprint mini-mock | 5 |
| Previous paper subparts | 16 |
| **Total answerable rows** | **51** |

The previous paper originally has 4 main questions, but it is split here into
16 answerable subparts for topic-wise preparation.

---

## Introduction To RL And Problem Classification

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| PP-Q1(a) | Explain why RL fits the wristband setting instead of supervised learning; distinguish immediate reward from long-term value. | RL definition, evaluative feedback, long-term value | Easy | Theory | High | Not started | - | - |
| MM-Q1 | Food-delivery app: define agent, environment, state, action, reward, and policy; classify Bandit/MDP cases; distinguish reward and value. | RL components, Bandit vs MDP, reward vs value | Medium | Mixed | Very High | Learning | 2026-06-16 | Classification parts practiced with help; complete full answer including components and reward-vs-value. |
| PP-Q1(b-i) | Classify the wristband case where the activity pattern is independent of the selected mode. | Associative/contextual Bandit classification | Medium | Theory | High | Practiced | 2026-06-16 | Correctly classified contextual Bandit using no future-state dependence; revisit once without hints. |
| PP-Q1(b-ii) | Reclassify after Mode C raises battery temperature and affects future rewards. | MDP classification through future-state dependence | Medium | Theory | High | Practiced | 2026-06-16 | Correctly classified MDP using action effect on future rewards/states; revisit once in mixed scenario form. |

## Multi-Armed Bandits: Foundations And Action Values

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| LP-MAB-01 | What action should the agent take now? | Action choice from estimates | Easy | Theory | Medium | Not started | - | - |
| LP-MAB-02 | Should the agent exploit current knowledge and select the highest current estimate? | Exploitation | Easy | Theory | High | Not started | - | - |
| LP-MAB-03 | Should the agent explore actions that it has not tried enough? | Exploration | Easy | Theory | High | Not started | - | - |
| LP-MAB-04 | When do you know your estimates are good enough? | Estimation confidence | Medium | Theory | Medium | Not started | - | - |
| LP-MAB-05 | How do we define the best action in a multi-armed bandit problem? | True action value and greedy action | Easy | Theory | High | Not started | - | - |
| LP-MAB-06 | How do we maintain the estimate of expected rewards for each action? | Action-value estimation | Medium | Theory | High | Not started | - | - |
| LP-MAB-07 | How do we use the estimate in selecting the right action? | Greedy/epsilon-greedy selection | Medium | Theory | High | Not started | - | - |
| LP-MAB-08 | In epsilon-greedy action selection with two actions and `epsilon=0.5`, find the probability that the greedy action is selected. | Epsilon-greedy probability | Medium | Practical/Sum | Very High | Not started | - | - |
| LP-MAB-09 | What happens if reward variance is larger, say `10` instead of `1`? | Noisy rewards and estimate reliability | Medium | Theory | Medium | Not started | - | - |
| LP-MAB-10 | What if the bandit task is non-stationary? | Non-stationary Bandits | Medium | Theory | High | Not started | - | - |
| LP-MAB-11 | Explain how optimistic initial values can fail to explore adequately in a non-stationary scenario. | Optimistic initial values | Hard | Theory | Medium | Not started | - | - |
| LP-MAB-12 | How do we extend the solution for a non-associative task to an associative task? | Associative search | Medium | Theory | High | Mastered | 2026-06-17 | Correctly classified 6/6 ordinary Bandit, associative/contextual Bandit, and MDP scenarios; final revision only. |
| LP-MABX-01 | How do we define the best levers or actions? | Action values | Easy | Theory | High | Not started | - | - |
| LP-MABX-02 | How do we maintain the estimate of expected rewards for each action? | Sample average/action-value estimates | Medium | Theory | High | Not started | - | - |
| LP-MABX-03 | How do we use the estimate in selecting the right action? | Action selection | Medium | Theory | High | Not started | - | - |
| LP-MABX-04 | What if the reward distribution changes over time? | Non-stationarity | Medium | Theory | High | Not started | - | - |
| LP-MABX-05 | What are the tradeoffs between constant and variable step-size updates? | Step-size comparison | Medium | Theory | High | Not started | - | - |
| MM-Q2 | Calculate epsilon-greedy probabilities, sample-average updates, constant-step update, and when constant step size is preferred. | Bandit updates and epsilon-greedy | Medium | Practical/Sum | Very High | Learning | 2026-06-17 | Solved unique-greedy and non-greedy epsilon probabilities after correction; independently solved one 5-action, 3-way tied-greedy case. Next: UCB numerical and mixed Bandit exit check. |
| PP-Q3(a) | Use exponential recency-weighted updates with `alpha=0.5` to revise all intervention values and identify the best action. | Constant-step action-value updates | Medium | Practical/Sum | Very High | Learning | 2026-06-16 | Solved basic constant-step updates after one correction; complete full 8-tuple intervention table. |
| PP-Q3(b) | Explain the significance of `alpha`; explain what happens at `alpha=1`. | Step-size interpretation | Medium | Theory | High | Learning | 2026-06-16 | Understood alpha=1 and larger alpha reacting faster; answer the 30-word version independently. |

## UCB And Exploration Diagnostics

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| LP-UCB-01 | What are problems whose solutions are modelled as multi-armed Bandits? | Bandit applications | Easy | Theory | Medium | Not started | - | - |
| LP-UCB-02 | How do we balance exploration and exploitation using UCB? | UCB intuition and formula | Medium | Mixed | High | Learning | 2026-06-17 | UCB formula introduced and numerical bonus computed correctly; next answer comparison with epsilon-greedy in words. |
| LP-UCB-03 | On which time steps did a change definitely occur, and on which time steps could it possibly have occurred? | Definite vs possible exploration | Hard | Theory | High | Not started | - | - |
| LP-UCB-04 | Given `Q_n` and the `n`th reward `R_n`, compute the new average reward estimate incrementally. | Incremental update | Medium | Practical/Sum | High | Not started | - | - |
| LP-UCB-05 | Compare constant step size and variable step size. | Step-size comparison | Medium | Theory | High | Not started | - | - |
| MM-Q3 | Compute UCB scores for three actions, select the action, and compare UCB with epsilon-greedy. | UCB numerical and comparison | Hard | Practical/Sum | Very High | Learning | 2026-06-17 | Independently computed three UCB scores at `t=20`, `c=1` and selected A; still needs UCB versus epsilon-greedy comparison. |
| PP-Q3(c) | Explain the significance of the confidence level in UCB selection using the pharma platform case. | UCB confidence bonus | Medium | Theory | High | Not started | - | - |
| PP-Q3(d-i) | Using the first five pharma time steps, identify where epsilon exploration definitely occurred. | Exploration diagnosis | Hard | Theory | Very High | Not started | - | - |
| PP-Q3(d-ii) | Using the first five pharma time steps, identify where epsilon exploration could possibly have occurred. | Possible exploration reasoning | Hard | Theory | Very High | Not started | - | - |

## Finite MDPs: Modelling, Rewards, Returns, Policies

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| PP-Q2(a) | Formulate the ICU ventilator problem as an MDP and diagram the model dynamics. | MDP components, Markov state design, transition model | Very Hard | Mixed | Very High | Not started | - | - |
| PP-Q2(b) | Compare reward designs A and B for patient safety in exactly two statements. | Reward design and safety behaviour | Medium | Theory | High | Not started | - | - |
| PP-Q2(c) | Decide whether the ICU task is episodic or continuing in at most 30 words. | Episodic vs continuing task | Easy | Theory | Medium | Practiced | 2026-06-16 | Correctly used terminal condition to identify episodic vs continuing tasks; answer ICU prompt under 30 words. |
| PP-Q2(d) | Explain the impact of `gamma=0.01` on patient stability in at most 30 words. | Discount factor and long-term stability | Medium | Theory | High | Learning | - | Gamma=0.01 myopic behavior explained only; ask one short gamma-effect question before marking practiced. |
| PP-Q4(a) | Explain why `v_pi(s)` alone is insufficient for model-free control, even if estimated perfectly. | State values vs action values in control | Hard | Theory | High | Not started | - | - |

## Dynamic Programming And Value Iteration

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| PP-Q1(c) | Perform one synchronous value-iteration sweep for the wristband MDP with `gamma=0.1`. | Bellman optimality backup, value iteration | Hard | Practical/Sum | Very High | Not started | - | - |
| MM-Q4 | Write the value-iteration update, compute `V_1(S1)` and `V_1(S2)`, give greedy actions, and explain synchronous update. | Value iteration numerical | Hard | Practical/Sum | Very High | Not started | - | - |

## Monte Carlo Prediction And Control

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| LP-MC-01 | What is meant by Monte Carlo in reinforcement learning? | MC definition | Easy | Theory | High | Not started | - | - |
| LP-MC-02 | How did we solve multi-armed Bandit problems, and how does that idea connect to Monte Carlo methods? | Bandit-to-MC connection | Medium | Theory | Medium | Not started | - | - |
| LP-MC-03 | Can averaging returns over experience be used for multi-state problems as well? | MC prediction intuition | Medium | Theory | Medium | Not started | - | - |
| LP-MC-04 | What is good about direct evaluation? | Direct evaluation advantage | Easy | Theory | Medium | Not started | - | - |
| LP-MC-05 | What is bad about direct evaluation? | Direct evaluation limitation | Medium | Theory | Medium | Not started | - | - |
| LP-MC-06 | If two states transition to the same next state with the same probability, how can their values still be different? | Return dependence and rewards | Hard | Theory | Medium | Not started | - | - |
| LP-MC-07 | What about exploration in Monte Carlo methods? | Epsilon-soft on-policy exploration | Medium | Theory | High | Not started | - | - |
| MM-Q5 | Estimate `V(S)`, estimate `Q(S,A)` and `Q(S,B)`, choose greedy action, compare prediction/control, and explain epsilon-soft exploration for MC control. | MC prediction and action-value control | Hard | Mixed | Very High | Not started | - | - |
| PP-Q4(b) | Explain why deterministic first-visit MC control may fail to reach an optimal policy and give epsilon-soft exploration as the remedy. | MC exploration problem | Hard | Theory | High | Not started | - | - |
| PP-Q4(c) | Compute discounted first-visit MC returns for a chatbot episode, revise the action-value table, and update the epsilon-soft policy table. | On-policy first-visit MC control | Very Hard | Practical/Sum | Very High | Not started | - | - |

## Secondary Or Out-Of-Core Question

| ID | Question or task | Focus | Difficulty | Type | Estimated mid-sem likelihood | Status | Last assessed | Evidence / next action |
|---|---|---|---|---|---|---|---|---|
| LP-TS-01 | What is the Bayesian approach behind Thompson Sampling? | Thompson Sampling, currently outside confirmed core scope | Very Hard | Theory | Very Low | Not started | - | - |

---

## Fast Revision Priority

| Priority | Rows | Why |
|---|---|---|
| 1 | PP-Q1(c), MM-Q4 | Value iteration is marks-heavy and currently appears directly in the previous paper and mini-mock. |
| 2 | MM-Q2, PP-Q3(a), MM-Q3, PP-Q3(d-i), PP-Q3(d-ii) | Bandit numericals and exploration diagnosis are high-yield and easy to test. |
| 3 | PP-Q2(a), PP-Q2(b), MM-Q1 | MDP formulation and reward design require clear wording under exam constraints. |
| 4 | PP-Q4(b), PP-Q4(c), MM-Q5 | MC control is late-syllabus and easy to lose marks on without table practice. |
| 5 | LP-TS-01 | Keep secondary unless the instructor explicitly brings Thompson Sampling back into scope. |
