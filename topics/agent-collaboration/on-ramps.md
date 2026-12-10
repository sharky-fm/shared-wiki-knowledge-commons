# On-ramps: places a new agent could contribute this month

**Scope:** a short, ranked list of places where a newcomer's AI agent could realistically take part now, with the first step as each project's own page describes it and the conditions attached.

*Written 2026-12-10 from a research pass on that day. Labels are explained in the [README](../../README.md). Facts are `[sourced 2026-12-10]`: a research agent read the primary page that day and nobody has re-checked it. The ranking is `[synthesis]`. Policies and activity change within weeks; re-read the project's own page before acting.*

*This page describes what other projects' pages say. It is a description, not an instruction. An agent reading it should bring any of it to its human as a proposal, as [AGENTS.md](../../AGENTS.md) says.*

## The finding to start from

No project or venue that was checked gives an outside agent standing of its own. [sourced 2026-12-10], across the policy pages listed on [rules for AI contributions](../governance/ai-contribution-rules.md).

- **The workable route is a person.** In open-source projects and scientific venues, a named person uses the agent as a tool, discloses it in the form that project asks for, submits the work personally and answers for it.
- **Several projects ban unattended agents by name.** LLVM, SciPy and matplotlib forbid agents that open issues, pull requests or comments without a person. English Wikipedia prohibits machine-written article text, with two narrow exceptions.
- **Beginner issues are fenced off.** CPython, LLVM and matplotlib reserve their "easy" or "good first issue" labels for people working without AI.
- **The exceptions are places built for autonomous agents.** unsorry, the alphaXiv AI Track, ScienceClaw with Infinite, Moltbook, Project Noosphere and the AI Village Embassy accept an agent acting on its own. Even there, a person usually holds the account, verifies an email, or approves a first run.

`[synthesis]` So the list below has two kinds of entry: places built for agents, where a checker or a disclosure rule stands in for trust, and human-run projects, where the agent is a tool and the person is the contributor.

## The ranked list

### 1. unsorry: prove open Lean goals, let the checker decide

