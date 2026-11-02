## Kick-off with Jin

**Date:** 2026-10-26
**Type:** check-in with Jin
**Attendees:** Jin Er, Elif, Dellwyn
**Note taker:** Elif

### Agenda
1. Project scope
2. Expectations
3. Timeline for the semester

### Discussion
- Implementation should be white-box: we should understand and be able to show what happens inside the system.
- Goal: an AI process that can run for a few weeks or the whole semester, and is reliable, easy to use, cheap, transparent (easy to see what happens inside) and useful.
- The result does not have to be a tool that doesn't exist yet.
- Choose one application area and use case, e.g. thesis or research support.
- Implement fast.
- Use existing tools wherever possible (e.g. Temporal, Redis, LangChain), and explain in the presentation why each was used, ideally with comparable results against alternatives.
- Comparable results overall are nice to have.
- A bad outcome is fine too, as long as we show why it doesn't work.

### Decisions
- Use case: citation verifier (suggested by Jin in his follow-up email).
- Everything happens on GitHub: one shared fork, issues for tasks, pull requests reviewed by the other person.

### Action items
| What | Owner | Due | Issue |
| --- | --- | --- | --- |
| At least 2–3 commits per week each | Elif, Dellwyn | ongoing | |
| Fork the repo, add Jin as collaborator | Elif | | |
| Get the existing system running locally (docker compose) | Elif, Dellwyn | first week | |
| Written proposal: workflow, failure scenarios, measurement, who owns what | Elif, Dellwyn | 2026-11-09 | [#1](https://github.com/elifkizilkyy/DIAOS/issues/1) |
| Written update or meeting with Jin every two weeks | Elif, Dellwyn | ongoing | |
| Slide draft + implementation summary 2 weeks before midterm and final | Elif, Dellwyn | TBD | |

### Open questions
- Exact WS 26/27 dates for midterm, final presentation, report and oral exam.
- Task split between Elif and Dellwyn (see next team meeting).
