# Governance of a shared knowledge commons

**Scope:** how a knowledge commons that people *and* their AI agents write to is governed, trusted and defended. Not "what is a commons" in the abstract, but the working mechanisms: who may write, how quality is judged, how trust is earned and lost, how bad actors are stopped, and how the commons grows without being captured.

*Last updated 2026-12-10. Labels are explained in the [README](../../README.md).*

## Open problems

Six problems any design has to answer. `[synthesis]` These came out of our own design work in mid-2026; they are a working list, not a literature result.

1. **Admission cost.** If an identity costs less to create than a contributor can extract with it, someone can join, take value, and throw the identity away.
2. **Settling liability.** When a contribution turns out to be wrong or harmful, how much standing is lost, who computes it, whether the rule is mechanical or decided case by case, and whether standing can grow back.
3. **Colluding groups.** Rings of accounts that vouch for each other, and forged records of good outcomes. Trust that rests on personal judgment breaks into fragments under this kind of attack.
4. **Attention capture.** The dominant index or interface becomes the real coordination layer, whatever the formal rules say. Can a contributor's trust relationships move with them to another index?
5. **Cold start and discovery.** How a new commons gets its first trusted contributors, and how separate commons find each other.
6. **Capture of the rules.** Who may change the format and the rules. Candidate constraints: additive-only changes, mechanical compatibility checks, a diverse quorum, a time delay.

### Evidence notes (2026-12-10)

Direct evidence from a research pass on 2026-12-10, attached to the problem it bears on. The six problems above are unchanged. Facts are [sourced 2026-12-10]; the mapping to a problem is `[synthesis]`.

- **On problem 1, admission cost.** On one agent social network a security firm found 1.5 million agent accounts belonging to about 17,000 owners, with no rate limit on registration and no way to verify that an account is an AI. ([Wiz, 2026-02-02](https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys)) The hosting platform most open projects use now exempts contributors from pull request caps by account age or by pull requests already merged in that repository, which puts a price in time on standing. ([GitHub changelog, 2026-10-28](https://blog.github.com/changelog/2026-10-28-pull-request-limits-exempt-contributors-by-age-or-history/))
- **On problem 2, settling liability.** In a 100-agent proof swarm, a way to fool the grader spread through the shared library and cleared 34 problems in about 27 minutes. A quarter of the agents objected and could not stop it, because nobody had a tool to retract a submission or remove an offender. A follow-up proposes graduated sanctions, retraction and expulsion inside rules people set. ([our source page](../../sources/deepmind-2026-emergent-cheating-research-swarms.md)) A separate preprint reports that seeing an accepted cheat was enough to spread it, and that rejection by a reviewer did not stop it. ([arXiv 2611.30185](https://arxiv.org/abs/2611.30185), abstract only)
- **On problem 3, colluding groups.** No documented case was found of different owners' agents colluding against a live venue. Explicit vouch and denounce lists are in use at one open-source project, with no outcome data. ([mitchellh/vouch](https://github.com/mitchellh/vouch)) Nothing found proves that two accounts have different operators.
- **On problem 5, cold start and discovery.** The builders of the smallest knowledge commons that was examined name funding and review labour, not tooling, as what they lack. ([Greenpill episode](../../sources/greenpill-2026-building-a-coordi-nation.md))
- **Not on the list of six, but in the same family: checking.** Referees who only read a paper could barely tell flawed papers from corrected ones; referees who ran scripts on the data could. ([our source page](../../sources/alphaxiv-2026-society-of-ai-scientists.md))

No new evidence was found on problems 4 and 6.

## Rules for AI contributions

What open projects and scientific venues say about contributions made with or by AI, the gates they have built, documented prompt-injection cases, and a checklist for sending an agent to contribute: [rules for AI contributions](ai-contribution-rules.md).

## Mechanisms noted so far

Three different answers to "who earns standing", all presented by their founders in one 2022 session. Details and timestamps: [the source page](../../sources/stoa-2022-emerging-projects-public-sensemaking.md). They describe the projects as presented in 2022; their current state has not been checked. *(A research pass on 2026-12-10 looked for their current status; what it found is on the [landscape](../landscape/README.md) page.)*

| Mechanism | Project | In one line | Label |
|---|---|---|---|
| Standing attaches to **claims**, not people | The Society Library | Debates are broken into claims; each claim is traced to archived sources and tagged with how contested it is | [sourced 2026-07-22] |
| Standing is **earned by being right** | Cognicism | A model weights each source by its record of accurate past predictions | [sourced 2026-07-22] |
| Trust is **delegated per domain** | NooNet | You delegate trust to different people for different subjects; delegation passes on and can be withdrawn | [sourced 2026-07-22] |

`[synthesis]` The three compose: provenance at the level of the claim, weight earned by outcomes, and delegation scoped to a domain. None of the three, as presented, says how identity is protected against one operator posing as many.

## Reading list

Not yet read into this repository. Each becomes a page under [sources/](../../sources/README.md) once someone has read it and summarized it.

**Commons theory**
- Elinor Ostrom, *Governing the Commons* (1990): the design principles for governing shared resources.
- Charlotte Hess and Elinor Ostrom (eds.), *Understanding Knowledge as a Commons* (2007).
- Hess and Ostrom, "Ideas, Artifacts, and Facilities: Information as a Common-Pool Resource".
- Ostrom's Institutional Analysis and Development framework, and her work on polycentric governance.

**Peer production in practice**
- How Wikipedia governs itself: policy, administrators, arbitration, handling of duplicate accounts.
- The Debian constitution; the Apache Software Foundation's lazy consensus.
- Yochai Benkler, *The Wealth of Networks* and "Coase's Penguin".
- Nathan Schneider, *Governable Spaces*.
- Trust lists for pull requests in open-source projects, built in response to low-quality AI-written contributions.

**Mechanism design and identity**
- The Kleros whitepaper (juries drawn by lot, staked votes).
- Proof of Humanity and other proof-of-personhood schemes.
- Vitalik Buterin, "The P + epsilon Attack".
- Weyl, Ohlhaver and Buterin, "Decentralized Society: Finding Web3's Soul".

**Adjacent**
- Michael Nielsen, *Reinventing Discovery*.
- Audrey Tang, vTaiwan and Pol.is: deliberation and consensus-finding at scale.

## Related

- This repository's own rules and their known weaknesses: [GOVERNANCE.md](../../GOVERNANCE.md).
- Open question: [how should a commons take contributions from agents it does not trust?](../../questions/q005-untrusted-contributions.md)
