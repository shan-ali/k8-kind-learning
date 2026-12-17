# 1b StatefulSet <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [StatefulSet vs Deployment](#statefulset-vs-deployment)
- [Headless Service](#headless-service)
- [Service](#service)
- [Persistent Data](#persistent-data)
  - [Test persistence](#test-persistence)
- [Diagram](#diagram)
- [Apply](#apply)
- [Access pod](#access-pod)
- [Access pod from inside the cluster](#access-pod-from-inside-the-cluster)
  - [Show the IP addresses of each pod](#show-the-ip-addresses-of-each-pod)
  - [Run a temporary busybox pod and override the default container entry point with sh](#run-a-temporary-busybox-pod-and-override-the-default-container-entry-point-with-sh)
  - [Ping against postgres-0](#ping-against-postgres-0)
  - [Connect to a postgres pod directly](#connect-to-a-postgres-pod-directly)
- [Rollout restart](#rollout-restart)
  - [Follow DB logs](#follow-db-logs)
  - [Rollout restart](#rollout-restart-1)
  - [Does statefulset rollout work like recreate? Yes!](#does-statefulset-rollout-work-like-recreate-yes)
- [Cleanup](#cleanup)

So far the example has been using the deployment resource to setup postgres with 1 replica along with a PVC to get persistent data.

## StatefulSet vs Deployment

|                 | Deployment                   | StatefulSet                                          |
| --------------- | ---------------------------- | ---------------------------------------------------- |
| Pod names       | Random (`postgres-7d9f-x2k`) | Stable (`postgres-0`)                                |
| Storage         | One shared PVC               | One PVC per pod (`volumeClaimTemplates`)             |
| Pod start order | All at once                  | One at a time, in order                              |
| Update strategy | `RollingUpdate` / `Recreate` | `RollingUpdate` / `OnDelete` (no `Recreate`)         |
| Service         | Any                          | Needs a headless Service (`serviceName`)             |
| Pod DNS         | No                           | `postgres-0.<service>.<namespace>.svc.cluster.local` |

- PVC names: `<template>-<statefulset>-<ordinal>`. Not deleted with the StatefulSet unless `persistentVolumeClaimRetentionPolicy` is set.
- At `replicas: 1`, `RollingUpdate` stops the old pod before starting the new one, the same as `Recreate`.
- `replicas: 2+` gives separate empty databases, not replication. That needs an operator (e.g. CloudNativePG).

## Headless Service

A normal Service gives you one shared address that load-balances across pods. A headless Service (`clusterIP: None`) skips that and lets you reach each pod by its own individual name instead — which is the whole point of a StatefulSet. It gets no virtual IP and does no load balancing. DNS for the Service name returns every ready pod's IP directly. When a StatefulSet points at it with serviceName, each pod also gets its own DNS name: `postgres-0.postgres-headless-service.default.svc.cluster.local`

## Service

The headless Service only creates DNS names inside the cluster. Outside access still needs a second Service: `postgres-nodeport-service`, the same one as in 1a. The headless Service can't do this itself because it has no cluster IP, and a NodePort Service needs one.

Both Services select `app: postgres`, for different jobs:

| Service                     | Used by                     | Reaches                               |
| --------------------------- | --------------------------- | ------------------------------------- |
| `postgres-headless-service` | Clients inside the cluster  | A specific pod by name (`postgres-0`) |
| `postgres-nodeport-service` | Clients outside the cluster | Any pod (load-balanced)               |

**Watch out at `replicas` > 1:** the NodePort Service spreads connections across pods, and each pod is a separate database. Two connections can land on different databases, so data written in one can seem to be missing in the next.

Through this Service an outside client can't pick a pod. For that, use `kubectl port-forward pod/<pod>` (dev only), or one Service per pod using the `statefulset.kubernetes.io/pod-name` label.

## Persistent Data

With a stateful set, you dont need to define the `PersistentVolumeClaim`, instead we will include a `volumeClaimTemplates` as part of the statefulset. The statefulset controller will create a PVC for each pod that is created. If the statefulset is deleted with `kubectl delete` the PVCs will persist unlike a normal deployment. 

```yaml
###
        volumeMounts:
        - name: postgres-storage # must match volumeClaimTemplates.metadata.name
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage # must match volumeMounts.name
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "standard"
      resources:
        requests:
          storage: 1Gi
```

### Test persistence

```
kubectl apply -f postgres.yaml
kubectl get pods
kubectl get pvc   # postgres-storage-postgres-0

# connect (replicas: 1, so the NodePort always reaches postgres-0)
psql -h localhost -p 30432 -d non_default_postgres -U not_default_postgres
```

```sql
CREATE TABLE users (
    id         SERIAL PRIMARY KEY,
    name       TEXT NOT NULL,
    email      TEXT UNIQUE,
    age        INT,
    active     BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now()
);

INSERT INTO users (name, email, age) VALUES ('Alice', 'alice@example.com', 30);

INSERT INTO users (name, email, age) VALUES
    ('Bob',  'bob@example.com',  25),
    ('Cara', 'cara@example.com', 41);

SELECT * FROM users;
\q
```

```
kubectl delete pod postgres-0

# the new pod has the same name and reattaches the same PVC
kubectl get pods
kubectl get pvc

# reconnect and check
psql -h localhost -p 30432 -d non_default_postgres -U not_default_postgres
```

```sql
SELECT * FROM users;
-- sql data will persist
```


## Diagram

![alt text](postgres-statefulset.png)

## Apply

```
kubectl apply -f postgres.yaml

kubectl get statefulsets
kubectl get pods
```

## Access pod

```
psql -h localhost -p 30432 -d non_default_postgres -U not_default_postgres
```

**Note:** we are using localhost and may be routed to a different pod each time if replicas > 1

## Access pod from inside the cluster

### Show the IP addresses of each pod

```bash
kubectl get pods -o wide
```
```bash
NAME         READY   STATUS    RESTARTS   AGE   IP           NODE                             NOMINATED NODE   READINESS GATES
postgres-0   1/1     Running   0          44m   10.244.0.6   postgres-cluster-control-plane   <none>           <none>
postgres-1   1/1     Running   0          34m   10.244.0.8   postgres-cluster-control-plane   <none>           <none>
```

### Run a temporary busybox pod and override the default container entry point with sh
```bash
kubectl run busybox -it --rm --image=busybox --restart=Never -- sh
```

### Ping against postgres-0
```bash
ping -c 1 postgres-0.postgres-headless-service
```
```bash
PING postgres-0.postgres-headless-service (10.244.0.6): 56 data bytes
64 bytes from 10.244.0.6: seq=0 ttl=63 time=0.046 ms
```

### Connect to a postgres pod directly

In order to do this we can now use the DNS entry from the headless service. Also, since we are operating from within the cluster, we can use the port `5432` rather than the nodeport as defined in our service.

```bash
kubectl run psql-client -it --rm --image=postgres:16-alpine --restart=Never -- psql -h postgres-0.postgres-headless-service -p 5432 -U not_default_postgres -d non_default_postgres

SELECT inet_server_addr(); 
# check the ip address of the current db
```

## Rollout restart

### Follow DB logs
```bash
kubectl logs -f postgres-0
```
### Rollout restart
```bash
kubectl rollout restart statefulset postgres
```
```bash
2026-12-14 17:56:53.761 UTC [1] LOG:  received fast shutdown request
2026-12-14 17:56:53.764 UTC [1] LOG:  aborting any active transactions
2026-12-14 17:56:53.764 UTC [101] FATAL:  terminating connection due to administrator command
2026-12-14 17:56:53.764 UTC [94] FATAL:  terminating connection due to administrator command
2026-12-14 17:56:53.764 UTC [90] FATAL:  terminating connection due to administrator command
2026-12-14 17:56:53.767 UTC [1] LOG:  background worker "logical replication launcher" (PID 68) exited with exit code 1
2026-12-14 17:56:53.768 UTC [63] LOG:  shutting down
2026-12-14 17:56:53.771 UTC [63] LOG:  checkpoint starting: shutdown immediate
2026-12-14 17:56:53.785 UTC [63] LOG:  checkpoint complete: wrote 0 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.001 s, sync=0.001 s, total=0.017 s; sync files=0, longest=0.000 s, average=0.000 s; distance=0 kB, estimate=226 kB; lsn=0/1992580, redo lsn=0/1992580
2026-12-14 17:56:53.793 UTC [1] LOG:  database system is shut down
```

### Does statefulset rollout work like recreate? Yes!

```bash
kubectl get pods -w

# NAME         READY   STATUS    RESTARTS   AGE
# postgres-0   1/1     Running   0          46s
# postgres-0   1/1     Terminating   0          49s
# postgres-0   1/1     Terminating   0          49s
# postgres-0   0/1     Completed     0          49s
# postgres-0   0/1     Completed     0          50s
# postgres-0   0/1     Completed     0          50s
# postgres-0   0/1     Pending       0          0s
# postgres-0   0/1     Pending       0          0s
# postgres-0   0/1     ContainerCreating   0          0s
# postgres-0   0/1     ContainerCreating   0          0s
# postgres-0   1/1     Running             0          0s
```

## Cleanup

```bash
# 1. StatefulSet, its pods, and both Services
kubectl delete -f postgres.yaml

# 2. The PVC from volumeClaimTemplates (survives step 1)
kubectl get pvc
kubectl delete pvc postgres-storage-postgres-0

# 3. Leftover temp pods, only if a kubectl run session dropped
kubectl delete pod psql-client busybox --ignore-not-found

# 4. Check nothing is left (only the built-in "kubernetes" Service should remain)
kubectl get statefulsets,pods,svc,pvc,pv
```

---

Previous: [1a Deployment](../01a-deployment/README-01a-deployment.md) | [Lesson overview](../README-01-postgres.md) | Next: [1c ClusterIP](../01c-clusterip/README-01c-clusterip.md)
