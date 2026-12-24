---
name: get-started
description: Set up Case Tracker and start following a first USCIS case. Use when the user has just added the plugin, asks how to begin, or wants to follow a case and has none in their account.
---

# Get started with Case Tracker

Finish with the user's case in Case Tracker, and the user knowing how they will find out about changes.

1. Call `list_cases`.
2. If the user already tracks cases, say in a sentence or two what is new or needs action. Offer one next step, such as turning on email alerts if `automaticChecks` is true and they are off, or checking a case again if it is false. The setup is then done.
3. If they track none, add the first case with `track_case`:
   - If the user already gave a receipt number, send it exactly as they wrote it, and say whose case it is: their own, or one whose applicant gave them permission. Ask if they didn't say.
   - If they didn't, call it without a number. The user can then type the number into the card, so it stays out of the conversation. If the app shows no card, ask for the number, whose case it is and a nickname in one message. The number has 3 letters and 10 digits, such as IOE0912345678, and is on the receipt notice from USCIS (Form I-797).
4. Once `track_case` returns a case, say which status USCIS gave and what it means. Then say how they will find out about changes, from `automaticChecks` and `emailAlerts` in step 1:
   - If `automaticChecks` is true, Case Tracker checks open cases about once an hour. Say whether it emails the user when a status changes, and offer to change that with `set_email_alerts`.
   - If it is false, the user can ask you to check the case with USCIS whenever they like. Don't promise automatic checks or alerts.

If a number isn't valid or USCIS can't find it, ask the user to compare it with the notice. Don't correct it or try similar numbers.

A receipt number is all Case Tracker needs. If the user sends an A-Number, Social Security number, passport number or USCIS password, don't use it and say that it isn't needed.

Some users come without a case, for example to practice for the citizenship test or to ask what a status means. If the user asks for something else, do that instead of finishing these steps.
