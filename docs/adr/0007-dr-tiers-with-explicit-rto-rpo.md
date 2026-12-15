# ADR-0007: Choose disaster recovery tiers from explicit RTO and RPO targets

- Status: Proposed
- Date: 2026-12-14
- Evidence: partial. The restore step of tier 1 is proven in [ADR-0003](0003-etcd-restore-into-new-data-dir-with-proof.md). Its duration has not been measured yet.

## Context

"We have backups" is not a recovery plan. Recovery objectives must be stated before an architecture is chosen, because cost grows steeply as the targets get tighter. Definitions: RTO is how long a service may be down. RPO is how much data (measured in time) may be lost.

## Decision

Classify each workload by its RTO and RPO targets first, then pick the cheapest tier that meets them. Time the restore in a lab and record the real figure next to the target.

| Tier | Pattern | Typical RPO | Typical RTO | Relative cost |
| --- | --- | --- | --- | --- |
| 1 | Backup and restore (etcd snapshot plus resource and volume backups) | Snapshot interval | Hours | Low |
| 2 | Pilot light (minimal copy of the core running elsewhere) | Minutes to hours | Tens of minutes to hours | Medium |
| 3 | Warm standby (scaled-down full copy, data replicated) | Seconds to minutes | Minutes | High |
| 4 | Active-active across failure domains | Near zero | Near zero | Highest, with the most complexity |

These ranges are orientation, not commitments. Real targets come from the business impact of each workload.

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| Tiered by explicit targets (chosen) | Spends money where impact justifies it. Testable | Needs honest classification of workloads |
| One tier for everything | Simple | Overpays for low-value workloads or underprotects critical ones |
| Backups only, no targets | Cheapest | Unknown recovery time. First test is the real incident |
| Multi-region active-active everywhere | Best availability | Cost and complexity. New failure modes |

## Trade-offs

Lower tiers accept longer downtime and data loss to save cost and complexity. The decision is only honest if the restore is rehearsed and timed.

## Consequences

- Positive: every workload has a stated target and a measured result. Gaps become visible numbers.
- Negative: rehearsals cost time. Targets must be revisited when the workload changes.
- Review trigger: a rehearsal misses its RTO or RPO target. Then either raise the tier or relax the target explicitly.

## References

- Cloud provider disaster recovery whitepapers (pilot light and warm standby patterns).
- [ADR-0003](0003-etcd-restore-into-new-data-dir-with-proof.md), [ADR-0004](0004-control-plane-upgrade-with-rollback-path.md).
