# DRL Study Progress

Last updated: June 15, 2026

## Status Definitions

- **Not started:** no assessed teaching session
- **Learning:** explanation or guided practice is in progress
- **Practiced:** learner completed questions with some help
- **Mastered:** at least 80% closed-book recall plus an independently solved
  core numerical or scenario application
- **Needs review:** errors appeared after earlier successful practice

## Current Focus

- Current lesson: RL definition, characteristics, and applications
- Textbook reading: Sutton and Barto Sections 1.1-1.4
- Next action: distinguish ordinary Bandit, associative Bandit, and MDP, then
  complete a closed-book RL foundations check
- Exam date: June 21, 2026, 09:00 AM

## Topic Tracker

| Lesson | Topic | TB section | Difficulty | Status | Confidence | Evidence | Next action |
|---|---|---|---:|---:|---:|---|---|
| 1 | RL definition and applications | 1.1-1.4 | Easy | Learning | 2/5 | Identified RL components and distinguished RL from labelled supervised learning with guidance; explained immediate versus long-term reward | Classify Bandit/associative Bandit/MDP and reconstruct the interaction loop closed-book |
| 2 | k-armed bandits, action values, testbed | 2.1-2.3 | Medium | Not started | 0/5 | None | Action-value and testbed numericals |
| 3 | Incremental and non-stationary bandits | 2.4-2.5 | Medium | Not started | 0/5 | None | Sample-average versus constant step size |
| 4 | Optimistic values and UCB | 2.6-2.7 | Medium | Not started | 0/5 | None | UCB calculation and comparison |
| 5 | Associative search | 2.9 | Easy | Not started | 0/5 | None | Contextual scenario classification |
| 6 | Finite MDP interface, rewards, returns | 3.1-3.3 | Medium | Not started | 0/5 | None | Formulate an MDP and calculate returns |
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

## Mistakes To Revisit

- Initially treated the overall task "deliver food" as an action; an action must
  be a specific decision such as accept, reject, recharge, or choose a route.
- Confused who produces the next state: the agent chooses `A_t`, while the
  environment returns `R_(t+1)` and `S_(t+1)`.
- When comparing actions in the same state, introduced different battery
  states instead of comparing the supplied action values directly.
- Needs a sharper distinction between reward as evaluative feedback and a
  labelled correct action.

## Update Rules

1. Change only topics actually assessed.
2. Record scores or independent solutions as evidence.
3. Add misconceptions to **Mistakes To Revisit**.
4. Set one concrete next action.
5. Append a dated session-log row.
6. Do not mark **Mastered** based on reading, viewing, or agreement alone.
