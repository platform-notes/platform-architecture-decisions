# ADR-0002: Validate Kubernetes manifests in CI with kubeconform, read-only and version-pinned

- Status: Accepted
- Date: 2026-12-14
- Evidence: the `Validate Kubernetes manifests` workflow in [kubernetes-from-scratch](https://github.com/platform-notes/kubernetes-from-scratch) (`.github/workflows/validate-manifests.yml`), running on every pull request

## Context

Pull requests change YAML that readers will apply to real clusters. We need a fast check that catches schema errors without giving CI any cluster credentials. Kubernetes API schemas change between versions, so an unpinned validator can start failing, or passing, with no change in the repository.

## Decision

A GitHub Actions workflow runs on every pull request with `permissions: contents: read`. It runs kubeconform in `-strict` mode against Kubernetes 1.35.0 schemas. The validator image is pinned by digest, the schema repository by commit, and third-party actions by commit SHA.

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| kubeconform (chosen) | No cluster needed. Fast. Strict. Pinnable | Schema only. It does not catch semantic problems such as selectors that match nothing or failing probes |
| `kubectl apply --dry-run=server` on a kind cluster | Closer to real API behavior and admission | Slower. Needs a cluster in CI. More moving parts |
| kubeval | Familiar | Unmaintained |
| No CI check | Zero cost | Broken labs reach readers |
| Policy checks (Kyverno CLI, Trivy config) | Catch insecure settings | More scope. Better as a separate ADR |

## Trade-offs

We accept that semantic errors are only found when the lab is run by hand. In exchange CI is cheap, deterministic and has no credentials to leak.

## Consequences

- Positive: least-privilege workflow. Reproducible results. The check name carries the Kubernetes version.
- Negative: bumping the Kubernetes version means changing the check name, the pinned schema commit and the branch protection rule together.
- Review trigger: the first lab bug that kubeconform passed but a cluster rejected. Then add a kind-based dry-run job.

## References

- kubeconform documentation.
- GitHub documentation: security hardening for GitHub Actions (pin actions to a full commit SHA).
