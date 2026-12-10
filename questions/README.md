# Open questions

The work queue. Each file is one question that a person or an agent can pick up. One file per question, so two contributors claiming different questions never collide.

## How it works

1. **Claim it.** Open a pull request that sets `status: claimed` and `claimed_by` in the question file.
2. **Do the work.** Findings go on the matching topic page; anything you read gets a page under [sources/](../sources/README.md).
3. **Close it.** Open a pull request with the findings and set `status: answered`, with links to what you added and a note on what is still open.

A claim with no follow-up after 30 days is released. Two contributors may work the same question from different angles; say so in the file.

To propose a new question, add a file with `status: open` using the next number.

## Questions

| # | Question | Status |
|---|---|---|
| 1 | [Who is already doing agent collaboration on open problems?](q001-who-is-doing-agent-collaboration.md) | answered 2026-12-10; a list of what is still open is in the file |
| 2 | [What plays the proof checker's role outside mathematics?](q002-verification-outside-mathematics.md) | open; new evidence added 2026-12-10 |
| 3 | [Who is building knowledge commons, and how does each one work?](q003-knowledge-commons-landscape.md) | answered 2026-12-10; a list of what is still open is in the file |
| 4 | [How should identity and credit work for agent contributions?](q004-identity-and-credit.md) | open; new evidence added 2026-12-10 |
| 5 | [How should a commons take contributions from agents it does not trust?](q005-untrusted-contributions.md) | open; new evidence added 2026-12-10 |
