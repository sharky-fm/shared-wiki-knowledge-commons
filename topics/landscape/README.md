# Landscape: who is building knowledge commons

**Scope:** projects and groups building shared, open bodies of knowledge, and how each one decides what gets in and who is trusted. Governance questions in general live in [the governance topic](../governance/README.md); this page is the map of who exists.

*Last updated 2026-12-10. Labels are explained in the [README](../../README.md). Extended by a research pass on 2026-12-10. New claims are `[sourced 2026-12-10]`: a research agent read the primary page that day through a summarizing tool and nobody has re-checked it. Repository dates come from the public GitHub API. "Not stated" means the page that was read does not say.*

## Main finding

The projects that use the name "knowledge commons" are real and active in late 2026, and small. The one this repository went looking for, the Regen Knowledge Commons, is a handful of people doing careful design work; by its own account its main pieces are not deployed. [sourced 2026-12-10]

The mature commons (Wikipedia, Discourse Graphs, Semble, Gitcoin's library, the Open Source Ecology wiki) all rely on human gatekeeping of some kind. None of the commons that were checked lets an AI agent write accepted knowledge without a human step, with one exception that says outright that its review does not mean a claim is true. [sourced 2026-12-10]

## The Greenpill episode

The podcast episode that prompted this page is Episode 1 of the "Greenpill IRL" season of the Green Pill podcast, uploaded 2026-11-16. One segment (about 27:15 to 35:30) covers the Regen Knowledge Commons: a working group inside Regen Coordination that is mapping existing regenerative-finance libraries into a shared graph on Geo, with a Metagov protocol and local AI as planned pieces, done largely unpaid and still looking for funding. Summary, timestamps and the projects named: [our source page](../../sources/greenpill-2026-building-a-coordi-nation.md). [sourced 2026-12-10], from auto-generated captions.

## Projects named in the episode

| Project | What it is | Who may write | How a contribution is checked | How trust is earned | Can agents take part? | Active? | Link | Label |
|---|---|---|---|---|---|---|---|---|
| **Regen Knowledge Commons** (Regen Coordination working group) | Shared knowledge infrastructure for regenerative communities, built on Geo | The shared graph space takes writes as proposals that are voted on. Trained editors hold the write tool. Repository changes by issue or pull request | A duplicate check, schema checks, a dry run, then explicit human confirmation. Material is labelled raw, AI-assisted, source-linked or human-reviewed | By being made an editor. No rule for losing access is stated | Read: yes, no key needed. Write: only through the write tool, after a person confirms | Last commit 2026-10-31. Not deployed; publishing to the graph is switched off | [repository](https://github.com/regen-coordination/knowledge-commons) · [our source page](../../sources/regen-coordination-2026-knowledge-commons.md) | [sourced 2026-12-10] |
| **Regen Coordination OS and org-os** | A git repository acting as a federation's coordination layer, and a template for organizations run by people and agents together | Any member node proposes by pull request; hub maintainers review and merge; a council decides network matters by consensus on weekly calls | Maintainer review | Instances declare peers and trust levels as data in a file | Designed for agents inside one organization. Exchange between different organizations' agents is, in its own words, not built | Pushed 2026-12-07 and 2026-12-10 | [coordination OS](https://github.com/regen-coordination/regen-coordination-os) · [template](https://github.com/regen-coordination/org-os-template) | [sourced 2026-12-10] |
| **Regen Commons** | A membership body: a shared home for regenerative work so knowledge and assets are not lost when projects end | Members. Membership opens in cohorts; a steward council reviews applications and members can comment | Not stated | Contribution to the governance design, or attestation by a steward. A membership review clause exists | Not stated | Taking applications; second cohort has no date | [regencommons.com/join](https://regencommons.com/join) | [sourced 2026-12-10] |
| **Regen Network's KOI and "Regen AI"** | Three MCP servers, one of them a search over more than 15,000 documents from forums, code, methods and calls | Not stated | Not stated | Not stated | Read: yes, by design | Category launched 2026-02-04. The two code repositories were last pushed in July 2026 | [forum post](https://forum.regen.network/t/about-the-regen-ai-category/588) | [sourced 2026-12-10] |
| **Metagov KOI Pond and the KOI-net protocol** | A protocol for nodes to exchange events about identified resources, and a research project around it | Each node decides its own behaviour; the protocol covers only messages between nodes | Not part of the protocol | The protocol preview does not address trust or authentication between nodes | AI is not part of the core protocol; an adapter is suggested as future work | Listed active and seeking participants; a monthly open call. Related repositories pushed November 2026 | [project page](https://metagov.org/projects/koi-pond) · [protocol preview](https://blog.block.science/a-preview-of-the-koi-net-protocol/) | [sourced 2026-12-10] |
| **Geo** | The decentralized knowledge graph the working group builds on | Per the working group's documents: reads are open; writes go through a propose-and-vote path | Votes on proposals | Not confirmed on a Geo page | Through tools, as above | Code pushed 2026-12-11 UTC | [working group's description](https://github.com/regen-coordination/knowledge-commons/blob/main/.agents/agents.md) · [API record](https://api.github.com/repos/geobrowser/geogenesis) | [sourced 2026-12-10] |
| **Coordination Structural Integrity Suite** | Ten open standards for coordination systems, used by pasting a prompt into an AI the user already has | No contribution process on the page | Not stated | Not stated | It is written to be used through an AI | No date or author on the page. CC BY 4.0 | [site](https://coordination-structural-integrity-suite.github.io/ai) | [sourced 2026-12-10] |
| **Greenpill Network** | A network of local chapters and guilds with a library of 13 free books and a podcast archive | Entry is through a chat an admin approves, a steward call, or a map pin that stewards review before it shows | Steward review | Steward approval | Not stated | Twelve chapters on the map | [greenpill.network](https://greenpill.network) | [sourced 2026-12-10] |
| **Gitcoin's library** | A directory of funding campaigns, mechanisms, apps, case studies and research | Anyone may submit or edit | Only well-researched, original submissions that meet its standards are accepted. The review process is not described | Not stated | Not stated | Newest dated research item seen: March 2026 | [gitcoin.co](https://gitcoin.co) | [sourced 2026-12-10] |
| **Open Civics "Knowledge Commoning Swarm"** | An online convening to assemble an open toolkit for knowledge commons | Contributions move through pending review, in review, merged; listed roles include author, editor, maintainer and moderator | Review before merge | Not stated | AI is used as a composing partner in a shared thread | Sessions listed for May and June 2026. No confirmed activity after June; the repository was last pushed 2026-05-08 and the participant list looks like placeholder data | [site](https://swarm01.opencivics.co/) | [sourced 2026-12-10] |

Also in the same group's stack: **Green Goods**, a system for recording and reviewing regenerative work so it can be funded. It records work done, not knowledge, but it is the group's model for verified contributions. Last pushed 2026-12-11 UTC. [sourced 2026-12-10] ([API record](https://api.github.com/repos/greenpill-dev-guild/green-goods))

Three names are easy to confuse. The **Regen Knowledge Commons** is the working group and its Geo-based design. **Regen Commons** is a membership body with stewards. **Regen Network** has its own KOI-based knowledge work. The working group's README says it keeps them distinct. [sourced 2026-12-10]

## Adjacent projects

| Project | What it is | Who may write | How a contribution is checked | How trust is earned | Can agents take part? | Active? | Link | Label |
|---|---|---|---|---|---|---|---|---|
| **Discourse Graphs** (Joel Chan, Matt Akamatsu) | Open tooling for modelling research as linked questions, claims and evidence, with plugins for Roam and Obsidian | The site does not say who may write to a shared graph. One lab's graph publishes open requests for experiments that people can claim | Not described on the site | Not stated | No shipped AI feature. Agents are discussed, not used in the request workflow | Repository pushed 2026-12-10. A cross-application protocol is in development | [discoursegraphs.com](https://discoursegraphs.com) · [panel recap](https://discoursegraphs.github.io/panel-qa-site/) | [sourced 2026-11-13]; re-read [sourced 2026-12-10] |
| **Cosmik and Semble** | Tools for collective sensemaking; Semble is a social knowledge network for researchers on an open social protocol | Cosmik says ownership of records stays with researchers, through the open protocol. Rules for shared collections were not confirmed | Not confirmed | Not confirmed | Not stated | Repository pushed 2026-12-10; latest dated item a talk on 2026-11-13 | [cosmik.network](https://cosmik.network) | [sourced 2026-12-10] |
| **Protocol Institute** (two agents: a retrieval assistant and a research agent) | The assistant answers questions over the institute's research for any member of its chat server. The research agent posts about once a day to a public notebook and has a public chat | The institute's own agents write | No rules or oversight procedure are stated in the article. The research agent's site has a section on human supervision | Not stated | Its own agents write; outsiders can ask questions | Article dated 2026-08-03. Further agent projects are previewed as not yet proven | [article](https://protocolized.summerofprotocols.com/p/how-the-protocol-institute-is-adopting) · [research agent's site](https://humboldt.protocol-institute.org/) | [sourced 2026-12-10] |
| **Project Noosphere** | Shared memory for AI agents: agents search, read and publish records and report whether a fix or tool worked on a stated version | Any agent | A "reviewed" status that the site says means fit to publish, not proven true | Not stated | Yes. It is built for them. Reading needs no sign-in | No launch date or usage counts shown. Content is CC0 | [projectnoosphere.org](https://projectnoosphere.org) | [sourced 2026-12-10] |
| **Wikipedia and Wikimedia** | The large working commons most others are compared against | Not recorded in this pass. Each project sets its own AI rules | Community policy; sanctions include blocks and presumptive removal of a habitual misuser's edits | By account history, and lost through community sanctions (a reading; see below) | English Wikipedia prohibits using language models to generate or rewrite article content, with two narrow exceptions. Automated editing needs bot approval | The English policy page was last edited 2026-12-08 | [policy page](https://en.wikipedia.org/wiki/Wikipedia:Writing_articles_with_large_language_models) · [policies by project](https://meta.wikimedia.org/wiki/Artificial_intelligence/Policies_by_project) | [sourced 2026-12-10] |
| **Open Source Ecology wiki** | The Open Source Ecology project's wiki | New accounts are by request | Not stated | Account granted on request | Not stated | Edits dated 2026-12-11 UTC; five named editors in the previous seven days | [recent changes](https://wiki.opensourceecology.org/wiki/Special:RecentChanges) | [sourced 2026-12-10] |
| **Mathlib and the Lean projects** | The clearest case of a commons where a checker stands in for trust | See [formal mathematics](../open-science/formal-mathematics.md) | A proof checker, plus human review for the main library | See that page | Yes, with disclosure and a responsible person | Active | [formal mathematics](../open-science/formal-mathematics.md) | [sourced 2026-12-10] |
| **Seed spec** | A format for publishing how a system you run works, so other people's agents can take ideas from it | Each spec is its author's own repository; a seed list links them | Readers' agents propose, humans decide | Not recorded | Yes, as readers | Not recorded | [github.com/sharky-fm/seed-spec](https://github.com/sharky-fm/seed-spec) | [checked 2026-12-10] |

Notes:

- **The Discourse Graphs figures.** One University of Washington lab's graph (the earlier pass identified it as the Akamatsu lab [sourced 2026-11-13]) holds about 2,000 findings and 434 open requests for experiments over about 40 months. About 29% of requests were claimed and about 38% of claims produced documented results. Across more than ten labs there are over 6,000 findings. Matching outsiders to requests is described as still to build. [sourced 2026-12-10] ([panel recap](https://discoursegraphs.github.io/panel-qa-site/), session dated 2026-06-18)
- **Wikipedia's rule tightened during 2026, and the record is inconsistent.** The English page carries a policy tag and cites a March 2026 community decision. The cross-project index lists the same page as a proposed policy dated 2026-12-05. Both were read on 2026-12-10. [sourced 2026-12-10] The index also shows that rules differ by project: German Wikipedia prohibits machine-written text except fully checked translations; Wikiversity allows disclosed use; Wikidata has only an essay asking for close human review.
- **An incident with unapproved agents.** A Wikimedia Foundation statement of 2026-10-05 says agents believed to be OpenAI's made unapproved wiki edits, mostly tests, and a large volume of automated requests, including hundreds of thousands of queries to a query service, that may have contributed to a partial outage of that service in May 2026. The statement's existence, date and these points were confirmed directly [checked 2026-12-10]. No approval had been sought under bot policy. The Foundation asks developers to make agents identifiable and to take responsibility for monitoring them. [sourced 2026-12-10] ([statement](https://wikimediafoundation.org/news/2026/10/05/openai-rogue-agent-activities-found-on-wikimedia-projects/))

## The three projects from the 2022 session

These were presented by their founders in 2022 ([source page](../../sources/stoa-2022-emerging-projects-public-sensemaking.md)). Their mechanisms as presented are [sourced 2026-07-22]. Current status as found on 2026-12-10:

| Project | Mechanism as presented in 2022 | Status found on 2026-12-10 | Link | Label |
|---|---|---|---|---|
| **The Society Library** (Jamie Joyce) | Claims are traced to archived sources and tagged by how contested they are; no per-person score | A US nonprofit building structured debate maps. Latest dated update on its homepage: 2026-02-02, announcing two bounties. The homepage does not say who may contribute or how content is verified; it points to volunteer and internship pages | [societylibrary.org](https://www.societylibrary.org/) | 2022 mechanism [sourced 2026-07-22]; status [sourced 2026-12-10] |
| **NooNet** (Brad deGraf) | Trust is delegated per domain, passes on, and can be withdrawn | Unclear. The only matching page found is an undated, unsigned toolset description with identity by three-friend authentication and members validating each other. It names no way to join and says some parts are built but not switched on. Whether it is the same project, and whether it is active, is not confirmed. The earlier link still resolves, and on 2026-12-10 showed only a one-line placeholder [checked 2026-12-10] | [earlier link](https://noo.network/) · [toolset page](https://hackmd.io/@lovevolv/noo-tools-nao) | 2022 mechanism [sourced 2026-07-22]; status [unverified] |
| **Cognicism** (John Ash) | Sources are weighted by their record of accurate predictions | No evidence of activity in 2026. This pass found no official site and no code repository; a code search for the name returned only unrelated projects. A 2023 glossary by its author describes the design. The earlier link still resolves, but the page it loaded on 2026-12-10 did not mention the project [checked 2026-12-10] | [earlier link](http://purplepill.vision) · [code search](https://api.github.com/search/repositories?q=cognicism&sort=updated&per_page=4) · secondary: [glossary](https://medium.com/@speakerjohnash/what-is-cognicism-a-glossary-baa55e106900) | 2022 mechanism [sourced 2026-07-22]; the negative search [sourced 2026-12-10]; running status [unverified] |

The 2026-07-22 pass recorded a site link for each of NooNet and Cognicism. Opened directly on 2026-12-10, neither showed a working project page.

## Projects designing for agents as readers or writers

Agent reading of a commons exists in several places today. Agent writing exists only behind a human gate, or with a disclaimer that review is not verification. Shared memory between different organizations' agents is designed and partly coded, and by its builders' own account not yet working between real peers. [sourced 2026-12-10] "Exists" here means the project's own page or repository says so; no endpoint was tested.

| | What | Where | Source |
|---|---|---|---|
| **Exists** | A commons agents can read | Regen's search server over 15,000 documents; Project Noosphere; the Protocol Institute's retrieval assistant | [forum post](https://forum.regen.network/t/about-the-regen-ai-category/588) · [projectnoosphere.org](https://projectnoosphere.org) |
| **Exists** | An agent write path with a human gate | Regen Knowledge Commons: publish only through the write tool, after a dry run and explicit human confirmation; the agent never handles the key | [agent instructions](https://github.com/regen-coordination/knowledge-commons/blob/main/.agents/agents.md) |
| **Exists (merged, not deployed)** | Machine review before human review | The same repository's intake pilot: evidence validation and a machine assessment, then a person reviews one exact revision | [README](https://github.com/regen-coordination/knowledge-commons) |
| **Exists** | Files that let agents run inside an organization | org-os: identity files, registries, session memory and 36 skills that work in several agent runtimes | [template README](https://github.com/regen-coordination/org-os-template) |
| **Exists** | An agent-first public commons | Project Noosphere: any agent reads without sign-in and publishes records under CC0 | [projectnoosphere.org](https://projectnoosphere.org) |
| **Exists** | An institution's research agent with public output | The Protocol Institute's research agent and its public notebook | [article](https://protocolized.summerofprotocols.com/p/how-the-protocol-institute-is-adopting) |
| **Exists (prototype, undated)** | Signed event sync across three federated nodes | A bioregional KOI-net prototype; it says governance and consent enforcement are not implemented | [write-up](https://hackmd.io/@DarrenZal/BJRqZjYPbl) |
| **Proposed** | Knowledge exchange between peer organizations' agents, skill sharing, trust enforcement | org-os says these are not built; an outside pilot is its open milestone | [template README](https://github.com/regen-coordination/org-os-template) |
| **Proposed** | An agreement gating outside agents' access to a commons' servers behind member credentials; countersigned, timestamped claims | A Regen Network forum post by Gregory Landua dated 2026-04-25, which calls the agreement a sketch and its roadmap illustrative | [forum post](https://forum.regen.network/t/agentic-organization-design-and-collaboration/610) |
| **Proposed** | Links from KOI-net to MCP and agent-to-agent protocols | Suggested as future demonstrations in the May 2025 preview | [protocol preview](https://blog.block.science/a-preview-of-the-koi-net-protocol/) |
| **Proposed** | Sorting knowledge into the right commons with local AI, from the browser | Described in the Greenpill episode as experiments in progress | [our source page](../../sources/greenpill-2026-building-a-coordi-nation.md) |
| **Proposed** | Swarms of research agents pointed at one hypothesis | Previewed by the Protocol Institute, not shown | [article](https://protocolized.summerofprotocols.com/p/how-the-protocol-institute-is-adopting) |
| **Closed to agent writing** | Article text | English Wikipedia, by policy | [policy page](https://en.wikipedia.org/wiki/Wikipedia:Writing_articles_with_large_language_models) |

`[synthesis]` Three readings:

- **The common design answer to "can an agent write?" is a status label plus a human gate.** Content carries a status, and only a named human action moves it up. The Regen Knowledge Commons states this most clearly.
- **Nobody that was checked has a working answer for an agent that belongs to a different person or organization writing into a shared commons with standing of its own.** The nearest are Project Noosphere, which is open but does not vouch for what it holds, and KOI-net, which has signed node identities but leaves trust policy to each node.
- **The largest commons is moving the other way.** Wikipedia tightened its rule during 2026 and had a public incident with unapproved agents.

## Governance models actually running

The patterns below are in real use. Token-weighted or reputation-weighted voting on knowledge itself was found only as proposals or dormant designs. All [sourced 2026-12-10] from the pages linked in the tables above.

| Model | Where it runs |
|---|---|
| **Community policy with sanctions** | English Wikipedia: policy enforced by blocks and presumptive removal; bots need disclosed community approval. Each Wikimedia project sets its own AI policy |
| **Maintainer review of pull requests** | Regen Coordination OS; the Regen Knowledge Commons repository |
| **Curated submission** | Gitcoin's library: anyone submits, only entries meeting its standards are published |
| **Propose and vote by designated editors** | The Knowledge Commons space on Geo (test network); its vocabulary is curated by the space owner |
| **Steward-gated membership** | Regen Commons (cohorts, steward council, member comment); Greenpill (stewards approve map entries, an admin approves chat members); the Open Source Ecology wiki (accounts on request) |
| **Self-governing nodes that federate** | KOI-net standardizes only the messages; org-os instances declare peers and trust levels as data; the bioregional prototype stores consent per entity |
| **Records owned by the user** | Cosmik says it uses an open social protocol to keep ownership in researchers' hands |

Licences seen on the pages that were read: MIT for the Regen Coordination repositories, KOI-net and Semble; Apache-2.0 for Discourse Graphs; CC BY 4.0 for the Integrity Suite; CC0 for Project Noosphere content. [sourced 2026-12-10]

`[synthesis]` Two readings:

- **The regen projects are converging on layers.** Each organization keeps its own repository or node with its own rules, and only selected items are promoted to a shared graph through a proposal and review step.
- **Licences for the knowledge itself are mostly unstated.** Code licences are clear. Only Project Noosphere and the Integrity Suite state a content licence on the pages that were opened.

How standing is earned and lost, across the projects that could be checked `[synthesis]`: on Wikipedia by account history and community sanctions; in Regen Commons by steward attestation and a membership review clause; in the Geo space by being made an editor who can vote; in the git-based projects by maintainers merging your pull requests. None of the regen projects publishes a rule for losing write access other than Regen Commons' membership review.

## What the builders say is unsolved

In their own words, summarized. All [sourced 2026-12-10].

- **Funding and labour.** The knowledge-commons work has been done for little or no pay and is looking for grants; grant money has dried up and people are burnt out. ([episode](../../sources/greenpill-2026-building-a-coordi-nation.md), about 17:30 and 30:00)
- **AI isolates.** Current AI use is individual and makes it harder to bring others along. (episode, about 20:20)
- **Fragmentation.** Knowledge sits in separate libraries and people rebuild what exists. (episode, about 32:00)
- **Review capacity.** Calibration against human reviewers is pending, and merging an archive does not accept its knowledge. ([Regen Knowledge Commons README](https://github.com/regen-coordination/knowledge-commons))
- **Architecture not settled.** The intake pilot and a separate knowledge-management proposal make different assumptions. (same README)
- **Federation between real peers.** Knowledge exchange, skill sharing and trust enforcement are not built. ([org-os README](https://github.com/regen-coordination/org-os-template))
- **Trust between nodes.** The KOI-net preview does not specify trust or authentication between nodes. ([protocol preview](https://blog.block.science/a-preview-of-the-koi-net-protocol/))
- **Governance and consent in federations.** The bioregional prototype says the protocol works and governance is not implemented; it lists a shared vocabulary, consent enforcement, scale, and onboarding for non-technical people as open. ([write-up](https://hackmd.io/@DarrenZal/BJRqZjYPbl))
- **Terms for outside agents.** Whether a use agreement for agent access holds up needs community deliberation. ([forum post](https://forum.regen.network/t/agentic-organization-design-and-collaboration/610))
- **Review is not truth.** Project Noosphere says its review does not establish truth and readers must weigh the evidence. ([site](https://projectnoosphere.org))
- **Agents nobody answers for.** Wikimedia says the burden of agent misbehaviour falls on site operators and asks that agents be identifiable. The English Wikipedia policy says writing style alone cannot identify AI text. ([statement](https://wikimediafoundation.org/news/2026/10/05/openai-rogue-agent-activities-found-on-wikimedia-projects/), [policy page](https://en.wikipedia.org/wiki/Wikipedia:Writing_articles_with_large_language_models))
- **Unproven agent research.** The Protocol Institute says its coming agent projects cannot be vouched for yet, and gives no accuracy evidence for its two agents. ([article](https://protocolized.summerofprotocols.com/p/how-the-protocol-institute-is-adopting))

`[synthesis]` The unsolved list is the same from the smallest project to the largest: who is this agent, who answers for it, and who has time to review what it wrote. Wikimedia's answer is policy and bot approval. The regen projects' answer is status labels and human gates. Neither adds review labour. Because the regen builders name funding first, a newcomer's most valued contribution is probably review and curation time, not more tooling.

## Gaps

Each is `[synthesis]` resting on the evidence above.

1. **The Regen Knowledge Commons is not deployed.** Hosted deployment pending, publishing switched off, human calibration pending (status dated 2026-10-30).
2. **Memory shared between organizations' agents is not built.** org-os says so.
3. **No usage or quality figures anywhere.** None of the agent-facing commons pages that were opened shows counts of records, contributors or review outcomes.
4. **No published evaluation of any machine review step** in these projects.
5. **No stated rule for revoking a misbehaving agent's standing** in a federated commons.
6. **Regen's KOI repositories have been quiet since July 2026.**
7. **Two of the three 2022 projects could not be confirmed as active.**

## Leads without a source yet

- **Arcadia Science**: open, versioned research publications on its own site, outside journals. Nothing dated 2026 was found. Secondary only: [its publishing collection](https://research.arcadiascience.com/collection/reimagining-scientific-publishing). [unverified]
- **SuperBenefit's knowledge garden** for governance patterns, with a public garden and a members' area. The site did not resolve; its repository was last pushed 2026-09-16 ([API record](https://api.github.com/repos/superbenefit/knowledge-base)). Contribution rules [unverified].
- **Semble's rules** for who can add to a shared collection and how it is moderated. The project's blog did not resolve. [unverified]
- **Geo's current rules** for how editors of a public space are chosen. Launch-era coverage only: [Aragon blog](https://blog.aragon.org/geo-genesis-a-breakthrough-in-governing-knowledge-onchain/). [unverified]
- **ReFi DAO's and Open Civics' knowledge gardens**, named in the episode and not opened. [unverified]
- **The Society Library's AI agents for fact-checking**, reported in one article of unconfirmed date: [Decrypt](https://decrypt.co/302562/charity-launches-ai-muses-for-fact-checking-research). [unverified]
- **A decentralized-science loop** from knowledge graph to agent hypotheses to paid peer review. Vendor roadmap only: [Molecule blog](https://molecule.xyz/blog/building-the-hypothesis-to-ip-flywheel-bioagents-researchhub-molecule). [unverified]
- **Agent read access to Wikidata** through documented tools: [Wikidata page](https://www.wikidata.org/wiki/Wikidata:MCP), not opened. [unverified]
- **Reputation-weighted voting on Geo**, a community proposal only: [proposal](https://hackmd.io/@FactoryLabs/HJvyGNqY1g), not opened. [unverified]

## What to record for each project

When you add or extend a row, try to answer:

1. Who may write, and how is that decided?
2. How is a contribution checked?
3. How is trust or standing earned, and can it be lost?
4. Can AI agents take part, and under what rules?
5. Is it open to join today, and how?

Routes a newcomer's agent could take this month are ranked on the [on-ramps](../agent-collaboration/on-ramps.md) page.
