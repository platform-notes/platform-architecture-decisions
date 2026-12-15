# ADR-0004: Upgrade the control plane one minor version at a time, with a tested rollback path

- Status: Proposed
- Date: 2026-12-14
- Evidence: none yet. To be exercised on a kubeadm cluster in a lab. Depends on [ADR-0003](0003-etcd-restore-into-new-data-dir-with-proof.md).

## Context

A kubeadm cluster is upgraded by hand: control plane first, then each node. kubeadm supports upgrading one minor version at a time. A failed upgrade is only survivable if state can be recovered, and kubeadm has no downgrade command. A rollback therefore means returning to a known-good etcd snapshot and the previous component versions, so it must be rehearsed before it is needed.

## Decision

1. Before touching anything: take an etcd snapshot and prove the restore as in ADR-0003. Record the current versions of kubeadm, kubelet and kubectl.
2. Read the release notes and the version skew policy for the target version.
3. Upgrade one minor version at a time. Control plane node(s) first with `kubeadm upgrade plan` and `kubeadm upgrade apply`, then kubelet and kubectl on that node.
4. Upgrade worker nodes one at a time: `kubectl drain`, upgrade packages, `kubeadm upgrade node`, restart kubelet, `kubectl uncordon`. Check workload health between nodes.
5. Define the rollback trigger up front (for example: API server not Ready after N minutes, or a failing readiness check on a canary workload) and the rollback procedure: restore the snapshot into a new directory, reinstall the previous package versions, restore the previous static Pod manifests.

kubeadm keeps backups of the static Pod manifests and the etcd data directory during `upgrade apply` and attempts an automatic rollback if a control plane component fails to come up. Treat that as a safety net, not as the plan. Verify the exact behavior against the documentation for the version in use.

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| In-place, one minor at a time (chosen) | Supported path. No extra capacity | Rollback is manual and partial |
| Replace nodes (new node pool, drain the old one) | Easy to abandon the new pool | Needs spare capacity and automation. Control plane still needs the in-place path |
| Blue/green cluster | Cleanest rollback | Doubles cost and requires workload migration and traffic switching |
| Skip minor versions | Fewer maintenance windows | Not supported by kubeadm |
| Stay on an old version | No risk now | Falls out of the support window. Security fixes stop |

## Trade-offs

We accept a slower cadence (one minor at a time) and manual rollback in exchange for staying on the supported path with no extra infrastructure. This fits a lab. A production fleet may justify blue/green for the control plane.

## Consequences

- Positive: a written, rehearsed rollback and an explicit trigger turn "upgrade day" into a procedure.
- Negative: rollback after workloads have written new state loses that state back to the snapshot time (the RPO of this procedure equals the snapshot age).
- Review trigger: a rehearsed rollback in a lab takes longer than the maintenance window, or fails. Then evaluate blue/green or node replacement.

## References

- Kubernetes documentation: upgrading kubeadm clusters, and version skew policy.
