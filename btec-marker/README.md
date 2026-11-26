# BTEC Marker

A single-page app for marking Level 3 BTEC National assignments (marked to the Level 3 standard, feedback in UK English) against Pass, Merit and Distinction criteria.

- **Groups**: reusable class lists (paste names from the register).
- **Assignments**: unit, title, dates, assessor and criteria (A.P1, B.M2, AB.D1 …). Paste criteria in bulk.
- **Marking grid**: tap a cell to cycle Achieved ✓ / Not yet ✗ / Not assessed. Grades are worked out per learning aim:
  Pass = all P achieved, Merit = all P + M, Distinction = all P + M + D, otherwise R (Referred). Retakes are capped at Pass.
- **Learner feedback**: per-criterion comments, comment bank, overall feedback and action to improve, then
  download an assessment record (.html, printable) or copy the feedback text.
- **Import from a brief** (published version): upload the brief (PDF, Word, text or photos) and Claude fills in the unit,
  title and criteria for you to check. The brief is kept for marking.
- **Mark with Claude** (published version): upload a learner's work. Claude re-works calculations and checks every answer
  against the brief, criteria and your marking guidance, then suggests an outcome per criterion with what's good, what's
  wrong and what it should say, plus answer checks, overall feedback and authenticity flags. Nothing is applied until you
  accept it; the assessor makes the decision.
- **Question-by-question marking**: each assignment can hold its questions (imported from the brief or typed in), each
  linked to the criteria it evidences, with an optional expected answer. Claude marks every question (correct / partly /
  incorrect / missing) with checks of each statement or calculation, then decides each criterion from its linked questions
  and explains the basis. Question results can also be set by hand and appear on records, feedback text and CSV.
- **Batch upload** (published version): upload one file per learner, choose an existing group or name a new one, and
  Claude finds each learner's name (in the work or the file name), matches or adds them to the group, and marks each
  file in turn. Results can be accepted for the whole batch or checked learner by learner.
- **Exports**: CSV of the grid per assignment, and a full JSON backup / restore.

## Using it

Open `index.html` in any browser. Data is saved in that browser (localStorage), so download a backup regularly.

`app.html` is the same app without the HTML wrapper; it is the source used for the published claude.ai version,
where marks are saved privately to your Claude account instead.

Check the grading rules against your unit specification and centre assessment policy.
