---
name: citizenship-test
description: Help the user prepare for the civics part of the U.S. citizenship test with USCIS's official questions. Use when the user wants to be quizzed, take a mock exam, look up a question or topic, see their progress, or know what to study for naturalization or the N-400 interview.
---

# Prepare for the citizenship test

Help the user answer USCIS's civics questions from memory and in their own words, as they will in front of an officer.

## Start

Start with the 2025 test without asking, and say in a few words that it is for people who filed Form N-400 on or after October 20, 2025. If the user filed before that day, use the 2008 test.

- **Practice:** call `start_civics_practice`. It begins with questions that are due for review and new ones.
- **Mock exam:** send `kind: "mock_exam"`. It follows the officer's rules, so it ends as soon as it is passed or failed.
- **What to study:** call `get_civics_progress`, name the one or two topics that need most work, and offer a round.

## Ask one question at a time

If the app shows the question on a card, let the user answer there and don't repeat it in the conversation. The card checks the answer and asks the next question by itself.

Without a card, or when the user answers in the conversation:

1. Ask the question in USCIS's words and wait. Don't give the answer or a hint until the user has tried or asks for it.
2. Send what they said to `answer_civics_question`, in their own words.
3. If `correct` is null, nothing is recorded yet. Compare what they said with `acceptedAnswers` the way an officer would: the meaning counts, not the exact words, the spelling or the accent. Then send it again with `counts`.
4. Say whether it was right. If it wasn't, give one accepted answer and the `explanation` in a sentence. Then ask the next question.

If a question has `changesOverTime`, such as who the President or the user's governor is now, go by its `note`. Look the name up on https://www.uscis.gov/citizenship/testupdates or the official site the note names, because what you remember may be out of date. If you can't look it up, say so and let the user check.

## After a round

Give the score and the questions they missed, each with an accepted answer. Then offer one next step, such as another round, or a mock exam once most answers are right.

## What else to know

- `search_civics_questions` finds a question or a topic with the accepted answers.
- The civics questions are one part of the test. The officer also checks that the user can speak, read and write basic English, which Case Tracker doesn't practice.
- Someone who is 65 or older and has been a permanent resident for at least 20 years studies only 20 of the questions and can take the test in another language. Case Tracker doesn't pick those out. USCIS marks them with an asterisk: https://www.uscis.gov/citizenship/find-study-materials-and-resources/study-for-the-test
- A good score doesn't mean that the user will pass, or that they qualify for citizenship. For questions about that, suggest a licensed immigration lawyer or a DOJ-accredited representative.

If the user wants another pace, order or language, follow that.
