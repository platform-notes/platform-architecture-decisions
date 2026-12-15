# ADR-0001: Pin container images by OCI digest

- Status: Accepted
- Date: 2026-12-14
- Evidence: lab manifests in [kubernetes-from-scratch](https://github.com/platform-notes/kubernetes-from-scratch) (`01-fundamentals-and-workloads/lab-02-workload-configuration/workload.yaml` uses `name:tag@sha256:<digest>`)

## Context

The labs run on disposable clusters that readers create themselves. A tag such as `nginx:1.28-alpine` is mutable: the same manifest can pull different bytes next month, so a lab that was validated end to end can silently break or change behavior. The labs also teach `securityContext` hardening (non-root user, read-only root filesystem, dropped capabilities), which only holds if the image behavior stays stable.

## Decision

Every image in a lab manifest or template is referenced as `name:tag@sha256:<digest>`. The tag stays for readability. The digest is what the container runtime resolves.

## Alternatives considered

| Option | Pros | Cons |
| --- | --- | --- |
| Tag only | Readable, trivial to update | Mutable. Unreproducible labs, silent drift |
| Digest only | Immutable | Unreadable in a teaching context |
| Tag + digest (chosen) | Readable and immutable. A bump is a reviewable diff | Manual refresh. A digest can point to a single-architecture manifest |
| Private registry mirror | Full control over content | Cost and operations out of scope for a free learning track |

## Trade-offs

We trade automatic patch intake for reproducibility. For a learning track that is the right side of the trade. For a long-lived production workload it is not, unless automated digest bumps are added.

## Consequences

- Positive: reproducible labs. A digest change shows up in review and can be questioned.
- Negative: updates are deliberate work and security patches do not arrive by themselves. Use the multi-architecture index digest, not a per-architecture one, so readers on ARM machines are not broken.
- Review trigger: a pinned image gets a HIGH or CRITICAL CVE, or the number of labs makes manual refresh unsustainable. Then adopt automated digest updates with review.

## References

- Kubernetes documentation: Images, and `imagePullPolicy`.
- OCI image specification: content-addressable digests.
