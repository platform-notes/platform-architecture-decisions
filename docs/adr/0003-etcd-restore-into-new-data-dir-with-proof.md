# ADR-0003: Restore etcd into a new data directory and prove the restore

- Status: Accepted
- Date: 2026-12-14
- Evidence: real run on 2026-12-13, standalone etcd v3.5.17 (no Kubernetes). Summary below.

## Context

etcd holds all cluster state. Runbooks usually say "take a snapshot", which proves only that a file exists. `etcdutl snapshot status` confirms the file is readable and reports a hash, a revision and a size. It does not show that your data comes back. We need a procedure whose last step is evidence, and a restore that does not destroy the broken state before we understand it.

## Decision

1. Save snapshots with `etcdctl snapshot save` (with the TLS flags on a kubeadm control plane).
2. Restore with `etcdutl snapshot restore <file> --data-dir <NEW directory>`, never over the live data directory.
3. A backup counts as valid only after a read-back: start etcd on the new directory and read keys that are known to have existed, comparing with the expected values.
4. The runbook step has an expected output, not just a command.

```mermaid
flowchart LR
    A[Save snapshot] --> B[Check status<br/>file is readable]
    B --> C[Restore into NEW data dir]
    C --> D[Start etcd on new dir]
    D --> E{Read back known keys<br/>match expected values?}
    E -- yes --> F[Backup is proven]
    E -- no --> G[Backup is a hope: fix before relying on it]
```

Observed in the run (example, not a benchmark):

| Step | Result |
| --- | --- |
| Seed | two keys under `/lab/config` (`feature-flag=on`, `replicas=3`) |
| `etcdutl snapshot status -w table` | hash `c046050a`, revision 3, total keys 8, size 20 kB (the count includes internal keys) |
| Break | `del --prefix` removed 2 keys, then `feature-flag` was set to `off` |
| Restore | `etcdutl snapshot restore ... --data-dir d2` |
| Read back on `d2` | `feature-flag=on`, `replicas=3` |

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| Restore in place over the live directory | Fewest steps | Destroys the evidence of the failure. No way back if the snapshot is bad |
| Trust `snapshot status` as proof | Cheap | Proves readability, not recoverability |
| `etcdctl snapshot restore` | Familiar | Deprecated in etcd 3.5 in favor of `etcdutl` |
| Managed control plane, no etcd access | Nothing to restore by hand | Not available in kubeadm-style labs. Does not remove the need to restore workloads |
| Velero-style resource backup only | Restores objects, not the datastore | Different failure domain. Complements this ADR instead of replacing it |

## Trade-offs

A new directory costs disk space and one extra step on a kubeadm control plane (update the `etcd-data` hostPath in the static Pod manifest). That is cheap compared with losing the failed state.

## Consequences

- Positive: every restore has a verifiable ending, and the previous state stays available for investigation.
- Negative: on a multi-member cluster all members must be restored consistently. This ADR was proven only on a single standalone member.
- Review trigger: running this on a kubeadm control plane in a lab shows a step that differs from the standalone run. Then update this ADR with that evidence.

## References

- etcd documentation: disaster recovery.
- Kubernetes documentation: operating etcd clusters for Kubernetes.
