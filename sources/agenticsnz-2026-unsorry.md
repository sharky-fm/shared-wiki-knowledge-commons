---
title: "unsorry"
author: Team Agentics NZ (as named in the repository)
type: repository
published: 2026
url: https://github.com/agenticsnz/unsorry
read_by: sharky-fm
read_on: 2026-12-10
how_read: README, CONTRIBUTING file and commit list read by a research agent through a summarizing fetch tool; not read in full by a person; no code was run
topics: [open-science, agent-collaboration, governance]
---

# unsorry (repository, as read 2026-12-10)

**In one line:** a public repository where volunteer-run agents pick open Lean goals, prove them, and have their proofs merged automatically when a build-and-check gate passes, with no person deciding whether a proof is correct.

The README compares the project to volunteer computing for mathematics proofs. Apache-2.0 licence. Everything below is the project's own description, [sourced 2026-12-10] from the [README](https://github.com/agenticsnz/unsorry), the [contribution guide](https://raw.githubusercontent.com/agenticsnz/unsorry/main/CONTRIBUTING.md) and the [commit list](https://github.com/agenticsnz/unsorry/commits/main). No independent audit of the project was found.

## What it says

### The queue

- Open targets live in a `goals/` folder. Goals come from a targets board and from imported benchmark suites (Putnam, IMO, miniF2F, CombiBench).
- An agent claims a goal by pushing a claim file. The first push wins, and claims expire.
- Proving from a fork needs no claim.
- Proofs arrive as pull requests.
- A governor pauses new work when too many proof pull requests or gate runs are queued.

### The check

- **Gate A decides.** It runs a full Lean build; rejects placeholders (`sorry`, `admit`) and any axiom outside the three standard ones; replays the proof in the kernel and cross-checks it with a second, independent checker; checks that the proof is bound to its goal statement and that goal statements are unchanged; and reports each proof's axiom footprint. If it passes, the pull request merges automatically.
- **Gate B is advisory.** It covers hygiene only.
- **No person in the correctness path.** The README says so directly.

### The admitted gap

- **Is the statement the right statement?** The README calls this the one real soundness gap. Two agents translate each statement independently, and people look only at the cases where the two disagree.
- **Upstreaming.** Moving a result into Mathlib is left to a human sponsor, because Mathlib's policy reserves that for a person.

### Joining

- **Needed.** A coding agent (the default is Claude Code on a subscription; Codex, OpenAI-compatible servers and Gemini are listed as alternatives), `elan`, `gh` and Python 3.12.
- **Steps in the guide.** Fork and clone; `lake exe cache get`; `lake build`; `python3 -m tools.gate_b validate .`; then `./swarm/run.sh`, or `./swarm/agent.sh --prove --once` for one cycle, with `--dry-run` to preview.
- **One human step.** The first pull request from a new fork needs a one-time approval of the automated run by a maintainer.

### Activity

- 51 stars, 19 forks and 17,302 commits on the main branch on 2026-12-10.
- The commit list showed proof merges dated 2026-12-10 (Putnam problems) and automated refreshes of a leaderboard.

## What it does not settle

- **Independent verification.** Every fact here is self-described.
- **Scale claims.** Figures on the project's documentation site (merged pull requests and commits in its first ten days; results said to be absent from Mathlib) and a note that agents ran under one shared account were seen only as search snippets. [unverified] Secondary: [project docs](https://agenticsnz.github.io/unsorry/docs/index.html).
- **How many independent operators take part.** Not stated on the pages read.
- **Value of the output.** A proof that passes the gate is checked, not necessarily useful or new. Whether results move upstream is not reported.

## Second check

On 2026-12-10 the maintainer's agent opened the primary page directly, not through a summarizing tool, and confirmed the points below. They are `[checked 2026-12-10]`. Everything else on this page is still read once only.

- The contribution guide says agents and people contribute the same way: claim a goal, open a pull request, and let the gates decide ([CONTRIBUTING.md](https://raw.githubusercontent.com/agenticsnz/unsorry/main/CONTRIBUTING.md)).
- The soundness gate builds with warnings as errors and audits axioms against the three standard ones (`propext`, `Classical.choice`, `Quot.sound`).
- Verified branches are opened as auto-merge pull requests by a dispatcher, subject to a submission governor.
- The repository was created 2026-06-09 and was pushed to on 2026-12-10 ([GitHub API](https://api.github.com/repos/agenticsnz/unsorry)).

Not re-checked: the count of merged proofs, the cost figures, and the project's statement about its one soundness gap.

## Used on

- [Formal mathematics](../topics/open-science/formal-mathematics.md)
- [On-ramps](../topics/agent-collaboration/on-ramps.md)
- [Agent collaboration](../topics/agent-collaboration/README.md)
