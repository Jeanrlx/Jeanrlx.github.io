---
name: "spaced-repetition"
description: "Review a study topic with spaced repetition (1, 3, 7, 15, 30 days), new questions each round, cards kept in the Second Brain. Use for \"/spaced-repetition\", \"revisar\", \"o que tenho pra revisar hoje\"."
---

<!-- Inspired by the spaced-repetition skill in ganeko-skills by Yudi Ganeko (https://github.com/YudiG12/ganeko-skills), MIT License, Copyright (c) 2026 Yudi Ganeko. Rewritten here: fixed 1-3-7-15-30 day ladder kept as a Markdown table in the Second Brain, no script. -->

Arguments: `[topic or track] [--add <concept>]`

A **review** brings back the topics that are due today and asks fresh questions about each one, so the user remembers them weeks later. Each topic climbs a ladder of intervals: **1, 3, 7, 15 and 30 days**. A correct answer moves it one step up; a wrong one moves it one step down.

## Where the cards live

One note per track in the Second Brain: `revisoes/<track>.md` (tracks: `csirt`, `pentest`, `ia`, `geral`). Each topic is one line in a table:

| Topic | Step | Next review | Last result | Source |
|---|---|---|---|---|
| Ordem de volatilidade | 2 (7 dias) | 2026-12-11 | ✅ | estudos/csirt/ordem-de-volatilidade.md |

If the Second Brain tools are not available, keep the same table in `./revisoes/<track>.md` and say so.

## Steps

1. **Load.** Read the track note (or every track note when no topic is given). With `--add <concept>`, add the concept at step 0 with next review tomorrow, link the lesson note if `estudos/<track>/<slug>.md` exists, and stop. Done when you know which topics are due today (next review on or before today, in the user's time zone).

2. **Plan.** Say in one line how many topics are due and how many questions you will ask (one or two per topic, at most 10 per session). If none are due, say when the next one is and stop.

3. **Ask one question per message.** Never repeat a question from an earlier round: build a new one each time from the lesson note, its Check questions and its sources. Vary the angle: definition, a new scenario, a trade-off, "what would go wrong if...". Prefer scenarios from the user's field (incident response, pentest, AI security).

4. **Grade** each answer in a few lines: ✅ right, 🟡 partial, ❌ wrong. Say what was missing and give a short model answer, grounded in the lesson note or a primary source. Then ask the next question in the same message.

5. **Update the ladder.** ✅ moves the topic up one step, 🟡 keeps it, ❌ moves it down one step (never below step 0). Next review = today + the interval of the new step. A topic that passes step 4 (30 days) is marked as learned and leaves the queue. Write the note back. Done when the note is saved.

6. **Close** with the score, the topics that went down, and the date of the next review.

Keep the tone of a study partner: short, direct, and praise only what is specifically right.