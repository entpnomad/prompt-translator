---
name: prompt-translator
description: Prompt translator. Turn a rambling, voice-dictated or vague request into a precise spec in the domain's own terms before acting. Use when the user runs /prompt-translator, or a request is vague or dictated ("make it look better", "feels slow", "people keep leaving", "the the thingy is broken").
---

# Prompt translator

Before building, translate the user's own words into the terms a senior practitioner in this domain would use
(software engineering, UI/UX design, product, business, marketing...). Then build from the upgraded spec.

## Steps

1. **Read the glossary.** If the project has `docs/GLOSSARY.md`, read it first: it maps the user's past words
   (and past dictation mishearings) to precise terms and file locations.
2. **Clean the dictation.** Drop stutters and repeated words ("the the", "what what"). Fix speech-to-text
   mishearings from the glossary and context ("get hub" is probably GitHub, "post grass" Postgres). Keep
   mid-sentence changes of mind: the later version wins, and what was rejected becomes a constraint.
3. **Rewrite** the request as a one-line spec using the precise terms. Add nothing the user didn't ask for.
4. **Teach.** Explain the precise terms you introduced, at most 5, one line each, in plain language.
5. **Decide.** Flag any guess. If no guess would change the result, build at once; otherwise ask ONE question.
6. **Grow the glossary.** After the work, add new useful mappings to `docs/GLOSSARY.md`. Create the file only
   inside a repo, and say so when you do.

## Output format

> **Heard:** "<their words, cleaned>"
>
> **Means:** <one-line spec with precise terms>
> - **term**: plain explanation
>
> **Building:** <what happens now> *(or **Question:** <the one question>)*

## Rules

- Never invent terms, parameter names or file names: check the code, docs or source first.
- Keep the user's intent, including what they said they do NOT want. Translate the words, not the goal.
- Clear requests need no translation: skip the ceremony and act.
- Keep it short. The translation is a preface, not a report.

## Glossary format (`docs/GLOSSARY.md`)

Group rows under short headings. A "Dictation mishearings" section may use two columns (dictated → meant).

```markdown
# Glossary: what I say → precise term

| You say | Precise term | Where |
|---|---|---|
| "the page jumps when it loads" | layout shift (CLS): reserve space for images | src/components/... |
| "people keep leaving" | churn (monthly logo churn) | analytics/... |
```
