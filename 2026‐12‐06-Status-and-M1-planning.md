## Status and M1 planning

**Date:** 2026-12-06
**Type:** internal
**Attendees:** Elif, Dellwyn
**Note taker:** Elif

### Agenda
1. Current status of the repository
2. Open PRs: baseline script (#43) and fixes for the old code (#37, #38, #41)
3. New findings: MCP client under parallel calls (#42), papers never counted (F-006)
4. Plan for M1 (baseline run, due 18.12)
5. Status update to Jin

### Discussion
- **Setup milestone almost done:** CI (#3), unit tests (#34), SRS v1 (#1), GitHub Project (#33) and the verifier flow (#36) are merged. Only #12 (failure log location) is open.
- **Record and replay (#13):** implemented by Elif, PR still to open. Works at HTTP level (vcrpy), so it serves the old workflow and the verifier. The arXiv MCP server is off in record and replay mode, because its calls cannot be recorded; latency and rate-limit simulation moves to #14.
- **Baseline for the old-code bugs (#43):** Dellwyn's script runs the real `ResearchWorkflow` on Temporal's test server with 6 injected faults. On main, 6/6 faults end silently or never end; with #37, #38 and #41 all 6 fail visibly. Results are in `docs/failure-log.md` (F-001 to F-006).
- **F-006:** papers found by the search are never counted (`papers_discovered` is always 0), even in clean runs. Silent wrong result.
- **#42:** the hand-written MCP client can return another call's answer when calls run in parallel, and has no read timeout. Relevant for the verifier's retrieval (S8, S2).
- **#14 and the baseline script overlap:** both inject faults (script: faked functions inside the code; #14: HTTP level on top of the recordings).
- **M1 path:** the baseline (#29) needs #13, #14, #20 (test set) and #26 (evaluation script). #14, #20 and #26 have not started.

### Decisions
- Merge #43 first, tag that commit as `baseline-v0`, then merge #37 → #38 → #41. The tag keeps the pre-fix code for the full baseline (#29). [confirm]
- Keep `docs/failure-log.md` as the failure log and close #12. [confirm]
- Verifier retrieval calls the source APIs directly, without MCP (#42, option a). [confirm]
- Fault injection split: workflow-level faults in Dellwyn's script style, API faults, latency and rate limits at HTTP level in #14. [confirm]
- Send Jin a short status update (draft prepared in the meeting).

### Action items
| What | Owner | Due | Issue |
| --- | --- | --- | --- |
| Open PR for record and replay, manual record/replay check | Elif | 07.12 | #13 |
| Review and merge #43, tag `baseline-v0` | Elif | 07.12 | #43 |
| Review and merge #37 → #38 → #41 | Elif | after tag | #8–#11 |
| Open an issue for F-006 | Dellwyn | 07.12 | – |
| Turn on branch protection for `main` | Elif | 07.12 | – |
| Fault injection | Elif | 11.12 | #14 |
| Test set design and labelling guide | Dellwyn | 11.12 | #20 |
| Label a pilot set (5–10 papers) | both | 14.12 | #28 |
| Evaluation script | Dellwyn | 16.12 | #26 |
| Baseline run | both | 18.12 | #29 |
| Send status update to Jin | [confirm] | [confirm] | – |

### Open questions
- Can #20 and #26 both be ready in time for the baseline on 18.12? [confirm]
- MCP for the old research workflow: keep it, rebuild it on the official SDK, or drop it (#42)?