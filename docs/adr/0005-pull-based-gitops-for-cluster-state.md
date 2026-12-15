# ADR-0005: Use pull-based GitOps for cluster state

- Status: Proposed
- Date: 2026-12-14
- Evidence: none yet. To be exercised with Argo CD on a kind cluster. Consistent with [ADR-0002](0002-validate-manifests-with-kubeconform.md), where CI already runs with no cluster credentials.

## Context

Cluster state changes through manifests in Git. A push-based pipeline needs credentials to the cluster stored in CI, which widens the blast radius of a CI compromise. It also gives no continuous answer to "does the cluster still match Git?" after the pipeline finishes.

## Decision

A controller inside the cluster (Argo CD in the lab) pulls a Git repository and reconciles the cluster to it. CI validates and merges; it never holds cluster credentials. Drift is detected and reported continuously. Automated self-heal is enabled only for non-critical namespaces at first.

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| Pull-based with Argo CD (chosen) | No cluster credentials in CI. Continuous drift detection. UI for diffs | Controller is a new critical component. Bootstrap problem |
| Pull-based with Flux | Lightweight, Kubernetes-native CRDs | Less visual tooling. Different mental model |
| Push-based `kubectl apply` from CI | Simplest | Credentials in CI. No drift detection |
| Helm releases from CI | Versioned releases | Same credential problem. Drift not reconciled |
| Manual `kubectl apply` | No tooling | No audit trail. Not repeatable |

## Trade-offs

We take on one more component to operate (and a bootstrap step) in exchange for removing cluster credentials from CI and getting drift visibility. For a single disposable lab cluster the extra component is not justified by risk alone, so this decision is mainly about learning the operating model.

## Consequences

- Positive: Git is the audit trail. Rollback is a revert. CI blast radius is smaller.
- Negative: secrets need their own answer (sealed or external secrets), because they cannot live in plain Git. The controller must be backed up and upgraded. Reconciliation loops can mask a manual hotfix during an incident.
- Review trigger: reconcile delays or controller failures cause more incident time than push-based deploys did. Or a team too small to operate the controller.

## References

- Argo CD and Flux documentation. OpenGitOps principles.
