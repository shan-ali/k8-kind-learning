# k8-kind-learning <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Lessons](#lessons)
- [What a cluster is](#what-a-cluster-is)
- [What kind does](#what-kind-does)
- [Useful commands](#useful-commands)
- [Q\&A](#qa)
  - [kubectl](#kubectl)
    - [How do I undo a `kubectl apply`?](#how-do-i-undo-a-kubectl-apply)
    - [How do I keep a PVC when running `delete -f`?](#how-do-i-keep-a-pvc-when-running-delete--f)
    - [`kubectl apply` vs `kubectl rollout`?](#kubectl-apply-vs-kubectl-rollout)
    - [What does `kubectl run -it --rm` do?](#what-does-kubectl-run--it---rm-do)
  - [Workloads](#workloads)
    - [ReplicaSet vs Deployment?](#replicaset-vs-deployment)
    - [`RollingUpdate` (default) vs `Recreate`?](#rollingupdate-default-vs-recreate)
  - [Services \& Networking](#services--networking)
    - [What is a headless Service?](#what-is-a-headless-service)
    - [Does a headless Service create a Service per pod?](#does-a-headless-service-create-a-service-per-pod)
    - [Does a StatefulSet need a NodePort Service too?](#does-a-statefulset-need-a-nodeport-service-too)
    - [How does connecting differ: Deployment vs StatefulSet?](#how-does-connecting-differ-deployment-vs-statefulset)
    - [Can an outside client reach a specific StatefulSet pod?](#can-an-outside-client-reach-a-specific-statefulset-pod)
    - [How do I test a headless Service from inside the cluster?](#how-do-i-test-a-headless-service-from-inside-the-cluster)
  - [Storage](#storage)
    - [PVC vs `volumeClaimTemplates`?](#pvc-vs-volumeclaimtemplates)
  - [Postgres](#postgres)
    - [What are the `psql` connection flags?](#what-are-the-psql-connection-flags)
    - [Can I run a temporary `psql` client pod?](#can-i-run-a-temporary-psql-client-pod)
    - [How do you run multiple Postgres replicas on k8s?](#how-do-you-run-multiple-postgres-replicas-on-k8s)
    - [Interview: "Multiple replicas, how do you keep data consistent?"](#interview-multiple-replicas-how-do-you-keep-data-consistent)

## Lessons

| Lesson | Focus |
| ------ | ----- |
| [1: Postgres](lessons/01-postgres/README.md) | Deployment → StatefulSet, PVCs, NodePort → ClusterIP, headless Services |

## What a cluster is

The set of machines Kubernetes runs on. Each machine is a node. Nodes come in two roles:

- Control plane — the brain. Stores the desired state, makes decisions. Doesn't run your apps.
- Worker — runs your actual containers.

## What kind does

kind = Kubernetes IN Docker. It fakes each node with a Docker container. So a "3-node cluster" is 3 containers on your laptop, and your app containers run inside those containers.

![alt text](img/kind_cluster_nesting_model.png)

## Useful commands

| Command                                             | Use                      | Notes |
| --------------------------------------------------- | ------------------------ | ----- |
| kind create cluster --config kind-config.yaml       | Create Cluster from yaml |       |
| kubectl config get-clusters                         | View Clusters            |       |
| kubectl delete pod <podname>                        | Delete pod               |       |
| kubectl rollout restart deployment/<deploymentname> | Rollout restart          |       |

## Q&A

### kubectl

#### How do I undo a `kubectl apply`?

| Command                                   | Does                        |
| ----------------------------------------- | --------------------------- |
| `kubectl delete -f <file>.yaml`           | Delete everything in a file |
| `kubectl delete statefulset <name>`       | Delete one object           |
| `kubectl rollout undo statefulset/<name>` | Revert to previous revision |

- `delete -f` deletes a standalone PVC defined in the file, and its data with it.
- PVCs from `volumeClaimTemplates` are kept and reattach on re-apply.
  - Full cleanup: `kubectl delete -f <file>.yaml` then `kubectl delete pvc <template>-<statefulset>-<ordinal>`
  - Or automatic: `persistentVolumeClaimRetentionPolicy.whenDeleted: Delete`
- Pods, ReplicaSets and Endpoints are deleted with their owners.
- The `standard` StorageClass uses `reclaimPolicy: Delete`, so deleting the PVC also deletes its PV and data.
- Shared objects (e.g. a Service defined in two files) are deleted too.

#### How do I keep a PVC when running `delete -f`?

- No kubectl "keep" flag (`helm.sh/resource-policy: keep` is Helm only).
- Put the PVC in its own file. `delete -f` only deletes what's in the file.
- Or delete by kind/name: `kubectl delete deployment <name>`
- To keep the data even if the PVC is deleted: PV `persistentVolumeReclaimPolicy: Retain` (PV goes `Released`; rebinding is manual).

#### `kubectl apply` vs `kubectl rollout`?

- `apply`: sends YAML and changes the desired state. A pod template change triggers a rollout.
- `rollout`: manages rollouts and takes no YAML.

| Command            | Does                                     |
| ------------------ | ---------------------------------------- |
| `rollout status`   | Watch progress                           |
| `rollout history`  | List revisions                           |
| `rollout undo`     | Go back a revision (YAML file unchanged) |
| `rollout restart`  | New pods without a YAML change           |
| `rollout pause`    | Batch changes (Deployments only)         |

- The YAML file is the source of truth: after `rollout undo`, the next `apply` brings the change back.

#### What does `kubectl run -it --rm` do?

Starts a throwaway pod with a shell, inside the cluster.

```
kubectl run <name> -it --rm --image=<image> --restart=Never -- <command>
```

| Part                 | Does                                                    |
| -------------------- | ------------------------------------------------------- |
| `kubectl run <name>` | Creates one bare Pod (no Deployment)                    |
| `--image=<image>`    | Container image to run                                  |
| `-i`                 | Keep stdin open (you can type)                          |
| `-t`                 | Allocate a terminal (you get a prompt)                  |
| `--rm`               | Delete the pod when you exit                            |
| `--restart=Never`    | Don't restart the container after it exits              |
| `-- <command>`       | Run this instead of the image's default (e.g. `sh`)     |

- Example: `kubectl run tmp -it --rm --image=busybox --restart=Never -- sh`, then `nslookup <svc>`
- The pod uses cluster DNS, so cluster-only names resolve.
- Leave with `exit` or Ctrl-D. If the session drops, the pod can be left behind: `kubectl delete pod <name>`

### Workloads

#### ReplicaSet vs Deployment?

`Deployment` → owns → `ReplicaSet` → owns → `Pods`

|                  | ReplicaSet                  | Deployment                                    |
| ---------------- | --------------------------- | --------------------------------------------- |
| Job              | Keep N identical pods running | Manage ReplicaSets across versions          |
| Template change  | Ignored by existing pods    | New ReplicaSet created, rollout starts        |
| Rollback         | No                          | `rollout undo` (scales an old ReplicaSet back up) |
| Write it yourself? | Rarely                    | Yes                                           |

- One ReplicaSet per template version. Old ones are kept at 0 replicas for rollback (`revisionHistoryLimit`, default 10).
- Pod name = `<deployment>-<replicaset hash>-<random>`.
- See them: `kubectl get rs`
- StatefulSets manage pods directly (no ReplicaSet).

#### `RollingUpdate` (default) vs `Recreate`?

| Strategy        | Order                                  | Downtime | Risk                                 |
| --------------- | -------------------------------------- | -------- | ------------------------------------ |
| `RollingUpdate` | New pod up, then old pod down          | None     | Old + new run at once (shared RWO PVC) |
| `Recreate`      | All old pods down, then new pods up    | Brief    | None for overlap                     |

- `RollingUpdate` defaults: `maxSurge: 25%` (rounds up), `maxUnavailable: 25%` (rounds down). At `replicas: 1` that's +1 extra pod, 0 unavailable, so new starts before old stops.
- Use `Recreate` for single-replica stateful apps on one volume.
- StatefulSets have no `Recreate`. Their `RollingUpdate` deletes the old pod before creating the new one, one ordinal at a time (highest first).

### Services & Networking

#### What is a headless Service?

A Service with `clusterIP: None`: no virtual IP and no load balancing.

|                      | Normal Service (ClusterIP)       | Headless Service                           |
| -------------------- | -------------------------------- | ------------------------------------------ |
| Service IP           | One virtual IP                   | None                                       |
| `<svc>` DNS returns  | The virtual IP                   | Every ready pod's IP                       |
| Load balancing       | Yes (kube-proxy)                 | No, the client picks                       |
| Per-pod DNS          | No                               | With a StatefulSet: `<pod>.<svc>.<ns>.svc.cluster.local` |

- Used when clients need a specific pod (e.g. the database primary), not any pod.
- A StatefulSet's `serviceName` must point at one.
- `kubectl get svc` shows `CLUSTER-IP` as `None`.

#### Does a headless Service create a Service per pod?

No. One Service object, nothing running per pod.

- Kubernetes keeps an EndpointSlice listing the matching pods' IPs.
- CoreDNS reads it and serves one DNS record per pod.
- The StatefulSet sets each pod's `hostname` (`postgres-0`) and `subdomain` (`serviceName`), which gives the per-pod name.
- kube-proxy ignores headless Services (no IP to route).
- See it: `kubectl get endpointslices -l kubernetes.io/service-name=<svc>`

#### Does a StatefulSet need a NodePort Service too?

Only for access from outside the cluster.

- Headless Service: in-cluster DNS only. Can't be `type: NodePort` (needs a cluster IP).
- Outside access needs a second Service (NodePort), or `kubectl port-forward` with no extra Service.
- Both Services can select the same pods.

#### How does connecting differ: Deployment vs StatefulSet?

| Client runs from        | Deployment                          | StatefulSet                                  |
| ----------------------- | ----------------------------------- | -------------------------------------------- |
| Laptop (kind)           | `localhost:<nodePort>`              | Same                                         |
| Pod → any replica       | `<svc>:<port>` (load-balanced)      | Same                                         |
| Pod → specific replica  | Not possible (pod IPs change)       | `<pod>.<headless-svc>:<containerPort>`       |

- Only the specific-replica row changes. That's what the headless Service adds.

#### Can an outside client reach a specific StatefulSet pod?

Not through the headless Service (cluster DNS only). Options:

| Option                                   | How                                                                 |
| ---------------------------------------- | ------------------------------------------------------------------- |
| `kubectl port-forward pod/<pod> <local>:<pod port>` | Dev/debug only                                           |
| One Service per pod                      | Selector `statefulset.kubernetes.io/pod-name: <pod>` (auto-added label) |
| Role-based Service (operators)           | Selects by role label, e.g. primary vs replica                      |

#### How do I test a headless Service from inside the cluster?

Run from a debug pod: `kubectl run tmp -it --rm --image=nicolaka/netshoot --restart=Never -- bash` (or `busybox:1.28`).

| Command                                  | Expect                                         |
| ---------------------------------------- | ---------------------------------------------- |
| `cat /etc/resolv.conf`                   | Search domains (why short names work)          |
| `nslookup <headless-svc>`                | One IP per ready pod                           |
| `nslookup <normal-svc>`                  | One ClusterIP                                  |
| `nslookup <pod>.<headless-svc>`          | That pod's IP                                  |
| `nslookup <pod>`                         | Fails: needs the Service as a subdomain        |
| `dig +short <headless-svc>`              | Same as nslookup, shorter output (netshoot)    |
| `ping <pod>.<headless-svc>`              | Works: it's a real pod IP                      |
| `ping <normal-svc>`                      | Fails: a ClusterIP is virtual, only forwards TCP/UDP ports |
| `nc -zv <pod>.<headless-svc> <port>`     | Port open on the pod?                          |

- Limit ping: `ping -c 1` (send 1 packet), `-w 1` (stop after 1s total), `-W 1` (wait 1s per reply). Works in busybox too.

Compare with the outside view:

| Command                                                      | Shows               |
| ------------------------------------------------------------ | ------------------- |
| `kubectl get pods -o wide`                                   | Pod IPs             |
| `kubectl get svc`                                            | ClusterIPs (`None` for headless) |
| `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | What DNS returns |

### Storage

#### PVC vs `volumeClaimTemplates`?

`volumeClaimTemplates` is to PVCs what `spec.template` is to pods: a blueprint, not a real object. The StatefulSet creates real PVCs from it.

|                  | Standalone PVC                          | `volumeClaimTemplates`                         |
| ---------------- | --------------------------------------- | ---------------------------------------------- |
| Created by       | You (`kubectl apply`)                   | StatefulSet controller                         |
| How many         | One, shared by every replica            | One per pod                                    |
| Name             | Whatever you set                        | `<template>-<statefulset>-<ordinal>`           |
| Pod references it | `volumes[].persistentVolumeClaim.claimName` | Automatically, by `volumeMounts[].name`   |
| `delete -f`      | Deleted if it's in the file             | Kept (unless `persistentVolumeClaimRetentionPolicy`) |
| Editable later   | Some fields (e.g. size, if StorageClass allows) | Generally immutable on the StatefulSet  |

- Spec fields are the same (`accessModes`, `resources`, `storageClassName`).
- Both end up as normal PVCs: `kubectl get pvc`

### Postgres

#### What are the `psql` connection flags?

| Flag | Means                                   | Default                 |
| ---- | --------------------------------------- | ----------------------- |
| `-h` | Host: hostname or IP of the server      | Local Unix socket       |
| `-p` | Port the server listens on              | `5432`                  |
| `-U` | User                                    | Your OS username        |
| `-d` | Database                                | Same as user            |

- `-h` must resolve from where `psql` runs: `localhost` from the laptop, cluster DNS names only from a pod.

#### Can I run a temporary `psql` client pod?

```
kubectl run <name> -it --rm --image=postgres:16-alpine --restart=Never -- psql -h <host> -p <port> -U <user> -d <db>
```

- Server images include `psql`. `-- psql ...` replaces the default command (which would start a server).
- `-it` lets `psql` prompt for the password. `--env PGPASSWORD=...` also works but leaves it in shell history.
- `SELECT inet_server_addr();` shows the server IP you reached. Compare with `kubectl get pods -o wide`.

#### How do you run multiple Postgres replicas on k8s?

Kubernetes doesn't replicate data. Postgres does, with **one primary** (writes) and **standbys** (read-only copies).

| Postgres mechanism       | What it does                                              |
| ------------------------ | --------------------------------------------------------- |
| Streaming replication    | Standbys replay the primary's WAL. The usual HA setup.    |
| Logical replication      | Copies chosen tables. For migrations/selective sync, not HA. |
| Multi-primary            | Not in core Postgres (third-party extensions only)        |

| Consistency setting                   | Trade-off                                            |
| ------------------------------------- | ---------------------------------------------------- |
| Async (default)                       | Fast. Standbys lag; failover can lose recent commits. |
| Sync (`synchronous_standby_names`)    | No lost commits. Slower writes.                      |
| Sync + `synchronous_commit = remote_apply` | Reads on standbys see the commit too. Slowest.  |

| How to run it on k8s       | Notes                                                            |
| -------------------------- | ---------------------------------------------------------------- |
| DIY StatefulSet            | Standbys clone `postgres-0.<headless-svc>`. No automatic failover. |
| Patroni                    | Leader election + failover (used by Zalando and Crunchy operators) |
| CloudNativePG operator     | Manages pods/PVCs itself (no StatefulSet), failover, `-rw`/`-ro` Services, backups |

- Two pods can't share one data directory, even with a `ReadWriteMany` volume.
- Storage-level replication (Ceph, Longhorn) keeps copies of **one** volume. It doesn't make more database instances.

#### Interview: "Multiple replicas, how do you keep data consistent?"

1. Replication is the database's job, not Kubernetes'. Kubernetes provides identity, storage and DNS.
2. One primary takes writes. Standbys stream WAL from it (streaming replication).
3. Consistency is a trade-off: async (fast, can lose recent commits) vs sync (no loss, slower). Use quorum sync, e.g. `ANY 1 (s1, s2)`.
4. Route by role: a `-rw` Service selects the primary, a `-ro` Service selects standbys.
5. Failover: an operator (CloudNativePG, Patroni) promotes a standby and fences the old primary to prevent split-brain.
6. StatefulSet basics: stable names, one PVC per pod, headless DNS. Spread pods with anti-affinity, add a PodDisruptionBudget.
7. Replication isn't backup: it copies mistakes too. Also archive WAL to object storage for point-in-time recovery.
