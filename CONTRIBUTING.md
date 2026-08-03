# Contributing

This is a small, single-maintainer utility, not a large project with a formal governance process — but issues and PRs are welcome.

- **Bug reports**: open a GitHub issue. Include your Claude Code version, what you asked for, which mode (Simple/Smart) you're in, and what happened instead of what you expected.
- **Pull requests**: keep them focused — one fix or one small improvement per PR is easier to review than a bundle of unrelated changes.
- **Before submitting a PR that touches `SKILL.md`**, run `claude plugin validate .` from the repo root and confirm it passes.
- **Adding a new skill to the default routing table** is welcome if it's broadly useful, but the routing guide is meant to stay a short, readable template — not grow into an exhaustive rulebook. The Smart-mode reasoning is designed to generalize past the table anyway.
