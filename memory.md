# memory <!-- omit from toc -->

Running log for this repo: decisions made and why, plus concepts covered along the way. Update as the project grows.

## Table of Contents <!-- omit from toc -->
- [Goal \& Working Style](#goal--working-style)
- [Decision Log](#decision-log)
  - [Repo structure](#repo-structure)
  - [Lesson 1: Postgres](#lesson-1-postgres)
  - [Lesson 2: Pod lifecycle \& health](#lesson-2-pod-lifecycle--health)
- [Concepts Learned](#concepts-learned)
  - [Storage](#storage)
  - [Workloads](#workloads)
  - [Networking \& Services](#networking--services)
  - [Postgres on Kubernetes](#postgres-on-kubernetes)

## Goal & Working Style

Learning Kubernetes hands-on using kind, working through a basic postgres deployment as the vehicle and continuing to "proof" it (harden it against realistic failure modes) rather than just getting it running once. Work is split into lessons, each with sub-lessons that change one thing at a time.

Working style: guided, one step at a time. Explain the concept and what needs to change, then I write the YAML myself. No complete/ready-to-paste manifests, no dumping every fix at once — surface one issue, let me act on it, then move to the next. Reviewing config after I've written it is welcome.

## Decision Log

### Repo structure

- **Lessons with sub-lessons** — `lessons/<NN>-<topic>/` per lesson, `<NN><letter>-<topic>/` per sub-lesson (e.g. `01b-statefulset`). Lessons are numbered, sub-lessons lettered, so "1b" reads as lesson 1, step b. Docs are named `README-<folder>.md` instead of plain `README.md`, so editor tabs are distinguishable.
- **Manifest snapshot per sub-lesson** — each sub-lesson keeps its own full `postgres.yaml`, starting as a copy of the previous one. Any step can be rebuilt on its own, and `diff` between folders shows exactly what each step changed.
- **Each lesson owns its kind cluster config** — lesson 1 has `kind-cluster.yaml`; lesson 2 reuses it for now.
- **Q&A in `QA.md`** — general Kubernetes questions, grouped by topic. Only added to when I ask.
- **Test data SQL inline** — the insert SQL is repeated wherever a sub-lesson first connects with `psql`, so steps can be followed top to bottom.

### Lesson 1: Postgres

- **1a: Deployment, not StatefulSet (initial choice)** — started with a Deployment for a single postgres pod. Simpler object, fine for a single non-HA instance.
- **1a: Added a PVC** — original setup had no volume at all; postgres was writing to the pod's ephemeral container filesystem, so any pod delete/restart wiped the database. Added `postgres-pvc` (`ReadWriteOnce`, 1Gi, default `standard` StorageClass) and wired it into the Deployment via `volumes` + `volumeMounts` at `/var/lib/postgresql/data`. Verified: created data, deleted the pod, data survived.
- **1a: `strategy.type: Recreate`** — default Deployment rollout is `RollingUpdate`, which starts the new pod before killing the old one. On a single-node kind cluster both pods land on the same node and can both mount the same RWO volume at once. Tested this directly: a `RollingUpdate` rollout produced a new pod that had to run crash recovery (`database system was not properly shut down`) because the old postgres process hadn't cleanly shut down before the new one grabbed the data directory. Switched to `Recreate` (old pod fully terminates before the new one is created) and re-verified: clean `database system was shut down` log line, no recovery needed.
- **1b: Converted to a StatefulSet — done.** No real data in this environment, so done purely to learn the idiom (the `Recreate` fix had already closed the race condition).
  - Standalone PVC + `volumes` block → `volumeClaimTemplates` (one PVC per replica, `postgres-storage-postgres-0`).
  - Added a headless Service (`postgres-headless-service`, `clusterIP: None`) referenced via `serviceName`. The NodePort Service stayed for outside access; both select `app: postgres`.
  - Dropped `strategy: Recreate` (StatefulSets only have `RollingUpdate`/`OnDelete`). **Verified** with `kubectl rollout restart`: clean `database system is shut down` log line, and `kubectl get pods -w` showed the old `postgres-0` fully terminated before the new one was created.
  - **Verified per-pod DNS** from a temporary pod: `postgres-0.postgres-headless-service` resolves to the pod IP, and `psql` connects on 5432 (container port, not the nodePort).
  - Stays at `replicas: 1` — a StatefulSet does not give Postgres replication/HA on its own; more replicas with the vanilla image are N independent empty databases (needs an operator like CloudNativePG).
- **1c: NodePort → ClusterIP + `kubectl port-forward` — done.** A database's clients are normally inside the cluster, so it shouldn't be exposed on a port on every node.
  - Renamed the Service to `postgres-clusterip-service`. `kubectl apply` doesn't delete objects missing from the file, so the old `postgres-nodeport-service` had to be deleted by hand.
  - Access methods documented: temporary pod + headless DNS, temporary pod + ClusterIP DNS name (not the raw IP, which changes if the Service is recreated), and `kubectl port-forward` from the laptop.
  - **Verified** port-forward to the pod keeps working with the Service deleted: it tunnels through the API server, not the Service.
  - kind's `extraPortMappings` for 30432 is no longer needed by 1c (harmless, left in place).
- **Password still in plaintext** (`POSTGRES_PASSWORD`) in every lesson 1 snapshot. Planned for a Secrets lesson.

### Lesson 2: Pod lifecycle & health

- **Scaffolded, not started.** Sub-lessons: 2a pod lifecycle, 2b readiness probe, 2c liveness probe, 2d startup probe, 2e graceful shutdown.
- **podinfo for 2a–2d, Postgres for 2e** — a single-replica Postgres makes readiness hard to see and is hard to break on purpose. podinfo (`ghcr.io/stefanprodan/podinfo`) is stateless, runs as a 3-replica Deployment, has `/healthz` and `/readyz`, and can be made unready, unhealthy, slow or crashed on demand. Shutdown matters most for something holding data, so 2e goes back to Postgres: `02e-shutdown/postgres.yaml` is a copy of the 1c snapshot.
- **Probes before Secrets** — probes came straight out of the lesson 1 stuck-rollout experiment, so they're next while fresh; Secrets/ConfigMaps (and resource limits) after.

## Concepts Learned

### Storage

- **PV vs PVC** — a PersistentVolume is the actual storage (the parking spot); a PersistentVolumeClaim is a request for storage (the ticket). Pods only ever reference the PVC, never the PV directly — that indirection is what lets the same pod spec work regardless of the underlying storage backend.
- **`WaitForFirstConsumer`** — this cluster's default StorageClass won't bind a PVC to a volume until a pod actually claims it. A PVC sitting `Pending` with nothing consuming it is expected, not broken.
- **`volumeClaimTemplates` is a blueprint** — like `spec.template` is for pods. The StatefulSet controller creates real PVCs from it (`<template>-<statefulset>-<ordinal>`), matched to the pod by the `volumeMounts` name, no `volumes` block needed.
- **PVCs from `volumeClaimTemplates` aren't deleted automatically** on scale-down or StatefulSet deletion. `delete -f` removes a standalone PVC that's in the file, but never template PVCs. Since Kubernetes 1.27, `persistentVolumeClaimRetentionPolicy` can opt into automatic deletion. The `standard` StorageClass uses `reclaimPolicy: Delete`, so deleting a PVC deletes its PV and data.

### Workloads

- **`kubectl rollout restart`** — patches a restart-timestamp annotation onto the pod template, which changes its hash and triggers the same rollout mechanism as any other template edit, following whatever `strategy` is configured.
- **`kubectl apply` doesn't prune** — it creates or updates what's in the file and never deletes objects that were removed from it. Renaming an object creates a new one alongside the old.
- **Deployment → ReplicaSet → Pods** — each pod template version gets its own ReplicaSet; old ones are kept at 0 replicas for `rollout undo`. StatefulSets manage pods directly.
- **`RollingUpdate` vs `Recreate`** — RollingUpdate creates the new pod before killing the old one (zero downtime, but risks two pods touching the same RWO volume on a single-node cluster). Recreate tears down the old pod fully before creating the new one (brief downtime, but no overlap) — the safer default for a single-replica stateful workload.
- **StatefulSet vs Deployment** — stable pod identity (`<name>-<ordinal>`, e.g. `postgres-0`) that persists across restarts/scaling, vs. a Deployment's random hash suffix. Pods are created/scaled one at a time in order by default (`podManagementPolicy: OrderedReady`) — each must be Running and Ready before the next starts; scale-down reverses the order.
- **StatefulSet has no `Recreate` strategy** — `updateStrategy.type` only accepts `RollingUpdate` (default) or `OnDelete`. At `replicas: 1`, `RollingUpdate`'s own ordering guarantee (old pod fully terminated before the new one is created) reproduces what `Recreate` gives a Deployment — via ordering semantics, not an explicit setting.
- **A broken pod can block a StatefulSet rollout** — the controller waits for each pod to be Ready before replacing it. Fixing a bad template doesn't replace a pod created from it. Without a readiness probe it usually recovers by itself: each CrashLoopBackOff retry counts as Ready for a moment (observed: `1/1 Running` then immediately `Terminating`). With a readiness probe it stays stuck until the pod is deleted by hand. `kubectl delete pod` is the fix either way.
- **Without a readiness probe, Ready = "container started"** — Kubernetes doesn't know whether the app actually works. Lesson 2 topic.

### Networking & Services

- **Pod vs container networking** — containers within a pod share one network namespace (one IP, one port space), same as multiple processes on one host. There's no "routing to a container" step inside a pod; whichever process is bound to a port receives traffic there. `containerPort` in YAML is mostly documentation — it doesn't create a routing rule by itself.
- **Service port fields** — `targetPort` (on the Service) routes to the Pod's IP on that port number; it has to match a `containerPort` a container is actually listening on. `nodePort` is opened on every node in the cluster, which is why nodePort values must be unique cluster-wide (a physical one-listener-per-port-per-host constraint, not a selector issue). `selector` is a separate concern — it's how the Service decides which pods' IPs to route to, matched by labels (can match multiple pods, not "the pod"), regardless of which controller created them.
- **Service types are layers** — ClusterIP (virtual IP + DNS name, in-cluster only) → NodePort (ClusterIP + a port on every node) → LoadBalancer (NodePort + an external load balancer). A NodePort Service also has a ClusterIP (`5432:30432/TCP`).
- **kind node = container, not two layers** — unlike Pod → container (a real two-object nesting), a kind "Node" and its backing Docker container are the same object viewed from two vocabularies (Kubernetes calls it a Node, Docker calls it a container). Two nodes in a kind config means two separate Docker containers. Consequently `nodePort` (k8s) and kind's `containerPort` (the target of the `hostPort` mapping) are the same port in the same network namespace — not two ports needing translation.
- **ClusterIP vs headless, step by step** — both start with a DNS lookup. ClusterIP DNS returns the virtual IP, and kube-proxy rewrites each new connection to one pod's `IP:targetPort` (chosen per connection, not per query). Headless DNS returns pod IPs directly and the client connects straight to the pod; the Service is never in the traffic path.
- **StatefulSet requires a headless governing Service** — set via `serviceName`, pointing at a Service with `clusterIP: None`. Each pod gets a DNS name (`postgres-0.<serviceName>.<namespace>.svc.cluster.local`); the StatefulSet sets each pod's `hostname` and `subdomain` to make that work. Nothing runs per pod: CoreDNS serves the records from the Service's EndpointSlice. A headless Service and a regular Service can coexist, selecting the same pods for different jobs.
- **Headless Services don't need `ports`** — `port`/`targetPort` exist to translate traffic to a virtual IP, and headless has none. Ports on a headless Service only feed SRV records and EndpointSlices.
- **Per-pod DNS is in-cluster only** — the laptop's DNS doesn't know cluster names. Outside clients can't pick a specific pod through a load-balancing Service; options are `port-forward pod/<name>`, one Service per pod via the `statefulset.kubernetes.io/pod-name` label, or role-based Services from an operator.
- **DNS search domains** — pods get `<namespace>.svc.cluster.local` in `/etc/resolv.conf`, so `postgres-0.postgres-headless-service` works from the same namespace, but plain `postgres-0` doesn't (the Service name is required as a subdomain).
- **Names are stable, pod IPs aren't** — a recreated pod can get a new IP; its DNS name follows automatically. Clients should use names, not IPs.
- **Service IP range** — split into a static band (lower part, size `min(max(16, addresses / 16), 256)`) preferred for manually set `clusterIP`s, and a dynamic band for automatic ones. kind's `10.96.0.0/16` gives a 256-address static band. `10.96.0.1` (API server) and `10.96.0.10` (kube-dns) sit in it; my Service's `10.96.7.236` was assigned dynamically. Service IPs (`10.96.x`) and pod IPs (`10.244.x`) come from different ranges.
- **kube-dns needs a fixed IP** — the kubelet writes `nameserver 10.96.0.10` into every pod's `resolv.conf` before DNS is available, so the DNS Service's IP can't be dynamic.
- **`kubectl port-forward`** — a temporary tunnel: laptop port → kubectl → API server → kubelet → a port inside one pod's network namespace. No Service, kube-proxy, node port or kind mapping involved. `svc/` and `statefulset/` targets only pick one pod at the start; the tunnel breaks if that pod is deleted, but survives the Service being deleted. Listens on `127.0.0.1` only and uses kubectl credentials (RBAC).
- **ping vs Services** — pinging a pod IP works; pinging a ClusterIP doesn't, because the virtual IP only forwards configured TCP/UDP ports.

### Postgres on Kubernetes

- **`POSTGRES_USER`/`POSTGRES_PASSWORD`/`POSTGRES_DB` only apply on first init** — if the data directory already holds a database, the image logs `Skipping initialization` and ignores them. Removing them from a working pod with existing data changes nothing until the volume is empty again; adding them later doesn't create the user.
- **No password through `port-forward` or `exec`** — those connect from inside the pod, so Postgres sees `127.0.0.1`/local socket, which the image's `pg_hba.conf` trusts. Connections from other pods or the NodePort need a password. RBAC on `pods/portforward` and `pods/exec` is effectively part of database security.
- **Replication is Postgres's job, not Kubernetes'** — one primary plus streaming-replication standbys; async (fast, can lose recent commits) vs sync (no loss, slower writes). Failover and `-rw`/`-ro` Services come from an operator (CloudNativePG, Patroni-based). Two pods can never share one data directory, even with `ReadWriteMany`.
