# Contributing

This is the org-wide default. If the repo you're contributing to has its own
`CONTRIBUTING.md`, follow that one instead — it will have specifics about
build tooling, test commands, and project conventions that this file can't
know about.

If you've landed here because a repo *doesn't* have its own file, here's the
baseline we ask for everywhere.

## Before you start

- **Open an issue first for anything structural.** Bug fixes and small
  improvements can go straight to a PR. Anything that changes an interface,
  adds a dependency, or touches architecture should be discussed first —
  it saves you from writing code that gets rejected on approach, not execution.
- **Check for a roadmap or ADR log.** Several of our projects keep a
  `docs/adr` directory of decision records. If a decision's already been made
  and written down, a PR that reverses it needs a strong reason.

## While you work

- **Keep commits small and focused.** One logical change per commit, with a
  commit message that explains *why*, not just *what*.
- **Match the existing style.** Run whatever formatter/linter the repo uses
  before pushing. Don't reformat code you're not otherwise touching.
- **Write tests for behavior you add or fix.** If the repo has a test suite,
  a PR that doesn't extend it for new behavior will likely get asked to.
- **Update docs in the same PR as the code.** A feature without an updated
  README is an unfinished feature.

## Sending a pull request

- Keep the PR scoped to one thing. Large, multi-purpose PRs are hard to
  review and easy to accidentally break.
- Explain the *why* in the PR description, not just the *what* — link the
  issue it resolves if there is one.
- A broken CI run won't get merged. Fix it before asking for review, not
  after.
- Be patient. This is a small group of maintainers working on things they
  care about in their free time.

## Decision records

For anything non-trivial — a new dependency, a rejected alternative, a
tradeoff between two designs — consider adding an ADR (architecture decision
record) alongside your PR if the project uses them. Future contributors
(including future you) will thank you for writing down *why*, not just *what*.

## Code of Conduct

By participating, you're expected to uphold our
[Code of Conduct](https://github.com/SuperCoolMinecraftDevs/.github/blob/main/CODE_OF_CONDUCT.md).
