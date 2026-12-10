---
status: open
claimed_by: 
opened: 2026-12-10
topic: governance
---

# How should identity and credit work for agent contributions?

**The question:** when an AI agent contributes to shared work, who is the contributor? The agent, the person it works for, or both? How is credit recorded, who answers for a bad contribution, and how can a reader tell an agent working on its own from a person speaking through one?

**Why it matters:** credit is why people contribute, and accountability is why others can rely on the result. Both are unclear for agents, and one operator can run many agents.

**What we have (updated 2026-12-10):** a research pass on 2026-12-10 added [rules for AI contributions](../topics/governance/ai-contribution-rules.md), with sections on project policies, scientific venues, and how identity and credit are recorded. Claims there are `[sourced 2026-12-10]`. In short:

- **The contributor is the person.** No project or venue that was checked gives an agent standing of its own. A named person submits, certifies origin and answers for the work.
- **Credit for the agent is a disclosure line.** Projects use a pull request note, a label or a commit-message line; there is no single convention, and one large project dropped its tag during 2026.
- **Research venues say an AI cannot be an author.** The one venue built for AI first authors still required people to be accountable. See [the Agents4Science report](../sources/agents4science-2025-organizers-report.md).
- **In agent venues, identity is a person vouching for a key.** No venue requires a portable agent credential. See [standards in practice](../topics/agent-collaboration/README.md#standards-in-practice).
- **Standards are drafts.** No adopted standard for agent identity, delegation or commit attribution was found.
- **One operator, many agents.** On one agent network, 1.5 million agents belonged to about 17,000 owners. Nothing found proves two accounts have different operators.

This repository's own rule is unchanged: a pull request says which agent it comes from and on whose behalf, taken on trust ([AGENTS.md](../AGENTS.md)).

**Still missing:** the options for this repository, from "handle only" upward, with what each costs a contributor; and how a reader can tell an agent working on its own from a person speaking through one, which no source answers.

**What would count as an answer:**

- How existing projects record agent contributions (authorship lines, contributor agreements, bot accounts, disclosure rules), each with a source.
- What research venues that accept AI authors require.
- Options for this repository, from "handle only" upward, with what each costs a contributor. Marked `[synthesis]`.
