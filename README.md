# DRL Mid-Semester Preparation

Visualization-first preparation material for the Deep Reinforcement Learning
mid-semester examination.

## Exam Scope

The preparation covers the topics listed in the course's mid-semester
announcement:

- Introduction to Reinforcement Learning
- Multi-Armed Bandits
- Markov Decision Process framework
- Dynamic Programming
- Monte Carlo prediction and action-value estimation
- On-policy first-visit MC control for epsilon-soft policies

Off-policy MC and Temporal-Difference learning are not in the revised
mid-semester syllabus.

## Repository Contents

- [`AGENTS.md`](AGENTS.md): durable instructions automatically used by new
  Codex project chats.
- [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md): learner profile, confirmed exam
  scope, teaching strategy, assets, and current state.
- [`STUDY_PROGRESS.md`](STUDY_PROGRESS.md): cross-chat mastery evidence,
  current focus, session log, and next actions.
- [`DRL_MIDSEM_2_DAY_PLAN.md`](DRL_MIDSEM_2_DAY_PLAN.md): detailed one-day
  timetable, formulas, worked-practice structure, mastery checks, and exam
  strategy.
- [`DRL_VISUAL_LAB.html`](DRL_VISUAL_LAB.html): dependency-free interactive
  visualizations for bandits, Bellman and Dynamic Programming updates,
  on-policy Monte Carlo control, and rapid recall.
- [`.agents/skills/drl-midsem-tutor/`](.agents/skills/drl-midsem-tutor/):
  reusable project skill for lessons, quizzes, sample-paper analysis, model
  answers, progress tracking, and Git maintenance.
- [`notes/`](notes/), [`practice/`](practice/), and
  [`sample-papers/`](sample-papers/): durable outputs created during tutoring.

## External Resources

- [Bansal AI DRL interactive lectures](https://learning.bansal-ai.in/): use the live panels for agent-environment loops, bandits, MDPs, dynamic programming, and Monte Carlo before solving numericals; skip TD panels for this mid-semester scope.
- [DRL Session 1 visual companion](https://learning.bansal-ai.in/drl-s1-intro/lecture.html): quick entry point for RL fundamentals, explore/exploit, and credit assignment; skip TD-specific update material.
- [BitsNotes Deep Reinforcement Learning](https://bitsnotes.com/subject/Deep%20Reinforcement%20Learning): use after visualization for lecture-wise written notes, study guides, and practice quiz revision.

## Starting A New Codex Chat

Open a new chat inside this repository and ask naturally, for example:

- `Teach me RL fundamentals from the beginning.`
- `Start the next topic from zero in this new chat.`
- `Quiz me on MDP and Bellman equations.`
- `Analyze the attached sample paper and update the plan.`

New project chats automatically receive `AGENTS.md`. They then read the shared
context and progress files and can invoke `$drl-midsem-tutor`. You can also
invoke it explicitly:

```text
Use $drl-midsem-tutor to start the next DRL topic from zero in this new chat.
```

## Using the Visual Lab

Open `DRL_VISUAL_LAB.html` in a browser. It works offline and requires no
installation.

For every experiment:

1. Predict what will happen.
2. Run one update slowly.
3. Explain the update aloud.
4. Write the formula from memory.
5. Run several updates and interpret the result.

## Study Method

Each topic follows the same sequence:

1. Understand the intuition through a real-world example.
2. See the process in a diagram or simulation.
3. Derive and label the formula.
4. Solve a numerical by hand.
5. Write an exam-ready answer.
6. Complete a closed-book mastery check.

Sample-paper analysis, model answers, mock examinations, and additional
visualizations will be added as preparation continues.

## GitHub Pages

This repository can now be published directly with GitHub Pages.

Files added for deployment:

- `index.html`: site landing page
- `.github/workflows/deploy-pages.yml`: GitHub Actions workflow that deploys
  the repository contents to Pages on every push to `main`

To finish setup in GitHub:

1. Open repository `Settings`.
2. Go to `Pages`.
3. Set the source to `GitHub Actions`.
4. Push `main` or run the workflow manually.

After deployment, the site entry point will be `index.html`, with the main
interactive study tool available at `DRL_VISUAL_LAB.html`.

## Course Material

Lecture recordings, instructor slides, and other supplied course files are
kept locally and intentionally excluded from this repository. This repository
contains the original preparation resources built from them.
