# C4 level 1: system context

Scope: the learning track as a system. No real people or organizations are named.

```mermaid
C4Context
    title Platform learning track: system context

    Person(reader, "Reader", "Follows chapters and labs on a disposable cluster")
    Person(maintainer, "Maintainer", "Writes labs and ADRs, reviews pull requests")

    System(track, "Learning track and ADRs", "Git repositories: Linux chapters, Kubernetes labs, templates, essays, decision records")
    System_Ext(actions, "GitHub Actions", "Validates manifests on every pull request, read-only")
    System_Ext(cluster, "Disposable Kubernetes cluster", "kind, a playground or a throwaway VM chosen by the reader")
    System_Ext(registry, "Public image registries", "Images referenced by OCI digest")
    System_Ext(docs, "Kubernetes docs and API schemas", "Official documentation and pinned JSON schemas")

    Rel(reader, track, "Reads and clones")
    Rel(reader, cluster, "Applies labs with kubectl")
    Rel(cluster, registry, "Pulls images by digest")
    Rel(maintainer, track, "Opens pull requests")
    Rel(actions, track, "Reads manifests (contents: read)")
    Rel(actions, docs, "Fetches pinned schemas")
    Rel(track, docs, "Links to as reference")
```

Notes

- The repositories never receive cluster credentials ([ADR-0002](../adr/0002-validate-manifests-with-kubeconform.md)).
- Images are pinned by digest ([ADR-0001](../adr/0001-pin-images-by-oci-digest.md)).
