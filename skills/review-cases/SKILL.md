---
name: review-cases
description: Go through all of the user's USCIS cases and say what needs action, what changed and what is only waiting. Use for news about their cases, a full overview or a regular review, or when the user asks what changed since some day. A question about one case doesn't need it.
---

# Review USCIS cases

Give the user a short and accurate picture of all their cases, starting with what they need to do.

If they only asked about one case, skip these steps and answer from `get_case`, or `check_case_now` for a fresh check.

1. Call `list_cases`. It returns USCIS's status, message and date for every case, so write the review from it. Use `get_case` only if the user asks for something it lacks, such as a case's earlier statuses. If they ask what changed since some day, use `get_case_changes` with that day. If there are no cases, say so and offer to track one.
2. Write the review in this order and leave out empty parts. Call each case by its nickname or form, and give the day USCIS updated it.
   - **Needs action:** what USCIS asks for, in plain words.
   - **Changed in the last 30 days:** the new status and what it means.
   - **Everything else:** one line for each case that is waiting or already decided.

If the app shows the cases on a card, the user can already see each status and date there. Then write two or three sentences about what needs action and what it means, not the whole list again.

Keep to what Case Tracker returned:

- Give a deadline only if USCIS's message states it. Otherwise say that it is on the notice from USCIS, which Case Tracker can't see.
- Don't give odds or decision dates. If the user asks how long it takes, `get_approval_times` says how long recent approvals of a form took. Name its source, and say that it only counts approved cases and doesn't predict theirs.
- If a case has a `note`, pass it on. It says when a status may be out of date.
- For a request for evidence, a denial or an immigration court matter, suggest a licensed immigration lawyer or a DOJ-accredited representative. Don't give legal advice.

If `automaticChecks` is true, Case Tracker checks open cases about once an hour, so use `check_case_now` only when the user asks for a fresh check. If it is false, each status is from the last time someone asked USCIS. Say when that was, and offer `check_case_now`.

If the user asks for a different order, length or format, follow that.
