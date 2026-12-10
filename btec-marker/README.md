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
- **Comments in Word** (published version): when the learner's work is a Word (.docx) file, download it back with the
  guidance added as Word comments: an overall comment at the top and one comment per question, attached to the
  learner's answer. Comments use your edited mark-book text where you've changed it, and never contain the answers
  (those stay on screen for the assessor only). Batch upload can download every marked file as one .zip. The original
  file is kept only while the page is open; after a reload, choose it again in the "Comments in Word" section.
- **Criteria comments in the overall feedback**: accepting Claude's suggestions fills the Overall feedback box with the
  overall comment followed by a "Criteria feedback" section (each criterion's outcome and comment), ready to paste into
  the assessment record. "Update criteria comments" rebuilds that section after you edit criterion comments, and
  "Copy overall feedback" copies the whole box.
- **Missing Merit and Distinction criteria**: an M or D criterion with no evidence submitted is marked Missing (a solid
  red cell). It can't be achieved, including on a resubmission or retake: the app won't change it to Achieved, and
  re-marking keeps it Missing. Claude only suggests Missing for M or D criteria with no attempt at all, and gives no
  hints for them. Pass criteria are never Missing (they stay Not yet, so they can be resubmitted).
- **Override Claude's question results**: each question in Claude's review has a "Your mark" row (Correct / Partly /
  Incorrect / Missing). Changing it overrides Claude's verdict everywhere (mark book, record, Word comments). If you
  haven't edited the comment, it switches to fit: marking a question Correct keeps only what's good. Your own wording is
  never replaced. Then check the criteria that question feeds.
- **Override single points within a question**: each statement Claude checked has its own Correct / Partly / Incorrect
  buttons, and each "to improve" point can be removed (and put back). Only that point changes: the question's comment
  drops it, and the question's result updates (e.g. once nothing is left to fix it becomes Correct). Changes are saved
  with the review and flow into the mark book (unless you've written your own comment), the record and Word comments.
  The overall feedback and action to improve are not rewritten, so check them by hand.
- **Exports**: CSV of the grid per assignment, and a full JSON backup / restore.

## Using it

Open `index.html` in any browser. Data is saved in that browser (localStorage), so download a backup regularly.

## Marking from a folder on your computer

1. Open `index.html` in **Google Chrome or Microsoft Edge** (double-click it, or drag it into the browser).
2. **Settings → Claude on this computer:** paste a Claude API key from the Claude Console (console.anthropic.com →
   API keys) and tap *Test the connection*. API use is billed separately from a Claude subscription. The key stays in
   this browser only and is never in backups. Learners' work is sent to Anthropic for marking, so follow your
   college's policy on sharing learner work.
3. **Choose the working folder** (Settings, or an assignment's *Batch upload* tab). Pick this `btec-marker` folder,
   or any other. The app uses (and creates if needed) two folders inside it:
   - `To mark` – copy learners' Word (.docx) files in here;
   - `Completed` – marked copies are saved here as `<file name> - marked.docx`.
4. Open the assignment, go to **Batch upload**, choose the group, and tap **Mark N new files**.
5. Open each learner (*Check*). Go through Claude's review: keep the points you agree with, tap **Disagree** on any
   you don't (or change the result buttons), check the mark book comments and feedback, then tap
   **I agree with these comments – approve**.
6. Tap **Save marked copy to Completed** (or **Save approved to Completed** on the Batch upload tab for everyone
   approved). Nothing is added to a Word file until you approve it. Re-marking a learner clears the approval.

The browser remembers the folder; after a restart it may ask you to *Allow access* again. The contents of `To mark`
and `Completed` are git-ignored, so learners' work is never committed.

`app.html` is the same app without the HTML wrapper; it is the source used for the published claude.ai version,
where marks are saved privately to your Claude account instead.

Check the grading rules against your unit specification and centre assessment policy.
