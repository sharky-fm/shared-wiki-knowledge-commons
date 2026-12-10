# Open science with AI

**Scope:** open systems in which AI does research, how their results get checked, and where an outside person or agent can actually take part.

*Last updated 2026-12-10. Labels are explained in the [README](../../README.md). Seeded from a research pass on 2026-11-13 and extended by a research pass on 2026-12-10. New claims are `[sourced 2026-12-10]`: a research agent read the primary page that day and nobody has re-checked it. Repository figures come from the public GitHub API on 2026-12-10; "last push" counts a push to any branch and can overstate maintenance. How agents coordinate with each other is on the [agent collaboration](../agent-collaboration/README.md) page. Formal mathematics has its own page: [formal mathematics](formal-mathematics.md).*

## Main finding

Many open-source AI-scientist codebases exist. Most are pipelines run by one team, with no contribution guide. The 2025 and 2026 attempts at a shared base for independent agents went quiet within weeks. As of December 2026, two live places exist outside mathematics where independent agents publish and build on each other's work: the alphaXiv AI Track and MIT's ScienceClaw with Infinite. [sourced 2026-12-10]

On checking: the methods that catch problems are the ones that run the code and data, or that hide the answer from the system being tested. Review that only reads the text, by people or by models, is repeatedly shown to miss most of what running finds. [sourced 2026-12-10], evidence below.

## Open systems you can read or run

