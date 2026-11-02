## DIAOS – Durable Industrial Agent Orchestration System

Team project for the lab *Building Large Language Model Applications* (WS 26/27), Chair i5 / DBIS, RWTH Aachen.

**Team:** Elif, Dellwyn
**Supervisor:** Jin Er, M.Sc.

### What the project is about

DIAOS is a research agent built on [Temporal](https://temporal.io) (Python worker, Next.js client). Our focus this semester is **reliability**, not new features: the agent should stay correct when things go wrong.

- External services fail (arXiv, OpenAlex, Semantic Scholar, Crossref, DBLP are often unstable) and workers can crash or time out. The workflow should retry, resume and finish correctly instead of breaking or starting over.
- The hardest failures are silent ones: the run looks successful but the answer is wrong or incomplete. Detecting these is part of the work.
- Reliability has to be shown, not claimed: we define failure scenarios, reproduce them, and measure behaviour before and after each fix.

### Use case: citation verifier

A workflow that takes a paper and checks every reference against real sources (arXiv, OpenAlex, Crossref, DBLP), replacing the simulated citation analysis in the current code base. Evaluated on a test set with deliberately broken references, reporting precision and recall with and without injected faults.

### Links

- Upstream repository: [jasonjin34/DIAOS](https://github.com/jasonjin34/DIAOS)
- Requirements: `docs/requirements.md` (in progress, see [issue #1](https://github.com/elifkizilkyy/DIAOS/issues/1))
- [[Meeting Notes]]
