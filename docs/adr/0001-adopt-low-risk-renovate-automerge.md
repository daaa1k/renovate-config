# ADR-0001: Adopt low-risk Renovate automerge

## Status

Accepted

## Context

This repository provides the shared Renovate preset used by managed repositories.
Routine dependency update pull requests create review work, but major dependency updates still need human judgment.

The repository governance project enables GitHub auto-merge capability and review-rule bypass for Renovate separately.
This preset controls which Renovate updates are eligible for automatic merge.

## Decision

Enable pull-request-based Renovate automerge for low-risk dependency updates.
Use platform-native automerge so GitHub merges the pull request after repository rules and required checks are satisfied.

Renovate should use squash merge for automatically merged pull requests.
The shared preset enables automerge for minor, patch, pin, pin-digest, digest, and lock-file maintenance updates.
Major updates remain human-reviewed.

## Consequences

### Pros

- Reduces routine dependency-update review work.
- Keeps major updates visible for human review.
- Preserves pull requests as the unit of audit instead of branch-only automerge.
- Keeps automatically merged dependency updates compact in history through squash merge.

### Cons

- Repositories need effective required checks or other safety gates for this to be trustworthy.
- Some non-major updates can still be risky, especially in ecosystems that use `0.x` versions for breaking changes.
- Repository-specific exceptions may still be needed for fragile dependencies.

## Alternatives Considered

### Option 1: Automerge all updates

- Summary:
  Enable automerge for every Renovate update, including major updates.

- Reason not adopted:
  Major updates are more likely to require migration work or human judgment.

### Option 2: Automerge only patch updates

- Summary:
  Limit automerge to patch and lock-file maintenance updates.

- Reason not adopted:
  This would leave many routine minor, pin, and digest updates as manual work even though they are intended to be handled by repository safety gates.

### Option 3: Branch automerge

- Summary:
  Let Renovate push passing updates directly to the base branch without first creating a pull request.

- Reason not adopted:
  Pull requests provide a clearer audit trail and align with repository rulesets that grant Renovate review-rule bypass only for pull request merges.

## Links

- [Renovate automerge documentation](https://docs.renovatebot.com/key-concepts/automerge/)
- [Renovate configuration options](https://docs.renovatebot.com/configuration-options/)