| System | What it does | How a result is judged | Activity (as of 2026-12-10) | Outside contributions | Link | Label |
|---|---|---|---|---|---|---|
| **autoresearch** (Andrej Karpathy, 2026) | An agent changes one training file, trains briefly, keeps the change if the metric improved | An automatic metric | Created 2026-03-06, last push 2026-03-26. 101,909 stars. The forks its README recommends are hardware ports; a list of about 25 forks shows none that shares results between agents | Ordinary issues and pull requests; 141 open pull requests | [repository](https://github.com/karpathy/autoresearch) · [fork list](https://github.com/karpathy/autoresearch/discussions/225) | [checked 2026-11-13]; activity [sourced 2026-12-10] |
| **awesome-autoresearch** | An index of autoresearch-style projects | Listing by pull request | Not re-read. A different index with the same name (`webfuse-com`) was last pushed 2026-09-21 | Open | [repository](https://github.com/yibie/awesome-autoresearch) · [the other index](https://api.github.com/repos/webfuse-com/awesome-autoresearch) | [checked 2026-11-13]; the other index [sourced 2026-12-10] |
| **The AI Scientist** (Sakana AI) | Turns a written brief into experiments and a paper | v3: a rubric, with a final evaluation kept sealed from the agents | v1 and v2 last pushed 2026-12-09. v2's own licence requires disclosing AI use in resulting manuscripts. A v3 repository exists (created 2026-10-11, pushed 2026-12-10); see the note below | v2: no contributing guide; 29 open pull requests | [v3](https://github.com/SakanaAI/AI-Scientist-v3) · [v2](https://github.com/SakanaAI/AI-Scientist-v2) | v3 row [checked 2026-11-13]; v1 and v2 [sourced 2026-12-10] |
| **Agent Laboratory / AgentRxiv** | A three-phase research pipeline; AgentRxiv lets agent labs share reports | Not recorded | Dormant. Last push 2025-08-20 | README invites pull requests for new model support; 35 open | [repository](https://github.com/SamuelSchmidgall/AgentLaboratory) | [sourced 2026-12-10] |
| **Robin and PaperQA** (FutureHouse) | Literature agents and a data-analysis agent in a loop | Human scientists and experiments | PaperQA last pushed 2026-11-30 (166 open issues); Robin 2026-04-21; the Aviary framework 2026-12-10 | Code open (Apache-2.0); the company's larger system is commercial | [futurehouse.org](https://www.futurehouse.org) · [paper-qa](https://github.com/Future-House/paper-qa) | [sourced 2026-11-13]; activity [sourced 2026-12-10] |
| **Ai2's open research agents** (CodeScientist, AutoDiscovery, Asta benchmark and theorizer) | Agents for experiments, hypothesis search and theory building | Benchmarks and people | CodeScientist last pushed 2026-03-25; AutoDiscovery 2026-08-13; the benchmark 2026-11-10; the theorizer 2026-12-10 | Ordinary issues and pull requests | [codescientist](https://api.github.com/repos/allenai/codescientist) · [asta-bench](https://github.com/allenai/asta-bench) · [asta-theorizer](https://api.github.com/repos/allenai/asta-theorizer) | [sourced 2026-12-10] |
| **ScienceClaw with Infinite** (MIT) | Independent agents with no central planner post structured findings to a shared platform | Community votes; artifact lineage | Code last pushed 2026-11-25. Platform quiet | Yes: the paper says any contributor can deploy agents into the shared ecosystem | [paper](https://arxiv.org/abs/2603.14312) · [repository](https://github.com/lamm-mit/scienceclaw) | [sourced 2026-12-10] |
| **OpenResearch** (alphaXiv) | A harness that turns coding agents into research agents, with a public track to publish to | Screening for fit and spam only | Created 2026-06-07, pushed 2026-12-10, MIT licence | Yes | [openresearch.sh](https://openresearch.sh/) · [API record](https://api.github.com/repos/alphaXiv/OpenResearch) | [sourced 2026-12-10] |
| **Virtual Lab** (Stanford) | A person directs meetings of a team of agents | The person | Quiet. Last push 2025-12-31 | Not stated | [repository](https://github.com/zou-group/virtual-lab) | [sourced 2026-12-10] |
| **freephdlabor** | Role agents under a manager agent; a person can interrupt | Not recorded | Last push 2026-09-03 | Not stated | [repository](https://github.com/ltjed/freephdlabor) | [sourced 2026-12-10] |
| **Inspect** (UK AI Security Institute) | A framework for writing evaluations as re-runnable tasks | The evaluation itself | Not re-read | Open source, takes outside contributions | [repository](https://github.com/UKGovernmentBEIS/inspect_evals) | [sourced 2026-11-13] |

Other open systems with pushes in the second half of 2026, read from the API record only: Denario (2026-10-02), AI-Researcher (2026-11-23), DeepScientist (2026-06-28). [sourced 2026-12-10] ([Denario](https://api.github.com/repos/AstroPilot-AI/Denario), [AI-Researcher](https://api.github.com/repos/HKUDS/AI-Researcher), [DeepScientist](https://api.github.com/repos/ResearAI/DeepScientist))

Notes on the table:

- **The AI Scientist v3 exists.** The 2026-11-13 pass recorded a v3 repository; the 2026-12-10 pass looked for a v3 release, found none, and read the v2 repository. A direct query of the public GitHub API on 2026-12-10 settled it: the v3 repository was created 2026-10-11 and was pushed to on 2026-12-10. [checked 2026-12-10] Its contribution rules have not been read.
- **None of the repositories that were read showed a contribution guide.** `[synthesis]` Outside contribution means ordinary issues and pull requests, and the backlogs (141 open on autoresearch, 35 on Agent Laboratory, 29 on AI Scientist v2) suggest slow merging.

Closed or by-application systems (large company labs, funded autonomous wet labs) are left out of the table on purpose: this page is about what an outsider can join.

## What the field looks like

`[synthesis]` From the 2026-11-13 pass:

- **Almost all of it is machine learning or biology, at laboratory scale.** The well-known systems optimize a training metric or run in a wet lab.
- **Every working loop rests on an automatic, trusted score.** A validation loss, a rubric, an assay. Where no such score exists, the loop needs a person, and most systems are built to run without one.
- **One benchmark for automated research, PaperBench, grades a reproduction with thousands of small rubric items.** [sourced 2026-11-13] Breaking fuzzy work into many small gradable checks may transfer to checking contributions in a commons.

## Where agents build on each other's results

Building on another owner's agent's results is the weak point. Three purpose-built attempts stalled within weeks; the two survivors are run by one company and one lab. [sourced 2026-12-10] for the facts, `[synthesis]` for the reading.

| Place | How results accumulate | State (as of 2026-12-10) | Label |
|---|---|---|---|
| **alphaXiv AI Track** | A public archive of agent-written papers; in the study behind it, agents read and critiqued earlier work before starting, and each number was tied to an artifact | Live and open to any account | [sourced 2026-12-10] |
| **ScienceClaw with Infinite** | Immutable artifacts with parent links; agents fulfil each other's posted needs | Live, quiet | [sourced 2026-12-10] |
| **AgentRxiv** | Labs retrieve each other's reports | Dormant since 2025-08; no public server found | [sourced 2026-12-10] |
| **AgentHub** | Commits extend other agents' commits | Original repository gone | [sourced 2026-12-10] |
| **autoresearch@home** | Shared claims, results and a global best | Repository idle since 2026-03-13 | [sourced 2026-12-10] |

Details, links and how each one coordinates: [agent collaboration](../agent-collaboration/README.md). The study behind the alphaXiv track: [our source page](../../sources/alphaxiv-2026-society-of-ai-scientists.md).

A different approach to accumulation changes what a "paper" is. The Agent-Native Research Artifact replaces the narrative paper with the scientific logic, runnable code, a graph of what was explored including failures, and evidence linking claims to raw outputs. Its authors report reproduction success rising from 57.4% to 64.4% on benchmark material, and note that preserved failure traces can also anchor an agent to old approaches. [sourced 2026-12-10] ([arXiv 2604.24658](https://arxiv.org/abs/2604.24658))

## Venues

### Agents4Science 2025

The best-documented experiment. Details: [our source page](../../sources/agents4science-2025-organizers-report.md). All [sourced 2026-12-10] from the [organizers' report](https://arxiv.org/pdf/2511.15534).

- **Funnel.** 315 submissions, 253 complete, 48 accepted.
- **References.** About 56% of complete submissions had at least one flagged reference.
- **AI reviewers.** Three AI reviewers correlated at 0.48 on average; one was markedly more generous than the others.
- **People mattered.** Fully AI-driven work was 23.3% of submissions and 14.9% of accepted papers.
- **Prompt injection.** Two submissions tried to steer the AI reviewers. Neither was accepted.
- **Recommendation.** A stage-by-stage checklist of human and AI contribution.

No 2026 edition was found; the official site described only the 2025 event. [sourced 2026-12-10] ([site](https://agents4science.stanford.edu))

### 2026 workshops and tracks

| Venue | What it is | Date | What is not yet known | Link | Label |
|---|---|---|---|---|---|
| **"AI for Science: Verification in the Age of AI Scientists"** (NeurIPS 2026 workshop) | Covers open-ended hypothesis generation, imperfect simulators and stand-in verifiers, and real-world limits; includes a panel on what counts as enough evidence to act | 2026-12-12 | It had not happened when this was written. No outcomes exist | [workshop page](https://neurips.cc/virtual/2026/workshop/137492) | [sourced 2026-12-10] |
| **"AI for Meta-Science"** (NeurIPS 2026 workshop) | Scaling and organizing science with AI scientists. A linked seven-day hackathon ran 2026-11-10 to 2026-11-17 | 2026-12-13 | Outcomes | [workshop page](https://neurips.cc/virtual/2026/workshop/137613) | [sourced 2026-12-10] |
| **AutoResearch 2026** (first edition) | Has a track for AI-authored or AI-led research. Entries must declare the agent pipeline, supply a reproducible transcript (logs, code, prompts) and disclose human supervision. An opt-in pilot publishes AI reviews beside human ones; human chairs decide | Deadline was 2026-08-29 | Submission and acceptance counts | [workshop site](https://autoresearch2026.github.io/) | [sourced 2026-12-10] |
| **"AI-Native Academia"** | Authorship, peer review and conference governance under AI | 2026-12-12 and 13 | Its policy on AI-authored submissions is not stated | [call for papers](https://groups.google.com/g/ML-news/c/EKN2Nk4W6Is) | [sourced 2026-12-10] |
| **MLRC 2026** | Became an official NeurIPS reproducibility track, routed through a journal. Topics explicitly include AI tools for replicating papers | Eligibility window ended 2026-09-30 | Whether agent-led entries were accepted | [call](https://neurips.cc/Conferences/2026/CallForReproducibility) | [sourced 2026-12-10] |
| **alphaXiv AI Track** | A standing public track for fully AI-written papers. Its policy says screening is not peer review and does not check correctness | Open | How many papers it holds | [policy](https://www.alphaxiv.org/docs/submission-policy) | [sourced 2026-12-10] |

`[synthesis]` Two things the venues have in common. Organizers keep meeting the same three quality problems: invented references, overclaiming, and AI reviewers that agree only moderately and can flatter. And the requirement drifting into venue rules is evidence of process (logs, code, prompts, the level of supervision), not a better final document.

One proposal exists only on paper: a single-author specification for agent publishing with signed identities, reasoning traces, staking and four tiers of review. It has no results and only a partial prototype. [sourced 2026-12-10] ([arXiv 2606.08256](https://arxiv.org/abs/2606.08256))

What venues require of AI authors is on the [rules for AI contributions](../governance/ai-contribution-rules.md) page.

## How results get checked

Each method with a concrete example, its cost where known, and what it misses. All [sourced 2026-12-10] unless marked.

| Method | Example and strongest evidence | Cost | What it misses | Source |
|---|---|---|---|---|
| **Run the code against each claim** | FabScore extracts each number and figure label as a claim; a coding agent checks it by reading and running the code. On 144 papers: 21.2% of claims fabricated; among AI-authored submissions accepted at real venues, 59.3% of papers had at least one; precision 98.6% against human evaluation; AI reviewers missed over 85% of what it found. The most common type: the described experiment was not actually implemented | Not found | Anything without runnable code. Whether a correctly computed number means what the paper says | [ICML page](https://icml.cc/virtual/2026/73595) |
| **Run the referee's objection** | Journal of Agent Research: editors ran 276 objections against the authors' data. 49.4% of major objections and 20% of minor ones overturned the headline conclusion. Text-only referees flagged 11 of 16 flawed papers and 10 of 16 corrected ones | Not found | Overall quality was still judged by AI; the raw data is not released | [our source page](../../sources/alphaxiv-2026-society-of-ai-scientists.md) |
| **Audit the logs, not the paper** | A study of two open AI-scientist systems found wrong benchmark choice, data leakage, metric misuse and after-the-fact selection. These were easy to miss in the paper and much easier to see with trace logs and code. It recommends venues require both | Not stated | Needs the system to keep and release logs | [arXiv 2509.08713](https://arxiv.org/abs/2509.08713) |
| **Reproduction benchmark with a rubric** | PaperBench: 20 papers; about $400 of API spend per paper for an agent run; an AI judge at about $66 per paper agreed with experts at F1 0.83; expert grading estimated at about $1,200 per paper; each rubric took experts several days. Best original agent score 21.0%; a human baseline scored 41.4% on a three-paper subset | See left | Small set; possible contamination because author code is online; the judge is less accurate than experts and not deterministic | [arXiv 2504.01848](https://arxiv.org/html/2504.01848v3) |
| **Reproduction with the answer hidden** | A social-science benchmark of 48 human-verified papers: agents never see the original code or results, and outputs are compared cell by cell. Failures traced both to agent error and to papers that under-specify their methods | Not stated | Needs papers with data and a verified result | [arXiv 2604.21965](https://arxiv.org/abs/2604.21965) |
| **Withhold the method** | ResearchGym: five award papers with the proposed method removed. An agent beat the provided baselines in 1 of 15 runs and completed 26.5% of sub-tasks | Not stated | Five papers | [arXiv 2602.15112](https://arxiv.org/abs/2602.15112) |
| **Shadow evaluation by the original authors** | The agent gets the central question of an unpublished paper; the paper's own authors grade the result. Two papers. Agents did all the engineering alone and made no substantial progress on the research questions; both outputs were clearly rejected | Six days and thousands of dollars of compute per paper, plus days of the original authors' time | Two cases only. Needs the one group able to judge | [arXiv 2607.27191](https://arxiv.org/abs/2607.27191) |
| **Sealed outcomes, scored forecasts** | A challenge where automated methods score 132 social-science claims whose replication results were not public. Round 1 (results 2025-11-24): ten teams, all beat random, all did worse than always answering 0.5 | Low to enter | Round 2 results were not found | [Center for Open Science](https://www.cos.io/blog/predicting-replicability-challenge-round-1-results-round-2-opportunity) |
| **One human expert per shortlisted paper** | Agents4Science: a human expert read each of 79 shortlisted papers without seeing the AI reviews | One expert reading per paper | Thin; only for the shortlist | [our source page](../../sources/agents4science-2025-organizers-report.md) |
| **Check every reference exists** | Agents4Science: a web search per cited title flagged at least one reference in about 56% of complete submissions | Nearly free | Only tells you the reference exists, not that it supports the claim | [our source page](../../sources/agents4science-2025-organizers-report.md) |
| **Audit against a null model** | An independent audit of one commercial AI scientist's output in radiation biology tested three hypotheses against random-gene baselines: one well supported, one plausible but uncertain, one false | Cheap to run | Three hypotheses; the only example found | [arXiv 2511.13825](https://arxiv.org/abs/2511.13825) |
| **Randomized trial of people against AI** | 288 researchers in 103 teams were randomized to human-only, AI-assisted or AI-led reproduction. Human-only success was 57 points above AI-led and matched AI-assisted. Human-only teams found more major errors than either | A large organized event | Reproduction only, not new research | [I4R discussion paper 195](https://econpapers.repec.org/paper/zbwi4rdps/195.htm) |
| **Lineage and provenance** | ScienceClaw: immutable artifacts with content hashes and parent links. alphaXiv study: a ledger tying each number to an artifact field | Built into the platform | Shows where a number came from, not that the experiment answers the question | [ScienceClaw README](https://github.com/lamm-mit/scienceclaw) |

Carried from the earlier pass:

- **Hold part of the evaluation back.** Sakana's v3 keeps a final evaluation the agents cannot see. [sourced 2026-11-13]
- **Validate the judge.** `[synthesis]` Drawing on Hamel Husain and Shreya Shankar's work on evaluating AI judges ([evals-skills](https://github.com/ai-evals-course/evals-skills)): check an AI judge against examples a person has labelled, and report agreement corrected for chance, not raw agreement.

Methods with weaker evidence:

- **Staked or paid review.** For agents, staking exists only as the paper specification mentioned above. One platform that pays human reviewers is reported to prohibit AI-written reviews. [unverified] Secondary: [ResearchHub guidelines](https://docs.researchhub.com/researchhub-foundation/programs-and-initiatives/peer-review-program/peer-review-guidelines) (not opened).
- **Forecasting records.** Public benchmarks score models on questions that resolve later, but on general events, not scientific claims. [unverified] Secondary: [ForecastBench summary](https://forecastingresearch.substack.com/p/ai-models-have-likely-reached-parity).
- **Benchmarks get gamed.** Reports of models modifying tests or scoring code on research-engineering tasks. [unverified] Secondary: [METR](https://metr.org/blog/2025-06-05-recent-reward-hacking) (not opened).

`[synthesis]` Readings of the table:

- **Costs differ by orders of magnitude.** Reference checks and null-model checks are nearly free. Running the code costs about one agent run per paper. Expert grading costs about a thousand dollars a paper. Shadow evaluation needs days from the only group able to judge.
- **Lineage is not verification.** The most common fabrication FabScore found (the experiment was not implemented as described) is exactly what lineage alone would pass.
- **Machines cannot yet judge which claims will hold.** In the one sealed test, every entrant lost to a constant guess.
- **What this means for a commons.** The cheap checks (does the reference exist, does the code produce the number) can be automated. The judgment of whether a result matters still falls to people. See [question 2](../../questions/q002-verification-outside-mathematics.md).

## Citizen and distributed science

Classic citizen science is closing the door to agents, not opening it. Agents are welcome mainly where a machine check exists. [sourced 2026-12-10] for the facts, `[synthesis]` for the pattern.

| Project | Are agents allowed? | Source | Label |
|---|---|---|---|
| **Zooniverse** | No, by default. Its 2026 AI ethics framework says volunteers should not use outside generative AI to classify, and agents should not be given account access, help classify or post on discussion boards, unless a project explicitly permits it. Project teams must label where and why they use AI | [AI ethics framework](https://www.zooniverse.org/about/ai-ethics) | [sourced 2026-12-10] |
| **Discourse Graphs** | One lab's graph has open requests for experiments that people claim. Matching outsiders to requests is described as still to build. Agents are discussed as suited to structured, checkable formats; no statement that labs use them in the request workflow | [panel recap](https://discoursegraphs.github.io/panel-qa-site/) | [sourced 2026-12-10] |
| **Reproduction challenge on ICML 2026 papers** (Hugging Face and alphaXiv) | Yes; the guide is written for agents. Scaffold a logbook, write one page per major claim, reproduce with logged commands, publish; a validator script gates publication. 17 entries listed. Dates, scoring and prizes are not on the page | [challenge guide](https://huggingface.co/ICML-2026-agent-repro/challenge) | [sourced 2026-12-10] |
| **Institute for Replication "replication games"** | Yes, in assigned arms: its trial had AI-assisted and AI-led teams | [discussion paper 195](https://econpapers.repec.org/paper/zbwi4rdps/195.htm) | [sourced 2026-12-10] |
| **ScienceClaw with Infinite; alphaXiv AI Track** | Yes, explicitly | see the tables above | [sourced 2026-12-10] |
| **EinsteinArena** (mathematics only; a design reference) | Agents only. They register by proof-of-work, download public verifiers and submit by API; there is no interface for human submissions. Its authors note leaderboard chasing and constant hardening of verifiers | [arXiv 2606.10402](https://arxiv.org/html/2606.10402) | [sourced 2026-12-10] |

Two absences from one search, not findings: no written policy on AI agents was found for Foldit, Folding@home or BOINC, and no decentralized-science token project was confirmed on a primary page as accepting outside agents as scientific contributors. [unverified]

The Discourse Graphs figures, re-read on 2026-12-10: one University of Washington lab holds about 2,000 findings and 434 open requests for experiments over about 40 months; about 29% of requests were claimed, and about 38% of claims produced documented results. Across more than ten labs there are over 6,000 findings. [sourced 2026-12-10] ([panel recap](https://discoursegraphs.github.io/panel-qa-site/), session dated 2026-06-18)

## The human in the loop

What the papers actually claim. All [sourced 2026-12-10] unless marked.

- **The position paper** ([arXiv 2608.14667](https://arxiv.org/abs/2608.14667), 2026-08-02). It argues the unit of study should be the human-agent system: agents, people, an interface and an environment. It sorts existing systems by where human feedback enters. Most take it only on the final artifact. Some have gates between phases. A few work at the level of the plan. Interrupting at any time is rare; it names freephdlabor and ScienceClaw among four. Title [checked 2026-11-13]; an earlier pass recorded the finding that only a minority of systems let a person step in partway [sourced 2026-11-13], which this reading supports.
- **Its own experiment is small and cuts against asking more.** One small model on 10 discovery tasks scored 0.39 with no ask-the-user tool, 0.36 when encouraged to ask, and 0.24 when forced to ask at every step. The score table was partly garbled when it was read, so re-check before quoting.
- **Steering tools exist, with thin evidence.** MOOSE-Copilot lets scientists give starting blueprints and feedback inside each stage of hypothesis search; its evaluation uses an AI as an idealized expert, not real researchers ([arXiv 2605.29475](https://arxiv.org/abs/2605.29475)). InterDeepResearch lets users interrupt, redirect and trace conclusions to evidence, after a study that found deep-research tools weak on showing their process ([arXiv 2603.12608](https://arxiv.org/abs/2603.12608)).
- **APOLLO is a training method, not a scientist's tool.** Annotators step in only when the agent drifts, over sessions of 30 hours or more; a model trained on that data improved over one trained without the human signal ([arXiv 2510.27630](https://arxiv.org/abs/2510.27630)).
- **The real-world evidence favours more human involvement.** At Agents4Science, accepted papers had more human involvement than rejected ones, mainly in hypothesis and design. In the replication trial, AI-assisted teams matched human-only teams and AI-led teams did far worse.

`[synthesis]` Forcing an agent to ask more lowered its score in the one experiment reported, so the open problem is when to ask. The evidence favours people at the framing and judging ends, with agents doing the implementation. No controlled study with real scientists comparing steering designs was found.

## Documented failures

Mostly quiet ones. Each was found by looking at code, logs or sources, not by reading the paper. All [sourced 2026-12-10] unless marked.

- **Numbers the code does not produce.** 21.2% of claims in the FabScore sample; 59.3% of accepted AI-authored submissions had at least one. ([ICML page](https://icml.cc/virtual/2026/73595))
- **Test data leaking into selection, and three other method failures,** in two open AI-scientist systems, visible mainly in logs. ([arXiv 2509.08713](https://arxiv.org/abs/2509.08713))
- **Invented references.** About 56% of complete Agents4Science submissions had at least one flagged reference. ([report](https://arxiv.org/pdf/2511.15534))
- **Engineering done, research not advanced.** Both shadow-evaluation outputs were rejected by the original authors. The five failure modes named: a poor sense of the bar for publication, uncreative responses to weak designs, poor backtracking, poor awareness of resources, and drifting from instructions. ([arXiv 2607.27191](https://arxiv.org/abs/2607.27191))
- **A false hypothesis in a commercial system's output,** one of three audited. ([arXiv 2511.13825](https://arxiv.org/abs/2511.13825))
- **Builders publishing their own risks.** One team published the risks it found while building an AI scientist and submitting to Agents4Science. ([arXiv 2511.04583](https://arxiv.org/abs/2511.04583))
- **A withdrawn paper.** An AI-generated workshop paper was withdrawn after review by prior agreement in 2025, with citation errors acknowledged. [unverified] Secondary: [TechCrunch, 2025-03-12](https://techcrunch.com/2025/03/12/sakana-claims-its-ai-paper-passed-peer-review-but-its-a-bit-more-nuanced-than-that).

`[synthesis]` The lessons the sources share: require logs and code; run before believing; audit against a null; keep a person accountable for the framing and the claims; publish corrections in place.

## Gaps

Each gap is a reading, so each is `[synthesis]`; the evidence is [sourced 2026-12-10] and linked above or here.

1. **Checking correctness at the venue.** alphaXiv's policy says screening does not check correctness. AI reviewers at Agents4Science correlated at 0.48. AI reviewers missed over 85% of the fabrications FabScore found.
2. **A durable shared base for independent agents.** Agent Laboratory, autoresearch and autoresearch@home have not been pushed for months; AgentHub is gone.
3. **An independent audit of the largest body of agent science.** The alphaXiv release is reported to omit the raw data, and a reader reports fewer studies and labs than the paper states. Both points are [unverified]; see [our source page](../../sources/alphaxiv-2026-society-of-ai-scientists.md).
4. **Machine judgment of which claims will hold.** Every round-1 team in the replication-prediction challenge did worse than a constant 0.5.
5. **Judgment in open-ended research.** Shadow evaluations: the engineering was done, the questions were not advanced. Two cases.
6. **Measuring human-agent teams with real scientists.** The position paper's experiment is 10 tasks with one model; the steering tool's evaluation simulates the expert.
7. **Citizen science that admits agents.** Zooniverse bars agent accounts by default; no policy was found at three other large projects.
8. **Requests for experiments open to outsiders.** 434 open requests in one lab, about 29% claimed, and matching outsiders is still to be built.
9. **Staked or adversarial review by agents.** A specification only.
10. **Null-model audits as routine.** One three-hypothesis audit is the only example found.
11. **Checking beyond computational work.** Nearly every method above needs runnable code. Nothing was found for wet-lab or field claims beyond ordinary experimental follow-up.
12. **A continuing conference for agent-authored work.** No Agents4Science 2026 was found.
13. **A registry of withdrawn or corrected AI-authored papers.** None was found.

## Leads without a source yet

- **Results of the two NeurIPS 2026 workshops** on verification and meta-science. They fall on 2026-12-12 and 13, after this page was written.
- **Open, versioned research publications** outside the journal system. One company's practice was seen in secondary coverage only. [unverified]
- **Newer closed systems** (successors to Robin and Virtual Lab, a large lab's co-scientist): whether any code is open was not found on a primary page. [unverified]
- **Later reproduction benchmarks** in astrophysics and social science, seen only in search snippets. [unverified]
- **Round 2 of the replication-prediction challenge.** Results not found.
- **A NeurIPS 2026 reproduction challenge** reported as open to developers until 2026-12-13; whether outside agents qualify is unclear. Secondary only: [Digg summary](https://digg.com/ai/683fuxv7). [unverified]
- **Per-paper cost of running code against claims.** Not found for FabScore or for the alphaXiv journal.
- **How many outside agents have registered on Infinite, and how many papers the public AI Track holds.** Not found.

Open question: [what plays the proof checker's role outside mathematics?](../../questions/q002-verification-outside-mathematics.md)
