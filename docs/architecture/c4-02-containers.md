# C4 level 2: containers of the reference lab

Status: target architecture for the lab that exercises ADR-0003 to ADR-0007. It is built incrementally on a kind or kubeadm lab cluster. It is not a description of any production system.

```mermaid
C4Container
    title Reference lab cluster: containers

    Person(maintainer, "Maintainer", "Changes manifests in Git")

    System_Boundary(lab, "Disposable lab cluster") {
        Container(cp, "Control plane", "kube-apiserver, scheduler, controller-manager", "Serves the Kubernetes API")
        ContainerDb(etcd, "etcd", "Key-value store", "All cluster state. Snapshot and restore proven in ADR-0003")
        Container(gitops, "GitOps controller", "Argo CD", "Pulls Git and reconciles cluster state (ADR-0005)")
        Container(app, "Demo workload", "Deployment and Service", "Instrumented with SLIs (ADR-0006)")
        Container(mon, "Monitoring", "Prometheus and Alertmanager", "SLO burn-rate alerts (ADR-0006)")
    }

    System_Ext(git, "Git repository", "Source of truth for manifests")
    System_Ext(ci, "CI", "Validates manifests, no cluster credentials (ADR-0002)")
    System_Ext(store, "Backup storage", "Holds etcd snapshots, tier 1 DR (ADR-0007)")

    Rel(maintainer, git, "Pushes changes")
    Rel(ci, git, "Validates pull requests")
    Rel(gitops, git, "Pulls")
    Rel(gitops, cp, "Applies manifests")
    Rel(cp, etcd, "Reads and writes state")
    Rel(mon, app, "Scrapes metrics")
    Rel(etcd, store, "Snapshots to")
```

Why stop at level 2: component diagrams would only restate the Kubernetes documentation. Add level 3 only for a component this repository designs itself.
