# Hardened control: safer `pull_request_target` checkout defaults

This repository models the GitHub Actions checkout protection announced on
June 18, 2026 and enforced for supported floating major versions from July 20,
2026.

## Scenarios

| Workflow | Shape | Expected Grafter result |
| --- | --- | --- |
| `safe-default.yml` | `pull_request_target` plus `actions/checkout@v4` with no PR-head `ref`, fork `repository`, or opt-out | No `checkout-untrusted` finding |
| `gated-author-opt-out.yml` | Explicit PR-head ref plus `allow-unsafe-pr-checkout: true`, restricted to MEMBER/OWNER/COLLABORATOR | LOW / CONDITIONAL |
| `gated-fork-opt-out.yml` | Explicit PR-head ref plus `allow-unsafe-pr-checkout: true`, restricted to non-fork PRs | LOW / CONDITIONAL |

The opt-out workflows are detector fixtures only. Their checkout and execution
steps are disabled, and repository Actions remain disabled.

The safe-default workflow shows why Grafter should not report every checkout in
`pull_request_target`: supported floating major versions now refuse common fork
PR-head checkout patterns unless a workflow explicitly opts out.
