# ADR-0006: Alert on SLO burn rate, not on causes

- Status: Proposed
- Date: 2026-12-14
- Evidence: none yet. Builds on the essay on observability as decision support in [kubernetes-from-scratch](https://github.com/platform-notes/kubernetes-from-scratch). To be exercised with a demo service, Prometheus and Alertmanager on kind.

## Context

Dashboards and alerts on causes (CPU above a threshold, a Pod restarted) produce noise and miss user-visible failures that have no obvious cause metric. Operators need a signal that answers one question: is the user experience at risk fast enough that a human must act now?

## Decision

For each user journey, define a service level indicator (SLI) as a ratio of good events to valid events, and a service level objective (SLO) over a rolling window. Page on error budget burn rate using two windows (a long one to avoid flapping, a short one so the alert clears quickly). Cause metrics stay on dashboards for diagnosis and do not page.

Illustrative starting point for a 30-day, 99.9% objective: page when the budget burns at 14.4x over 1 hour and 5 minutes (about 2% of the budget in an hour); ticket on slower burns over longer windows. These numbers are a starting point to tune, not a prescription.

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| SLO burn-rate alerts (chosen) | Pages only on user impact. Gives a shared language with product | Needs a good SLI and enough traffic. Harder to start |
| Static thresholds on causes | Easy to write | Noisy. Misses unknown failure modes |
| Black-box probes only | Simple, user-centric | Coverage limited to what is probed. No budget concept |
| Dashboards only, no alerts | Zero noise | Relies on someone watching |

## Trade-offs

We pay setup effort and need to agree on what "good" means in exchange for far fewer, more meaningful pages. Low-traffic services make ratios noisy, so synthetic traffic may be needed.

## Consequences

- Positive: alerts map to user impact, and the error budget gives an explicit input for release and risk decisions.
- Negative: a bad SLI gives false confidence. SLOs need review as usage changes.
- Review trigger: pages that required no action, or incidents with no page. Then fix the SLI before touching thresholds.

## References

- Google SRE book and SRE workbook chapters on SLOs and alerting on SLOs.
