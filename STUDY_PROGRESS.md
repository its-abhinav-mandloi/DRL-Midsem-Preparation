# DRL Study Progress

Last updated: June 17, 2026

## Status Definitions

- **Not started:** no assessed teaching session
- **Learning:** explanation or guided practice is in progress
- **Practiced:** learner completed questions with some help
- **Mastered:** at least 80% closed-book recall plus an independently solved
  core numerical or scenario application
- **Needs review:** errors appeared after earlier successful practice

## Current Focus

- Sprint placement: emergency recovery block after the NLP exam on June 20,
  unless extra time opens earlier.
- Next lesson: k-armed Bandit foundations, action values, and exploration
- Textbook reading: Sutton and Barto Sections 2.1-2.3
- Next action: finish UCB versus epsilon-greedy comparison and exploration-diagnosis checks; revisit easy MDP checks on episodic/continuing tasks and discount factor.
- Exam date: June 21, 2026, 09:00 AM

## Topic Tracker

| Lesson | Topic | TB section | Difficulty | Status | Confidence | Evidence | Next action |
|---|---|---|---:|---:|---:|---|---|
| 1 | RL definition and applications | 1.1-1.4 | Easy | Mastered | 4/5 | Defined RL and policy; reconstructed the interaction loop; classified ordinary/associative Bandits and MDPs; independently formulated food-delivery and robot-navigation applications with reward signals | Brief recall during final revision |
| 2 | k-armed bandits, action values, testbed | 2.1-2.3 | Medium | Learning | 3/5 | Correctly classified ordinary/contextual Bandit versus MDP cases; solved several constant-step updates after one correction; explained that larger alpha reacts faster and constant step size is preferred for non-stationary rewards; solved a tied-greedy epsilon-greedy probability case independently; independently computed a three-action UCB selection | Mixed Bandit exit check after UCB comparison |
| 3 | Incremental and non-stationary bandits | 2.4-2.5 | Medium | Not started | 0/5 | None | Sample-average versus constant step size |
| 4 | Optimistic values and UCB | 2.6-2.7 | Medium | Learning | 2/5 | Independently computed three UCB scores at `t=20`, `c=1`, selected action A correctly, and showed correct rounding for all actions | Compare UCB with epsilon-greedy; then optimistic initial values check |
| 5 | Associative search | 2.9 | Easy | Mastered | 4/5 | Correctly classified ordinary Bandit, associative/contextual Bandit, and MDP cases in 6/6 closed-book scenario checks; explained that context is observed before action and action affects immediate reward but not future state/situation | Brief recall during final revision |
| 6 | Finite MDP interface, rewards, returns | 3.1-3.3 | Medium | Learning | 1/5 | Correctly classified simple robot-vacuum and stock-trading examples as episodic versus continuing based on terminal condition | Revisit episodic/continuing, then calculate simple discounted returns |
| 7 | Policies and value functions | 3.4-3.6 | Hard | Not started | 0/5 | None | Bellman expectation backup |
| 8 | Optimal values and approximation | 3.7-3.8 | Hard | Not started | 0/5 | None | Bellman optimality and scenario reasoning |
| 9 | Policy evaluation and improvement | 4.1-4.2 | Hard | Not started | 0/5 | None | Evaluation sweeps and greedy improvement |
| 10 | Policy and value iteration | 4.3-4.4 | Hard | Not started | 0/5 | None | Trace both algorithms |
| 11 | Asynchronous DP, GPI, efficiency | 4.5-4.7 | Medium | Not started | 0/5 | None | Compare update orders and efficiency |
| 12 | MC prediction | Ch. 5 | Medium | Not started | 0/5 | None | First-visit return calculations |
| 13 | MC action-value estimation | Ch. 5 | Medium | Not started | 0/5 | None | Estimate Q(s,a) from episodes |
| 14 | On-policy first-visit MC control | Ch. 5 | Hard | Not started | 0/5 | None | Epsilon-soft policy improvement |
| 15 | Five-question mock and repair | All | Hard | Not started | 0/5 | None | Timed 5-question mock |

## Excluded Topics

- Off-policy Monte Carlo and importance sampling
- Temporal-Difference learning and all TD control methods

## Exam Deliverables

| Deliverable | Status | Location |
|---|---|---|
| One-day rescue plan | Complete | `DRL_MIDSEM_2_DAY_PLAN.md` |
| Revised interactive visual lab | Complete | `DRL_VISUAL_LAB.html` |
| Topic notes | Not started | `notes/` |
| Formula and algorithm sheet | Not started | `notes/00-formula-sheet.md` |
| Topic quizzes | Not started | `practice/quizzes/` |
| Five-question mock | Not started | `practice/mocks/` |
| Error log | Not started | `practice/error-log.md` |

## Session Log

