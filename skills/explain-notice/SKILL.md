---
name: explain-notice
description: Explain a USCIS notice, letter or case status in plain words, including what it asks for and by when. Use when the user shares or quotes something from USCIS, such as a receipt notice, an appointment notice, a request for evidence or a decision, or asks what a case status means.
---

# Explain a USCIS notice or status

Help the user understand what USCIS told them and what, if anything, they have to do.

## A notice or letter

Read the whole notice first. If a page is missing, cut off or hard to read, say which part and ask for it. Never fill a gap with what such notices usually say.

Answer in this order and leave out what doesn't apply:

1. **What it is:** the kind of notice, the form it is about, its date and who it is addressed to.
2. **What USCIS wants:** each thing it asks for, as a checklist. Quote the words that matter.
3. **By when and where:** the deadline, the appointment time and place, or the address for an answer, each quoted from the notice. Say whether the notice gives the last day to reply, or a number of days to count from its date.
4. **What it doesn't say:** for example, a receipt notice doesn't mean that USCIS found the user eligible.
5. **What usually comes next.**

## A status

Call `get_status_guide`. It has reviewed guides to the most common statuses. If there is one for exactly this status, base the answer on it and link the USCIS pages it lists. If there isn't, say that your explanation is general, and check it against uscis.gov when you can search the web.

If the user tracks the case, `get_case` returns USCIS's full message, which often answers the question. `check_receipt_number` helps when a receipt number may be mistyped.

If the user asks how long the next step takes, `get_approval_times` says how long recent approvals of a form took. Name its source, and say that it doesn't predict their case.

## Keep it safe

- The notice stays in this conversation. Don't put its text into any tool. Use only its receipt number, and only when the user asks to track that case.
- Don't repeat A-Numbers, Social Security numbers, dates of birth or full receipt numbers in the answer.
- Explain, but don't decide. Whether the user qualifies, what to argue and which evidence is enough are legal questions. Don't predict the decision.
- Say clearly when it is time to get legal help: an intent to deny, a denial, a notice to appear in immigration court, a deadline that is close or has passed, or an arrest or immigration violation that the user mentions. Point to a licensed immigration lawyer or a DOJ-accredited representative: https://www.justice.gov/eoir/find-legal-representation
- If something looks like a scam, such as a request for gift cards, payment by phone or a login outside uscis.gov, say so and link https://www.uscis.gov/avoid-scams
