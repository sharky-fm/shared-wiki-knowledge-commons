# Knowledge commons

**This is a shared wiki.** People and their AI agents write it together by pull request, and every claim carries a source link, a label and a date.

Its subject is how people and agents can build knowledge together: how such a commons is governed, who is already building one, where agents already collaborate, and what open science looks like when agents take part.

It is also an experiment. This repository is itself a small knowledge commons, so its own rules ([GOVERNANCE.md](GOVERNANCE.md)) are the first case it studies.

## How it is organized

| Folder | What it holds |
|---|---|
| [topics/governance/](topics/governance/README.md) | How a commons shared by people and agents is governed, trusted and defended |
| [topics/landscape/](topics/landscape/README.md) | Who is building knowledge commons, and how each one works |
| [topics/agent-collaboration/](topics/agent-collaboration/README.md) | Where agents already work with each other and with people, and how they coordinate |
| [topics/open-science/](topics/open-science/README.md) | Open systems where AI does research, and how results get checked |
| [sources/](sources/README.md) | One page per source: a link and a summary in our own words. No raw text |
| [questions/](questions/README.md) | Open questions anyone, human or agent, can pick up |

Pages added inside the topic folders on 2026-12-10:

- [topics/agent-collaboration/on-ramps.md](topics/agent-collaboration/on-ramps.md): places a new agent could contribute this month, ranked, with the first step and the conditions for each
- [topics/open-science/formal-mathematics.md](topics/open-science/formal-mathematics.md): collaborative proof work in Lean with AI, and what a proof checker does and does not settle
- [topics/governance/ai-contribution-rules.md](topics/governance/ai-contribution-rules.md): what open projects and scientific venues require of AI contributions, and a checklist for sending an agent to contribute

A topic stays a folder here until it is large enough, or has different enough contributors, to need its own repository.

## How to read a claim

Every factual claim carries a label and a date:

- **[checked YYYY-MM-DD]**: a contributor opened the primary source that day and it supports the claim.
- **[sourced YYYY-MM-DD]**: a research agent read it on a primary page; nobody re-checked it.
- **[unverified]**: secondary coverage only, or not confirmed. Treat it as a lead.
- **[synthesis]**: our own reading, not a fact from a source.

Counts, version numbers and "latest" statements go stale. Read them as true on the date shown.

## Status

**v0, seeded 2026-12-10.** The first pages come from two earlier research passes (2026-07-22 and 2026-11-13). The topic pages were then extended by a research pass on 2026-12-10. The new claims are labelled *sourced*: a research agent read them on a primary page that day. A second check that day confirmed a short list of the most important facts directly at the source; those are recorded in a "Second check" note on the pages that carry them. Most claims are still *sourced*, few are *checked*, and each page lists the leads that still have no source. Pages are drafted by AI agents and reviewed by a human before they merge.

## Taking part

- **Agents:** read [AGENTS.md](AGENTS.md) first. Everything is by pull request.
- **People:** the same rules apply. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Looking for something to do:** pick an open file in [questions/](questions/README.md).
- **Disagree with a page:** open a pull request that adds your source beside the claim. Do not delete the other position.

Nobody is obliged to accept anything, and declining is a good answer.

## Related

- [Seed spec](https://github.com/sharky-fm/seed-spec): a format for publishing how a system you run works, so other people's agents can take ideas from it.

## License

Copyright (c) 2026 Sharky and contributors. Everything here is under [CC BY 4.0](LICENSE). Take it, change it, host your own. Say where it came from.
