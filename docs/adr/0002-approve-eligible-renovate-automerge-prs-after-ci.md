# ADR-0002: Approve eligible Renovate automerge PRs after CI

## Status

Accepted

## Context

ADR-0001 enables pull-request-based automerge for low-risk Renovate updates.
Those pull requests still need to satisfy repository rules before GitHub can merge them.
If a repository requires pull request approval, Renovate's platform automerge can remain blocked even after CI passes.

Major dependency updates still need human judgment.
The approval automation therefore needs a clear eligibility signal instead of approving every Renovate pull request.

## Decision

Label Renovate pull requests that are eligible for automatic merge with `renovate-automerge`.
After the `Common Lint` workflow succeeds for a pull request, run a separate GitHub Actions workflow that approves only open, non-draft Renovate pull requests carrying that label.

Renovate and GitHub platform-native automerge remain responsible for the actual merge after all repository rules and required checks are satisfied.
Major updates remain human-reviewed because they do not receive the `renovate-automerge` label from the shared preset.

## Consequences

### Pros

- Unblocks low-risk Renovate automerge when an approval rule exists.
- Keeps CI as the gate before an automated approval is submitted.
- Preserves the existing policy that major updates require human review.
- Avoids running pull request code in the privileged approval workflow.

### Cons

- Repositories must allow GitHub Actions to create and approve pull requests for the `GITHUB_TOKEN` approval to work.
- The approval workflow must be kept in sync with the CI workflow name.
- Existing open Renovate PRs may need Renovate to refresh them before the new label appears.

## Alternatives Considered

### Option 1: Approve every Renovate pull request after CI

- Summary:
  Automatically approve any pull request authored by `renovate[bot]` when CI succeeds.

- Reason not adopted:
  This would also approve major dependency updates and weaken the human-review boundary from ADR-0001.

### Option 2: Merge directly from the approval workflow

- Summary:
  Have the approval workflow call `gh pr merge --auto --squash` after approving the pull request.

- Reason not adopted:
  Renovate already configures platform-native automerge for eligible updates, so duplicating merge control in the workflow adds another source of policy drift.

### Option 3: Keep only Renovate platform automerge

- Summary:
  Rely on Renovate's automerge configuration without adding an approval workflow.

- Reason not adopted:
  Repositories that require pull request approval can leave eligible Renovate PRs stuck after CI passes.

## Links

- [ADR-0001: Adopt low-risk Renovate automerge](0001-adopt-low-risk-renovate-automerge.md)
- [Renovate automerge documentation](https://docs.renovatebot.com/key-concepts/automerge/)
- [Renovate configuration options](https://docs.renovatebot.com/configuration-options/)
- [GitHub Actions workflow permissions](https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)
