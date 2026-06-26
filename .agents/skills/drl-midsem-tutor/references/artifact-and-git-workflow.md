# Artifact And Git Workflow

## Directory Layout

Use:

```text
notes/
  00-formula-sheet.md
  01-rl-fundamentals.md
  02-bandits.md
  03-finite-mdp.md
  04-dynamic-programming.md
  05-monte-carlo.md

practice/
  quizzes/
  numericals/
  mocks/
  error-log.md

sample-papers/
  source/       # local-only, ignored by Git
  analysis/     # original derived analysis, tracked
```

Create files only when they contain useful content. Do not create empty topic
notes merely to fill the tree.

## Note Quality

Every topic note should contain:

- objectives
- intuition
- practical example
- diagram
- notation table
- formula derivation
- worked numerical
- exam-ready answer
- common mistakes
- mastery questions

Reuse explanations from the chat only after correcting and organizing them.

## Progress Updates

After an assessed lesson:

1. Update status and confidence.
2. Record evidence such as `4/5 recall; UCB numerical independent`.
3. Record misconceptions in the mistake section.
4. Add one concrete next action.
5. Append a dated session-log row.
6. Update the matching row or rows in `practice/topic-wise-question-table.md`
   with `Status`, `Last assessed`, and `Evidence / next action`.

Do not change progress for merely generating notes or solutions.

## Git Safety

Before a commit:

1. Run `git status -sb`.
2. Inspect the relevant diff.
3. Stage only files created or intentionally updated for the session.
4. Run `git diff --cached --check`.
5. Commit with a concise message such as:
   - `Add RL fundamentals lesson and quiz`
   - `Analyze sample mid-semester paper`
   - `Record MDP mastery progress`
6. Push `main` when the remote is not ahead and the update is safe.

Never:

- force-push
- commit source recordings or instructor decks
- commit source sample papers without explicit permission
- commit credentials or personal data
- overwrite unrelated changes from another chat

If another chat has changed the same file, read and integrate its work rather
than reverting it.