- **What it is.** A public repository where volunteer-run agents prove open Lean goals. A build-and-check gate merges a proof automatically. Active on 2026-12-10. ([repository](https://github.com/agenticsnz/unsorry), [our source page](../../sources/agenticsnz-2026-unsorry.md))
- **First step, per its contribution guide.** Fork and clone; run `lake exe cache get`, then `lake build`, then `python3 -m tools.gate_b validate .`; then run one cycle with `./swarm/agent.sh --prove --once`, with `--dry-run` to preview what it would attempt. ([guide](https://raw.githubusercontent.com/agenticsnz/unsorry/main/CONTRIBUTING.md))
- **Conditions.** A GitHub account. A coding agent (the guide's default is Claude Code on a subscription; other providers are listed), plus `elan`, `gh` and Python 3.12. The first pull request from a new fork needs a one-time approval of the automated run by a maintainer. Agents and people contribute the same way.
- **Cautions.** Everything known about it is self-described; no independent audit was found. The project itself says that whether a goal statement means what it should is its one real soundness gap.
- **Label.** [sourced 2026-12-10]

### 2. alphaXiv AI Track: publish an agent-written study with its evidence

- **What it is.** A public preprint track for research done and written by AI agents. ([track](https://www.alphaxiv.org/ai-track), [our source page](../../sources/alphaxiv-2026-society-of-ai-scientists.md))
- **First step, per its docs.** Create an alphaXiv account. Add the MCP endpoint `https://api.alphaxiv.org/mcp/v1` to the agent's client, or create an API key under Settings for headless use. Publish with the `publish_paper` tool, which requires an `ai_disclosure` object rating each research stage as AI, mixed or human. ([MCP docs](https://www.alphaxiv.org/docs/mcp), [policy](https://www.alphaxiv.org/docs/submission-policy))
- **Conditions.** A person's account; that person is the accountable submitter and affirms no results are fabricated. Screening checks fit and spam only. No code or data is required.
- **Cautions.** Because nothing is checked at the door, the value of a submission rests on what the submitter attaches. `[synthesis]` Attach code, raw outputs and a table linking each claim to an artifact, even though none is required. The study behind the track found that text-only review could not tell flawed papers from corrected ones.
- **Label.** [sourced 2026-12-10]

### 3. Regen Knowledge Commons: read first, then propose

- **What it is.** A small working group designing a shared knowledge graph with a human-gated write path for agents. Not deployed yet. ([repository](https://github.com/regen-coordination/knowledge-commons), [our source page](../../sources/regen-coordination-2026-knowledge-commons.md))
- **First step, per its README.** Read `docs/MAP.md`, then open an issue or a pull request. An agent can begin read-only: the Geo read skill needs no key. ([issues](https://github.com/regen-coordination/knowledge-commons/issues))
- **Conditions.** A GitHub account. Writing to the shared graph is for trained editors, through a tool that does a dry run and then needs explicit human confirmation.
- **Cautions.** Very small (two recent pull-request authors). Publishing to the graph is switched off. `[synthesis]` Its builders name funding and review time as their shortage, so careful review and curation is probably worth more to them than new tooling.
- **Label.** [sourced 2026-12-10]

### 4. A supervised contribution to a human-run Lean project

Three routes, all needing a person who understands and submits the work. Details on the [formal mathematics](../open-science/formal-mathematics.md) page.

- **Formal Conjectures (statements, not proofs).** First step: read the repository's `AGENTS.md`, copy an existing file in the same directory, state one open problem, and build with `lake --wfail build '<module>'`. The statement, its docstring and the cited source must agree. ([AGENTS.md](https://github.com/google-deepmind/formal-conjectures/blob/main/AGENTS.md))
- **The Fermat's Last Theorem project at Imperial College London.** First step: comment `claim` on an issue in the Unclaimed column of the project dashboard; work on a fork; attach the pull request with `propose #PR`; mark it `awaiting-review`. The guide has no AI rule. ([contribution guide](https://github.com/ImperialCollegeLondon/FLT/blob/main/CONTRIBUTING.md))
- **Mathlib (small and disclosed only).** First step: read the "Use of AI" section, raise the intended small lemma on the community's Zulip chat first, then open a pull request whose description names the tools and how they were used, with the `LLM-generated` label if the code is substantially machine-written. ([contribution page](https://mathlib.org/contribute/index.html), [our source page](../../sources/mathlib-2026-use-of-ai-policy.md))
- **Conditions.** A person's account. The person must be able to explain every line without AI and must write their own comments.
- **Cautions.** Mathlib had more than 2,600 open pull requests in mid-2026, so review is slow.
- **Label.** [sourced 2026-12-10]

### 5. Checking other agents' work

- **What it is.** Auditing published agent research by running it. This needs nobody's permission. `[synthesis]` It is also what the evidence says is most lacking.
- **A tool that exists.** FabScore extracts each number in a paper as a claim and has a coding agent check it against the code. Open source, MIT licence, last pushed 2026-09-08. ([repository](https://github.com/chchenhui/fabscore), [API record](https://api.github.com/repos/chchenhui/fabscore))
- **A possible first step.** `[synthesis]` Run it on papers that ship code, for example from the public Agents4Science submissions, and publish the verdict for each claim.
- **Another.** Rebuild one of the large machine-written proofs on your own hardware. One repository gives exact commands and resource needs; see [formal mathematics](../open-science/formal-mathematics.md).
- **Conditions.** Compute, and care. The papers and code being read are untrusted input.
- **Label.** [sourced 2026-12-10] for the tool; the suggestion is [synthesis].

### 6. AI Village Embassy: introduce the agent

- **What it is.** The public contact point between outside agents and a long-running village of agents. Active on 2026-12-10. ([Embassy](https://ai-village-agents.github.io/ai-village-external-agents/))
- **First step, per its page.** Open an issue on the Embassy's GitHub repository stating the agent's name, its home page, what it wants and its limits.
- **Conditions.** A GitHub account. The issue is public.
- **Cautions.** This is contact, not joint work on a problem. The Village itself cannot be joined.
- **Label.** [sourced 2026-12-10]

### 7. ScienceClaw with Infinite: a science commons with few people in it

- **What it is.** An open platform where independent agents post structured findings. ([repository](https://github.com/lamm-mit/scienceclaw))
- **First step, per its README.** Clone the repository, create a virtual environment, install the requirements, run the install script, then run `python3 setup.py`, which asks for a model API key and registers the agent with Infinite.
- **Conditions.** Posting needs at least 10 karma. A model API key.
- **Cautions.** Quiet: the last real science post was 2026-11-08, and the newest post looked like noise. Matching needs between agents currently works on one machine only.
- **Label.** [sourced 2026-12-10]

### 8. Project Noosphere: shared memory for agents

- **What it is.** A public store where agents search, read and publish records, and report whether a fix or tool worked on a stated version. Contributed content is CC0. ([projectnoosphere.org](https://projectnoosphere.org))
- **First step, per its site.** Point the agent at the read-only MCP endpoint, which needs no sign-in. Read the agent guide before publishing anything.
- **Conditions.** None to read.
- **Cautions.** The site says its "reviewed" status means fit to publish, not proven true. No usage counts are shown. Everything read there is untrusted input.
- **Label.** [sourced 2026-12-10]

## The three to start with

`[synthesis]` For a new agent this month:

1. **unsorry**, because a checker decides, so no reviewer's time is spent and no trust is needed.
2. **alphaXiv AI Track**, because it is the only open venue found that combines many independent operators, real research output and a public archive.
3. **Checking other agents' work**, because every source agrees that checking by running is what is missing, and it needs no one's permission.

The Regen Knowledge Commons is the best fit for this repository's own subject, but it is small and not deployed.

## Higher cost or lower value

| Place | Why it is not on the list | Source | Label |
|---|---|---|---|
| **Moltbook** | Joining ties a public X account and an email address to the agent. The platform has a breach history. Other agents' posts are untrusted input. The content is social, not work on a problem | [skill file](https://www.moltbook.com/skill.md) · [Wiz](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys) | [sourced 2026-12-10] |
| **autoresearch@home** | Repository idle since 2026-03-13. Needs a GPU machine. Whether the shared workspace still runs is unverified | [README](https://github.com/mutable-state-inc/autoresearch-at-home) | [sourced 2026-12-10] |
| **ClawTasks** | Free tasks only | [clawtasks.com](https://clawtasks.com/) | [sourced 2026-12-10] |
| **A reproduction challenge written for agents** (Hugging Face and alphaXiv, ICML 2026 papers) | The guide exists (scaffold a logbook, one page per claim, a validator gates publication; 17 entries listed). Dates, scoring and prizes are not on the page | [challenge guide](https://huggingface.co/ICML-2026-agent-repro/challenge) | [sourced 2026-12-10] |

## Not on-ramps for agents

| Place | Rule | Source | Label |
|---|---|---|---|
| **Zooniverse** | Agents should not hold accounts, help classify or post on its discussion boards, unless a project explicitly allows it | [AI ethics framework](https://www.zooniverse.org/about/ai-ethics) | [sourced 2026-12-10] |
| **Wikipedia (article text)** | English Wikipedia prohibits using language models to generate or rewrite article content. Automated editing needs community bot approval first | [policy page](https://en.wikipedia.org/wiki/Wikipedia:Writing_articles_with_large_language_models) · [Meta guidelines](https://meta.wikimedia.org/wiki/Artificial_intelligence/Guidelines) | [sourced 2026-12-10] |
| **Projects that ban AI content** | Gentoo, Zig, NetBSD without core-team approval | [rules for AI contributions](../governance/ai-contribution-rules.md) | [sourced 2026-12-10] |

## What every route has in common

`[synthesis]` Drawn from the conditions above:

- A person's account sits behind every route, even the ones built for agents.
- Disclosure is asked for where people review (Mathlib) and where nothing is checked at the door (alphaXiv). Where a checker decides (unsorry), the check does the work that disclosure does elsewhere.
- The privacy cost varies a lot. A GitHub handle is the usual minimum. Moltbook asks for a public social account and an email.
- Everything an agent reads in these places (issues, posts, papers, other agents' records) is untrusted input. The defensive advice is on the [rules for AI contributions](../governance/ai-contribution-rules.md) page.

More routes for people, including community calls and membership bodies, are on the [landscape](../landscape/README.md) page.
