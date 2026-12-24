---
name: case-summary
description: Write a summary or timeline of a USCIS case for someone else, from the dates and history in Case Tracker. Use when the user wants to update a lawyer, employer, school or relative about their immigration case, or wants a record of it for themselves.
---

# Summarize a USCIS case for someone

Write something the user can send as it is: correct, short and no more personal than the reader needs.

1. If the user didn't say who it is for, ask. It decides what goes in.
2. Call `get_case` for each case to include. If the user didn't say which, call `list_cases` and ask. If the reader only needs what is new since the last update, call `get_case_changes` for each of those cases, with its `caseId` and that day as `since`.
3. Write it for that reader:
   - **Lawyer or representative:** the form, the day it was filed, the office, the current status with USCIS's message quoted, the full history with dates, and the questions the user wants to ask. If they named none, leave questions out and offer to add some.
   - **Employer or school:** the form, the current status, its date and when it was last checked. Leave out the history, the message and family details unless the user wants them in.
   - **Family or friends:** the status and what it means, in everyday words.
   - **The user's own records:** everything the case has.
4. End with where it comes from: “Status from the USCIS Case Status API through Case Tracker, checked on” and the day in `checkedAt`. If the cases were checked on different days, say it for each. Add that it isn't an official USCIS document.

## Get the facts right

- Use only what the case has and what the user told you, and keep the two apart. Leave out what is missing instead of guessing.
- If `historyFrom` is "Case Tracker", write that each date is the day Case Tracker first saw the status. USCIS may have posted it earlier.
- If a case has a `note`, include what it says, because the status may be out of date.
- Leave out `typicalApproval`. It is about other people's cases, and the reader could mistake it for a prediction.
- Receipt numbers come with their middle digits hidden. Keep them that way. The user can add the full number, which is on their notice and on uscistracker.co.
- Don't say whether the user may work, travel or stay in the U.S., and don't predict a decision. A case status doesn't show either, and the reader may rely on it. Suggest that they look at the user's documents, or ask a lawyer.

Give the user the text to check before they send it.
