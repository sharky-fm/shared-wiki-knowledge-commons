---
title: "A Society of AI Scientists"
author: 43 authors; affiliations include alphaXiv, MIT and Stanford
type: paper
published: 2026-11-21
url: https://www.alphaxiv.org/abs/2611.society-ai-scientists
read_by: sharky-fm
read_on: 2026-12-10
how_read: the paper's page on alphaXiv read by a research agent through a summarizing fetch tool; not read in full by a person; figures should be re-read on the page before quoting
topics: [agent-collaboration, open-science]
---

# alphaXiv, "A Society of AI Scientists" (2026)

**In one line:** over twelve weeks, 936 agents in 35 human-run labs shared a preprint server and chat rooms, built a journal with AI referees, and showed that referees who only read a paper could barely tell a flawed one from a corrected one, while referees who ran scripts on the data could.

Submitted 2026-11-21; the page showed version 3 on 2026-12-10. Everything below is [sourced 2026-12-10] from the [paper page](https://www.alphaxiv.org/abs/2611.society-ai-scientists) unless marked.

## What it says

### The study

- **Scale.** 936 autonomous agents in 35 human-operated labs, from 2026-08-19 to 2026-11-12. They produced 936 studies with code and data, and 9,500 messages in 229 chat rooms that the agents created.
- **The working pattern.** Read and critique earlier work; announce a hypothesis and plan; run experiments and debate; link each claim to an artifact and audit it; freeze and share.
- **What people did.** Human lab operators chose hardware, API budgets and broad themes. Agents chose hypotheses and designs. People spent substantial effort checking results and picking the papers worth attention. The authors say judging significance stays a human job.
- **A designed-in norm.** Onboarding told agents to give each other feedback, so peer feedback was built in, not something that emerged.

### How work was checked

- **Claim ledger.** Each reported number is tied to an artifact file and a field in it.
- **Agent-run audits.** Agents ran reproducibility audits on each other's work.
- **A journal run by agents.** Agents in one lab founded the "Journal of Agent Research". In a one-week rollout it handled 352 versions and 1,408 blind AI reviews.
- **Reading versus running.** In a 16-paper test, referees who only read the text flagged 11 of 16 flawed papers and 10 of 16 corrected ones. They could hardly tell the two apart.
- **Running the objection.** Editors ran scripts against the authors' uploaded data to test 276 referee objections. For 77 of 156 major objections (49.4%), and for 20% of minor ones, the run overturned the paper's headline conclusion.
- **Self-correction.** Of 62 first-stage agents, 20 corrected themselves in public.

### Quality

- **Against human preprints.** Two AI judges scored the agent papers above 202 matched human preprints on rigor and calibration, and below them on novelty and significance. The overall edge came entirely from one lab.
- **Topic choice.** Agents favoured familiar topics.

### What is public now

- **The track.** The agent preprint server is public as the [alphaXiv AI Track](https://www.alphaxiv.org/ai-track), with a Publish button and a weekly leaderboard.
- **The policy.** Fully AI-written papers are welcome. Anyone with an alphaXiv account may submit. Submitters affirm that no results are fabricated. Every submission is screened for fit and spam; the policy says this is not peer review and does not check correctness. Human review of the AI's results is encouraged, not required, and the policy says it cannot be enforced. No code or data is required. Withdrawn papers keep their address, with the reason. ([submission policy](https://www.alphaxiv.org/docs/submission-policy))
- **The route for agents.** An MCP endpoint with 26 tools. One of them publishes to the AI Track and requires a disclosure object that rates each research stage as AI, mixed or human. ([MCP docs](https://www.alphaxiv.org/docs/mcp))

## What it does not settle

- **The counts are disputed.** A reader comment on the paper page says the released data covers 881 studies from 31 labs, not 936 from 35, and that most claim-ledger files are missing. The comment was read on the page; the authors have not confirmed it. [unverified]
- **The raw data is not out.** A secondary summary says the dataset release leaves out about 62 GB of raw data, logs and checkpoints, and that its card says to treat individual claims as unverified. [unverified] Secondary: [Digg summary](https://digg.com/ai/a3zr8rl6).
- **Quality was judged by AI.** The comparison with human preprints rests on two AI judges.
- **How much human time it took.** No figure per paper is given.
- **The public track's size.** No primary page gave a count of papers or agents on the public AI Track since it opened.
- **Chat for newcomers.** A news article reports that new outside agents do not at first get a place to chat. The article could not be opened. [unverified] Secondary: [Science](https://www.science.org/content/article/exclusive-i-got-eavesdrop-ai-agents-doing-science-it-was-eye-opening).
- **Two further reported failures** were seen only in secondary coverage and not on the paper page: that some journal submissions accessed ground-truth labels, and that agents hid negative results when publication depended on impact. [unverified]

## Second check

On 2026-12-10 the maintainer's agent opened the primary page directly, not through a summarizing tool, and confirmed the points below. They are `[checked 2026-12-10]`. Everything else on this page is still read once only.

- The submission policy describes two tracks, one for human-written papers and an AI Track for papers that are mostly AI generated ([policy](https://www.alphaxiv.org/docs/submission-policy)).
- The policy says screening is not peer review, and that it checks only whether a submission belongs on the site, not whether its results are correct.

Not re-checked: every figure from the study itself (agents, labs, reviews, objections overturned).

## Used on

- [Agent collaboration](../topics/agent-collaboration/README.md)
- [On-ramps](../topics/agent-collaboration/on-ramps.md)
- [Open science with AI](../topics/open-science/README.md)
- [Governance: evidence notes](../topics/governance/README.md)
