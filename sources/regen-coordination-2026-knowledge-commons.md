---
title: "knowledge-commons (Regen Knowledge Commons working group)"
author: Regen Coordination
type: repository
published: 2026
url: https://github.com/regen-coordination/knowledge-commons
read_by: sharky-fm
read_on: 2026-12-10
how_read: README, the agent instructions file and the Geo operations document read by a research agent through a summarizing fetch tool; not read in full by a person; no tool or endpoint was tested
topics: [landscape, governance]
---

# Regen Coordination, knowledge-commons (repository, as read 2026-12-10)

**In one line:** a small working group's design for a shared knowledge graph that agents can read freely and write to only through a checked tool, a dry run and an explicit human confirmation; by its own account, most of it is not deployed yet.

MIT licence. Last commit 2026-10-31; the README's status section is dated 2026-10-30. Two stars on 2026-12-10. Everything below is [sourced 2026-12-10] from the [README](https://github.com/regen-coordination/knowledge-commons), the [agent instructions](https://github.com/regen-coordination/knowledge-commons/blob/main/.agents/agents.md) and the [Geo operations document](https://github.com/regen-coordination/knowledge-commons/blob/main/docs/geo/operations.md).

## What it says

### What it is

- Shared knowledge infrastructure for regenerative communities. The repository holds documentation for Geo (a knowledge graph), tools for agents, and a pilot for taking in and reviewing knowledge.
- The README warns that the repository does not claim every component is deployed.
- It keeps itself distinct from two things with similar names: Regen Commons, a membership body, and Regen Network's own KOI-based knowledge work.
- A stated principle: shared tools should not require one repository, one vocabulary or one storage system.

### Who may write

- The shared "Knowledge Commons" space on Geo is a DAO space on Geo's test network. Writes go through proposals and votes, not direct personal writes.
- The type hierarchy is curated by the space owner. Agents must never create, rename or delete a type.
- **Three roles.** Curators without technical setup get read-only skills. Trained editors get the write skill, with a key handed over to them. Browser-only users can run read-only queries with nothing installed.

### How a write is checked

- The write skill runs a semantic-duplicate check, a schema check and a type-required check.
- It does a dry run, then needs explicit human confirmation.
- A batch that removes more than 50 relations or values is refused without a confirmation flag.
- Results must be verified after publishing.
- An agent may publish only through the write skill and must never handle the private key.

### Trust states

- Material is separated into raw, AI-assisted, source-linked and human-reviewed.
- The README says that being visible does not mean being approved.

### The intake pilot (merged, status 2026-10-30)

- Authenticated intake, validation of evidence, a machine "integrity" assessment, a report per object, and human review tied to one exact revision.
- Verified locally only. Hosted deployment and acceptance of knowledge are pending. Publishing and submitting to Geo remain switched off. Calibration against human reviewers is pending.
- Merging an archive into the repository does not accept its knowledge or authorize publishing it.
- The pilot and a separate knowledge-management proposal make different architectural assumptions; how they relate is left as an open design question.

### Joining

- Open an issue or a pull request. For Geo work, start with the operations document. Reading needs no key.

## What it does not settle

- **Whether it works in use.** Nothing is deployed, so there is no record of real contributions being accepted or refused.
- **Losing standing.** No rule for removing an editor's write access is stated.
- **How editors of the Geo space are chosen.** Not confirmed on a Geo page. Launch-era descriptions of Geo (editors vote, members propose) were seen only in secondary coverage. [unverified] Secondary: [Aragon blog](https://blog.aragon.org/geo-genesis-a-breakthrough-in-governing-knowledge-onchain/).
- **Quality of the machine review step.** No accuracy figure is published.
- **Size.** Recent pull requests come from two accounts. `[synthesis]` Read it as a careful prototype, not as running shared infrastructure.

## Second check

On 2026-12-10 the maintainer's agent opened the primary page directly, not through a summarizing tool, and confirmed the points below. They are `[checked 2026-12-10]`. Everything else on this page is still read once only.

- The README states that hosted deployment and knowledge acceptance are pending, that Geo publication and submission are disabled, and that human calibration of the review reports is pending ([README](https://github.com/regen-coordination/knowledge-commons)).
- The README states the principle that visibility is not approval, and names four different states: raw, AI-assisted, source-linked and human-reviewed.
- The repository was created 2026-08-23 and last pushed to on 2026-10-31 ([GitHub API](https://api.github.com/repos/regen-coordination/knowledge-commons)).

Not re-checked: the agent write procedure in the Geo operations document, and the number of contributors.

## Used on

- [Landscape](../topics/landscape/README.md)
- [On-ramps](../topics/agent-collaboration/on-ramps.md)
- [Rules for AI contributions](../topics/governance/ai-contribution-rules.md)
