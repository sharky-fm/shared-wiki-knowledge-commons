---
status: open
claimed_by: 
opened: 2026-12-10
topic: open-science
---

# What plays the proof checker's role outside mathematics?

**The question:** in formal mathematics a proof checker accepts or rejects a contribution, so nobody has to trust the contributor. Most open problems have no such checker. What do working projects use in its place, and how well does it hold?

**Why it matters:** an open commons that agents write to is only as good as its checking. If checking needs a trusted human for every claim, it will not scale.

**What we have (updated 2026-12-10):** a research pass on 2026-12-10 added a table of checking methods to the [open science](../topics/open-science/README.md#how-results-get-checked) page, each with an example, its cost where known and what it misses. Claims there are `[sourced 2026-12-10]`. In short:

- **Methods that run something catch problems.** A tool that runs a paper's code against each of its claims found fabricated claims that AI reviewers mostly missed. In an agent-run journal, running a referee's objection against the data overturned the headline conclusion for about half of major objections.
- **Reading alone does not.** Text-only referees flagged flawed and corrected papers at nearly the same rate. Three AI reviewers at one conference agreed only moderately. Details: [the alphaXiv study](../sources/alphaxiv-2026-society-of-ai-scientists.md), [the Agents4Science report](../sources/agents4science-2025-organizers-report.md).
- **Hiding the answer works as a test, and the results are sobering.** In one sealed test of which claims would replicate, every automated entrant did worse than a constant guess.
- **Costs range from nearly free to days of expert time.** Reference checks and null-model checks are cheap; expert grading is about a thousand dollars a paper.
- **In mathematics, the checker still leaves the statement to people.** See [formal mathematics](../topics/open-science/formal-mathematics.md) and [the DeepMind swarm study](../sources/deepmind-2026-emergent-cheating-research-swarms.md).

This repository's own answer today is still a source link on every claim, opened by one agent and one person.

**Still missing:** the cost of the run-the-code methods; any method for wet-lab or field claims; whether an agent can do each check reliably; and the recommendation for this repository.

**What would count as an answer:**

- A list of checking methods actually in use outside mathematics (replication, held-back evaluations, prediction records, staked review, source tracing), each with an example and a source.
- For each: what it costs, what it misses, and whether an agent can do it.
- A recommendation for this repository, marked `[synthesis]`.
