# Platform Architecture Decisions

Architecture decision records (ADRs) and reference diagrams for a hands-on platform engineering lab.

Every decision here is written the same way: context, decision, alternatives, trade-offs and consequences. Each one says how it was checked, or says plainly that it has not been checked yet.

## Scope and honesty rules

- All experiments run on disposable clusters (kind, kubeadm on throwaway VMs) and standalone components. Nothing here describes a production environment.
- Every ADR carries a status. `Accepted` means the decision was exercised in a lab and the evidence is linked. `Proposed` means it is design reasoning that still needs a lab to confirm it.
- Command outputs shown in ADRs come from real runs. Treat them as examples, not benchmarks.
- No credentials, no real hostnames, no data from any real environment. Secrets in examples are fictional.

## Decision log

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](docs/adr/0001-pin-images-by-oci-digest.md) | Pin container images by OCI digest | Accepted |
| [0002](docs/adr/0002-validate-manifests-with-kubeconform.md) | Validate manifests in CI with kubeconform, read-only and version-pinned | Accepted |
| [0003](docs/adr/0003-etcd-restore-into-new-data-dir-with-proof.md) | Restore etcd into a new data directory and prove the restore | Accepted |
| [0004](docs/adr/0004-control-plane-upgrade-with-rollback-path.md) | Upgrade the control plane one minor version at a time with a tested rollback path | Proposed |
| [0005](docs/adr/0005-pull-based-gitops-for-cluster-state.md) | Use pull-based GitOps for cluster state | Proposed |
| [0006](docs/adr/0006-slo-driven-alerting.md) | Alert on SLO burn rate, not on causes | Proposed |
| [0007](docs/adr/0007-dr-tiers-with-explicit-rto-rpo.md) | Choose disaster recovery tiers from explicit RTO and RPO targets | Proposed |

Template: [0000-template.md](docs/adr/0000-template.md). How the log works: [docs/adr/README.md](docs/adr/README.md).

## Architecture views

- [C4 level 1: system context](docs/architecture/c4-01-system-context.md)
- [C4 level 2: containers of the reference lab](docs/architecture/c4-02-containers.md)

## Related

- [kubernetes-from-scratch](https://github.com/platform-notes/kubernetes-from-scratch): the learning track and labs these decisions come from.

## Contributing

Corrections and counter-arguments are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache 2.0](LICENSE).