| Date | Session | Result | Evidence or artifact |
|---|---|---|---|
| 2026-06-13 | Planning and initial syllabus extraction | Complete | Initial plan and visual lab |
| 2026-06-13 | Cross-chat project setup | Complete | Context, tracker, and tutor skill |
| 2026-06-13 | Revised instructor syllabus alignment | Complete | TD/off-policy removed; exact scope and 5-question pattern recorded |
| 2026-06-15 | One-day rescue planning | Complete | Topic-separated timetable and per-chat exit checks |
| 2026-06-15 | RL foundations, first concept chunk | Learning | Recognized RL scenario and agent/action/reward; needed correction on next-state source, evaluative feedback, and same-state action comparison |
| 2026-06-15 | Bandit versus MDP classification | Learning | Correctly classified ordinary Bandit and action-dependent MDP; initially misclassified a contextual advertisement problem, then applied the future-state rule correctly |
| 2026-06-15 | RL foundations closed-book recall | Practiced | Reconstructed the interaction loop and defined RL and policy; needed one correction from `R_t` to `R_(t+1)` and refinement of policy as a state-dependent action rule |
| 2026-06-15 | RL applications check | Practiced | Correctly identified food-delivery components; named the human user rather than the learning AI as the agent in game playing |
| 2026-06-16 | RL foundations mastery check | Mastered | Independently formulated robot navigation and explained that it is an MDP because actions affect future states and results |
| 2026-06-16 | Four-subject rescue sprint implemented | Planning only | DRL positioned as June 20 emergency block; no mastery statuses changed |
| 2026-06-16 | Bandit classification and constant-step update | Learning | Correctly classified ordinary/contextual Bandit and MDP cases; computed constant-step updates including `0 -> 3.5`, `2 -> 4`, and `4 -> 5.5`; initially added reward directly for one update before correcting the error |
| 2026-06-16 | MDP episodic versus continuing check | Learning | Correctly identified a robot-vacuum task as episodic and a stock-trading bot as continuing using presence or absence of a terminal condition |
| 2026-06-16 | Epsilon-greedy probability intro | Learning | Correctly computed non-greedy probability and a unique-greedy case; initially gave only the exploration probability for the greedy action and needs more practice splitting exploitation among tied greedy actions |
| 2026-06-17 | Associative search mini-lesson | Mastered | Correctly classified 6/6 ordinary Bandit, associative/contextual Bandit, and MDP scenarios with future-state-dependence reasoning |
| 2026-06-17 | Epsilon-greedy tie-probability repair | Practiced | Independently computed a 5-action, 3-way greedy tie with epsilon=0.1: non-greedy actions 0.02 each and tied greedy actions 0.32 each |
| 2026-06-17 | UCB numerical practice | Practiced | Independently computed UCB scores for three actions using `ln(20)=2.996`: A=8.5473, B=8.4993, C=7.7308; selected A correctly |
| 2026-06-17 | Instructor syllabus restatement and plan tightening | Complete | Plan and practice wording aligned to 5 questions of about 6% each; MC capped at on-policy first-visit control for epsilon-soft policies; no mastery statuses changed |

## Mistakes To Revisit

- Initially treated the overall task "deliver food" as an action; an action must
  be a specific decision such as accept, reject, recharge, or choose a route.
- Confused who produces the next state: the agent chooses `A_t`, while the
  environment returns `R_(t+1)` and `S_(t+1)`.
- When comparing actions in the same state, introduced different battery
  states instead of comparing the supplied action values directly.
- Needs a sharper distinction between reward as evaluative feedback and a
  labelled correct action.
- Initially treated context alone as sufficient for an MDP; the action must
  affect the future state or future decision situation.
- Wrote the post-action reward as `R_t`; in the standard interaction loop,
  action `A_t` is followed by reward `R_(t+1)` and state `S_(t+1)`.
- In game-playing RL, identified the human user as the agent; normally the
  learning game-playing AI is the agent.
- In one constant-step update, initially tried to combine the old estimate and
  reward directly; remember to update by the gap/error `R - Q_old`, not by
  adding the reward itself.
- In epsilon-greedy action selection, initially counted only the random
  exploration share for a greedy action; remember that greedy actions can be
  selected through both exploitation and exploration, and tied greedy actions
  split the exploitation share.

## Update Rules

1. Change only topics actually assessed.
2. Record scores or independent solutions as evidence.
3. Add misconceptions to **Mistakes To Revisit**.
4. Set one concrete next action.
5. Append a dated session-log row.
6. After completing any topic, question, quiz, mock, or sample-paper subpart,
   update the matching row in `practice/topic-wise-question-table.md` with
   status, date, and brief evidence or next action.
7. Do not mark **Mastered** based on reading, viewing, or agreement alone.
