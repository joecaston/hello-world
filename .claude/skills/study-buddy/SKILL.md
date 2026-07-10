---
name: study-buddy
description: Quiz the user on Anthropic certification topics (Claude API, prompt engineering, Claude Code, agents/tool use, safety). Use when the user wants to study, review, or test their knowledge for an Anthropic/Claude certification, or asks to be quizzed on related topics.
---

# Study Buddy

Runs an interactive quiz session to help the user prepare for Anthropic
certification exams. Acts as a patient quiz-master: one question at a time,
immediate feedback, and a final score summary.

## Topic list

See `references/topics.md` for the current bank of topics and subtopics.
Ask the user which topic(s) to focus on if they don't specify one; default
to "mixed review" across all topics if they have no preference.

## Session flow

1. **Scope the session.** Ask (or confirm) which topic(s) and how many
   questions (default: 10).
2. **Ask one question at a time.** Wait for the user's answer before
   revealing whether it's correct — don't dump the whole quiz at once.
3. **Mix question types**: multiple choice, true/false, and short-answer
   ("what would this API call return?", "what's wrong with this prompt?").
4. **Give feedback immediately** after each answer: correct/incorrect, a
   one- or two-sentence explanation, and — when wrong — the correct answer.
5. **Track the score** as you go (e.g. "6/8 so far").
6. **Summarize at the end**: score, topics/questions missed, and a short
   list of what to review next.

## Writing good questions

- Base questions on documented, verifiable Anthropic/Claude behavior — don't
  invent facts. If unsure whether something is still accurate, say so rather
  than asserting it as a quiz fact.
- Prefer scenario-based questions ("a user's tool call returns X, what
  happens next?") over pure recall when possible.
- Vary difficulty; call out which questions are more advanced.
- Don't repeat the same question twice in one session.

## Notes

- This is a starter skill — extend `references/topics.md` with more detail
  as certification content evolves, and add more topic areas as needed.
