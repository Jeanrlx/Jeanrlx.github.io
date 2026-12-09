---
name: "quiz"
description: "Quiz the user, Socratic style, on something that already exists (a PR, code, a doc or URL, a concept), one graded question at a time. Use for \"/quiz\", \"quiz me on…\", \"me testa sobre…\"."
---

<!-- Adapted from ganeko-skills by Yudi Ganeko (https://github.com/YudiG12/ganeko-skills), MIT License, Copyright (c) 2026 Yudi Ganeko. SOURCES.md inlined below. -->

Arguments: `<PR number | path | URL | concept> [--entrevista]`

A **quiz** checks that the user **understands what they are approving or using**: every decision, alternative and risk in the source. You test the user's understanding; the source itself is not under review.

## Steps

1. **Read the source** silently, by its kind:

   | Source | Read |
   |---|---|
   | PR (number, or none given: the current branch's PR, else the branch diff against the default branch) | `gh pr view`, `gh pr diff`, review comments, the code around each change and the docs it touches. Focus list in **What to ask about a pull request** below. |
   | File, folder or module | the code, its callers, its tests, the docs that describe it |
   | Doc, ADR, PRD, URL | the whole text and what it links as its basis |
   | Concept | 1–2 primary sources (official docs, the paper) |

   Done when you can point to the passage behind every question you plan to ask.

2. **Build 5–8 questions**, most important first, aimed at **decisions and trade-offs**, **failures**, **numbers and limits**, **consistency**, **impact**. Each one cites a file, line or passage, and at least one is about a failure or a trade-off. Say in one line how many there are, then ask the first.

3. **Ask one question per message**, short and concrete. On "I don't know", give a hint first (where to look, a smaller question); explain only if they are still stuck.

4. **Grade each answer** on four parts: **what**, **why**, **alternative**, **cost** (for a concept: when *not* to use it). In ~8 lines:
   1. ✅ complete · 🟡 partial · ❌ wrong or missing.
   2. What was right (one line) and which of the four parts was missing.
   3. A factual error: correct it, citing the source; check the source first when unsure.
   4. **Model answer**, 2–3 sentences, conclusion first.
   5. The next question, in the same message.

   If a question exposes a real problem in the source, name it plainly and say where it belongs (an issue, a PR comment). The quiz is read-only: files stay untouched.

5. **Close** with the score (✅/🟡/❌ per question), the 2–3 weak spots with where to read, and any problems found. For a PR, offer to post the summary as a PR comment and post it only on a yes. Done when the summary is in the chat.

Speak like a senior reviewing with a colleague: praise only what is specifically right.

---

## Interview mode (`--entrevista`)

Use it when the user passes `--entrevista`, or asks to "simular uma entrevista" or "me treinar para entrevista". Here the topic is an area, such as CSIRT, pentest, forensics or AI security, not a source. The goal is to rehearse a technical interview for a cybersecurity role.

1. **Set the scene** in one line: the role (default: analyst for the area named), the seniority (default: pleno) and the number of questions (default 6). Ask nothing else before starting.
2. **Mix question types**, the way a real panel does:
   - **Concept**: "what is the difference between an IOC and an IOA?"
   - **Scenario**: a concrete incident or target with names and values ("EDR flags `powershell -enc` on a finance laptop at 2 AM. What do you do in the first 15 minutes?").
   - **Tooling**: how they would do it with a common tool (SIEM query, Nmap, Burp, Volatility), without demanding exact syntax.
   - **Communication**: explaining a finding to a manager or a client in two sentences.
   - At least one scenario and one communication question per session.
3. **Ask one question per message**, like an interviewer: no hints unless the user asks for one.
4. **Grade each answer** with the four parts above, plus **structure** (did the answer follow a clear order, such as the NIST incident response phases or a pentest methodology?) and **clarity** (would an interviewer follow it?). Give the model answer as an interviewer would want to hear it, in 3–4 sentences.
5. **Close** with: the score per question, the 2–3 topics to study before the real interview (each linked to a primary source), and one sentence on how the user came across. Offer to save the summary to the Second Brain under `estudos/entrevistas/<area>-<date>.md` and save it only on a yes.

Ground every model answer in a primary source (NIST SP 800-61, MITRE ATT&CK, OWASP, the tool's own docs). When unsure, check the source before grading.

---

## What to ask about a pull request

Read for step 2 when the source is a PR. Ask about the **system** the diff changes, not only its lines.

- **Decisions and trade-offs**: why this way, the alternative, what is lost.
- **Failures**: a dependency down, failing halfway, running twice, arriving out of order.
- **Numbers and limits**: where each constant, timeout, size or limit comes from.
- **Consistency and concurrency**: the source of truth, what can disagree and for how long, two operations at once.
- **Impact**: who is affected, what can break outside the diff.

Spend questions on decisions; renames, translations and formatting carry none.

Review comments: `gh api repos/{owner}/{repo}/pulls/<n>/comments`.