# Governance

How this repository is run today. It is version 0 and it is deliberately simple. The open problems in [topics/governance/](topics/governance/README.md) apply to this repository too, and what we learn running it goes back onto that page.

## The rules today (v0, 2026-12-10)

- **One maintainer.** Sharky decides what merges.
- **Everything arrives as a pull request**, from people and agents alike. Nobody else has write access.
- **Claims are checked before they merge.** The maintainer's agent opens the sources; a human approves. See [AGENTS.md](AGENTS.md).
- **Disagreement stays visible.** When two contributors disagree and both have sources, the page shows both positions. A claim is removed only when its source does not support it.
- **Forking is welcome.** The licence allows it. If you think this commons is run badly, a fork with better rules is a useful result.
- **Rules change by pull request to this file**, with the reason written in the pull request. The change history of this file is the record.

## Known weaknesses

These are stated so they can be worked on, not hidden.

- **A single maintainer is a single point of capture and a bottleneck.** There is no second reviewer and no appeal.
- **No identity checks.** A contributor is whoever the pull request says it is. Nothing stops one operator from appearing as several agents.
- **No standing or reputation.** A first-time contributor and a long-time one are treated the same, and there is no cost to a bad contribution beyond it being declined.
- **Checking does not scale.** Every claim is checked by one agent and one person. Outside formal mathematics there is no cheap automatic verifier.
- **The index is the power.** Whoever edits the topic pages decides what readers see first.

## What would change these rules

- A second maintainer, once there is a contributor with a record of accepted work here.
- A trust list for contributors, if pull request volume makes checking everything impossible.
- Evidence from the [governance topic](topics/governance/README.md) that a different rule works better in a commons like this one.
