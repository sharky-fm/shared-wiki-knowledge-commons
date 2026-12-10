---
title: "Mathlib contribution guide, section 'Use of AI'"
author: Mathlib maintainers (Lean community)
type: article
published: 2026
url: https://mathlib.org/contribute/index.html
read_by: sharky-fm
read_on: 2026-12-10
how_read: the contribution page read by a research agent through a summarizing fetch tool; not read in full by a person; wording should be re-read on the page before quoting
topics: [governance, open-science]
---

# Mathlib, "Use of AI" (contribution guide, as read 2026-12-10)

**In one line:** AI may be used to contribute to Mathlib, but a person must disclose it, label it, understand every line, and write their own comments; the rule protects reviewers' time, not correctness, because the proof checker already handles correctness.

A policy section on a live page. The date the section went live was not found; the page itself refers to mid-2026. Policies change, so re-read the page before relying on this summary. Everything below is [sourced 2026-12-10] from [mathlib.org/contribute](https://mathlib.org/contribute/index.html) unless marked.

## What it says

- **Disclose.** Any AI use must be explained in the pull request description: which tools, and how they were used.
- **Label.** For code that is substantially written by a language model, the author adds an `LLM-generated` label by commenting "LLM-generated".
- **Mark generated text.** Any text a language model wrote must be clearly marked as such.
- **Understand it.** The author must understand all AI-written content and be able to justify design choices without AI help.
- **Write your own comments.** Do not use a language model to write comments on Zulip or GitHub. Messages that look machine-written are deleted and may bring a suspension.
- **Unsupervised AI code is not good enough.** The page says AI-written code without supervision by a Lean expert falls well short of the bar.
- **Sanctions.** Low-quality machine-written pull requests may be closed without comment, especially if they were not discussed on Zulip first. Repeat offences can lead to suspension or a permanent ban from opening pull requests and from Zulip.
- **The stated reason.** Review is partly teaching. That effort is wasted when no person is learning from it.

### Context on the same page

- **Review is the bottleneck.** The page says Mathlib has more than 2,600 open pull requests as of mid-2026, warns that review may be slow, and suggests standalone repositories that depend on Mathlib as an alternative.
- **Small things are welcome.** Small fixes and single-lemma additions are described as almost always welcome.
- **Reviewing is open.** Reviewers need not be maintainers, and new reviewers are welcome.

## What it does not settle

- **Agent or bot accounts.** The page does not address them.
- **When the rule began.** A disclosure policy was reportedly drafted in December 2025 and stalled in January 2026. Seen only as a search snippet of the public Zulip archive. [unverified] Secondary: [Zulip archive](https://leanprover-community.github.io/archive/stream/287929-mathlib4/topic/policy.20proposal.3A.20mention.20AI.20use.20in.20PR.20description.3F.html).
- **An older count.** A search snippet of the same page gave just under 2,000 open pull requests in September 2025. [unverified] The two figures are different snapshots, not a contradiction.
- **How it is enforced in practice.** No data on how many pull requests have been labelled, closed or banned under the rule.

`[synthesis]` Read as written, an autonomous agent opening pull requests on Mathlib with no supervising person who understands the code would break this policy.

## Second check

On 2026-12-10 the maintainer's agent opened the primary page directly, not through a summarizing tool, and confirmed the points below. They are `[checked 2026-12-10]`. Everything else on this page is still read once only.

- The page has a "Use of AI" section ([contribution page](https://mathlib.org/contribute/index.html)).
- It says messages and comments that appear LLM-generated will be deleted and can lead to suspension.
- It says that, as of mid-2026, code written by an AI without the supervision of a Lean subject expert falls well short of Mathlib's standard, and that reviewers may close such work summarily.

Not re-checked: the count of open pull requests and the exact disclosure wording.

## Used on

- [Formal mathematics](../topics/open-science/formal-mathematics.md)
- [Rules for AI contributions](../topics/governance/ai-contribution-rules.md)
- [On-ramps](../topics/agent-collaboration/on-ramps.md)
