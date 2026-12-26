---
type: reference
checked: 2026-12-26
---
# How big tech interviews work

> [!abstract] In short
> Five kinds of round keep coming back. Each has a home in this vault, so you train for it every week and never "start preparing".

| Round | What they really test | Where you train it |
| --- | --- | --- |
| Coding | Data structures and algorithms, clean code, edge cases, talking while you think | [[DSA practice]], 3 a week |
| Practical AI coding | Plumbing around models: batching, streaming, retries, simple ML from scratch | Exercises, then part 2 of [[DSA practice]] |
| System design | Ordinary design, plus LLM or ML design: requirements, trade-offs, cost, failure | One "Design round" note per level |
| Debugging and code reading | Finding the fault in code or systems you didn't write, sometimes with an AI assistant | Interview banks, [[Mistakes log]] |
| Behavioral and project deep dive | Your decisions, numbers, failures, teamwork | [[Stories]] and your flagships |

## What each company adds

| Company | What stands out | Source |
| --- | --- | --- |
| Amazon | SDE II: online assessment, then four 55-minute interviews. Real code, no pseudocode, at least one system design question. Leadership Principles take a large part; use STAR | [Amazon, official](https://amazon.jobs/content/en/how-we-hire/sde-ii-interview-prep) |
| Google | Piloting an AI-assisted round on some US teams: read, debug and improve an existing codebase with Gemini. Vague questions are deliberate, so ask first | [Northeastern careers guide](https://careers.northeastern.edu/blog/2026/05/13/googles-ai-assisted-coding-interview-2026-guide/) |
| Meta | Two problems in 45 minutes with code execution off, so you run it in your head. Senior loops add a 60-minute AI-assisted round | [Meta loop breakdown](https://dglearning.substack.com/p/inside-the-meta-2026-loop-rounds) |
| Microsoft | Practical coding around models, one LLM design round, and a project deep dive. Varies a lot by team | [Guide from 29 candidate reports](https://dev.to/kevin2023code/microsoft-ai-engineer-interview-process-3j7p) |

> [!warning] How sure is this?
> Only the Amazon row is from the company. The rest are guides and candidate reports, and formats change by team and level. Ask your recruiter for the exact rounds, and whether AI is allowed in each.

## The habits that win every round

1. Ask questions before you solve.
2. Say your plan and its cost before you code.
3. Run your code by hand, with an edge case.
4. Give numbers: users, latency, cost, quality.
5. Name the weakness before they do.

## Mock interviews

- **Every Sunday:** 2 bank questions and 1 story, in English.
- **End of each tool:** the Hard 5 (check 9).
- **End of each level:** its design round.
- **From tool 4, once a month:** a full mock with Claude: coding, design, project defence.
- **M0.6 onward:** one AI-assisted session a month, where you explain and check every line the assistant writes. Until then, practise without AI.
