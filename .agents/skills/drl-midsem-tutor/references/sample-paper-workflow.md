# Sample-Paper Workflow

## Intake

1. Identify every newly attached paper or slide deck.
2. Record the source name, date if known, total marks, question count, and
   instructions.
3. Keep the original under `sample-papers/source/` or its existing local
   location.
4. Do not commit or publish the source file by default.
5. Extract text and inspect visual pages when diagrams, equations, or tables
   matter.

## Question Classification

For every question and sub-part, record:

- question number
- marks
- topic and subtopic
- theory, derivation, numerical, comparison, algorithm, or application
- command verb: define, explain, derive, calculate, compare, justify
- difficulty
- required formula or algorithm
- likely time required

Create a coverage matrix against the confirmed syllabus.

## Solve And Verify

1. Solve each question independently.
2. Show formulas and intermediate calculations.
3. Verify arithmetic and assumptions.
4. Match answer length to marks.
5. For ambiguous questions, state the interpretation used.
6. Use professor-provided notation when it differs from generic notation.

## Produce Derived Artifacts

Create:

- `sample-papers/analysis/YYYY-MM-DD-paper-name.md`
- model answers organized by question
- topic-frequency and marks table
- list of repeated question patterns
- list of learner knowledge gaps
- recommended changes to study priority

Do not claim that a future question is certain. Label likely questions as
evidence-based predictions.

## Update Shared State

After analysis:

- Update `PROJECT_CONTEXT.md` if the confirmed scope, date, or marks pattern
  changes.
- Update `STUDY_PROGRESS.md` only for work the learner actually completed.
- Add newly discovered weak or high-weight topics to the next actions.
- Preserve the original teaching sequence unless the paper provides a clear
  reason to reorder it.

## Build A Predicted Mock

Mirror the observed:

- number of questions and sub-parts
- marks distribution
- balance of theory and numericals
- wording style
- topic frequency
- difficulty

Do not copy an entire copyrighted paper. Create new questions that test the
same concepts and structures.
