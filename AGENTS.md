# AGENTS.md

Instructions for coding agents. Humans and agents follow the same rules in
[`CONTRIBUTING.md`](CONTRIBUTING.md); this file only adds what an agent needs.

- Run `scripts/gate.sh` from the repository root before proposing a change.
- Do not change or delete a test to make the gate pass.
- Never put a secret, credential, or customer payload in the repository or in
  a prompt.
- One task, one branch, one pull request.

## Production changes

Before changing anything that reaches production or the people who use
it, read and follow plenigon/infra's
[production change rules](https://github.com/plenigon/infra/blob/main/docs/production-changes.md).
For this repository that means:

- Every change goes through a pull request, and nothing merges without the
  full gate passing on its exact tip.
