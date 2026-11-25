# BTEC Marker

A single-page app for marking BTEC assignments against Pass, Merit and Distinction criteria.

- **Groups**: reusable class lists (paste names from the register).
- **Assignments**: unit, title, dates, assessor and criteria (A.P1, B.M2, AB.D1 …). Paste criteria in bulk.
- **Marking grid**: tap a cell to cycle Achieved ✓ / Not yet ✗ / Not assessed. Grades are worked out per learning aim:
  Pass = all P achieved, Merit = all P + M, Distinction = all P + M + D. Retakes are capped at Pass.
- **Learner feedback**: per-criterion comments, comment bank, overall feedback and action to improve, then
  download an assessment record (.html, printable) or copy the feedback text.
- **Exports**: CSV of the grid per assignment, and a full JSON backup / restore.

## Using it

Open `index.html` in any browser. Data is saved in that browser (localStorage), so download a backup regularly.

`app.html` is the same app without the HTML wrapper; it is the source used for the published claude.ai version,
where marks are saved privately to your Claude account instead.

Check the grading rules against your unit specification and centre assessment policy.
