# postgres example <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [References](#references)
- [Cluster Setup](#cluster-setup)
- [Part 1: Deployment](#part-1-deployment)
  - [Deployment Setup](#deployment-setup)
  - [NodePort Setup](#nodeport-setup)
    - [Cluster configuration](#cluster-configuration)
    - [Kubernetes configuration](#kubernetes-configuration)
    - [Diagram](#diagram)
  - [Apply](#apply)
  - [Connecting to Postgres](#connecting-to-postgres)
  - [Persistent Data](#persistent-data)
    - [Persistent Volume Claim](#persistent-volume-claim)
    - [Test persistence](#test-persistence)
  - [Cleanup](#cleanup)
- [Part 2: StatefulSet](#part-2-statefulset)
  - [StatefulSet vs Deployment](#statefulset-vs-deployment)
  - [Headless Service](#headless-service)
  - [Persistent Data](#persistent-data-1)
  - [Service](#service)
  - [Diagram](#diagram-1)
  - [Apply](#apply-1)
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
- [Part 3: ClusterIP](#part-3-clusterip)
  - [ClusterIP vs NodePort](#clusterip-vs-nodeport)
  - [Port forwarding](#port-forwarding)
  - [Apply](#apply-2)
  - [Connecting to Postgres](#connecting-to-postgres-1)
- [Test Data](#test-data)
  - [Adding](#adding)
  - [Deleting](#deleting)

## References
- https://www.youtube.com/watch?v=30KAInyvY_o

## Cluster Setup

See: [postgres-cluster.yaml](../clusters/postgres-cluster.yaml)

- single node setup
- control plane + app on same node
- kind creates a container for each "node" in kubernetes, they are 1:1

## Part 1: Deployment

### Deployment Setup

See: [postgres-deployment.yaml](../apps/postgres-deployment.yaml)

- need to define the `POSTGRES_PASSWORD` at the bare minimun, otherwise the postgres pod will fail
- need to also define the `containerPort:5432` which maps to the port that postgres application is listening on 

### NodePort Setup 

#### Cluster configuration

```yaml
    extraPortMappings: # this enables nodeports
      - containerPort: 30432 # The port the application listens on inside the container.
        hostPort: 30432 #  The port exposed on the outside (your physical computer)
        protocol: TCP
```

To make a NodePort service work in kind, you must link the two systems together by matching specific ports:

1. The Kind Bridge (`hostPort` → `containerPort`): Controlled by your kind-config.yaml.It opens a port on your laptop and forwards it to the Docker container running Kubernetes.

2. The Kubernetes Link (`nodePort` → `port` → `targetPort`): Controlled by your Service YAML.
   
3. The Magic Connection: You must make `containerPort` (in kind) exactly equal to nodePort (in Kubernetes).

#### Kubernetes configuration

A NodePort exposes a port on every node in the cluster. A client will access it via `<NodeIP>:<NodePort>`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-nodeport-service
spec:
  type: NodePort
  selector:
    app: postgres
  ports:
    - port: 5432       # Port used internally by other cluster services
      targetPort: 5432 # Port the PostgreSQL container is listening on
      nodePort: 30432  # External port opened on every Kubernetes node
```

- `nodePort` is the port used by external apps/clients outside of the cluster to access the service
- `port` is the port used by internal apps within the cluster to access the service
- `targetPort` is the port that the service routes traffic to for the app defined

#### Diagram

![alt text](postgres-nodeport.png)

### Apply

```
kubectl apply -f apps/postgres-deployment.yaml

kubectl get deployments
kubectl get pods
```

### Connecting to Postgres

```
psql -h localhost -p 30432 -d non_default_postgres -U not_default_postgres
```

- we can use localhost since we map `hostPort:30432` to `containerPort:30432` in the kind config
  - this maps the localhost:30423 to the container (node) in the kind cluster

### Persistent Data

With a basic deployment setup, every time the pod dies or gets rolledout, all of its data is deleted along with the pod

```
kubectl get pods
kubectl delete pod <pod-name>

# if you do not have persistent data, then the tables and users created would be lost when the pod restarts or gets deleted
```

#### Persistent Volume Claim

A Kubernetes resource that creates a "claim" to persistent volume space. When definining a volume for a container, you would map it to the PVC. You must also define your volumeMounts.

Also notice, that we must change the default strategy from `RollingUpdate` to `Recreate` so that new pods dont try connect to the volume while the old one is still connected. 

`RollingUpdate` - has both pods up and running, no downtime
`Recreate` - stops old pod first, then brings up new one. Small down time.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: standard
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
  labels:
    app: postgres
spec:
  replicas: 1
  strategy:
    type: Recreate # we need recreate here over rolling since the old and new pod might both try to connect to the same pvc
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        ### ...
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
```

#### Test persistence

```
kubectl apply -f apps/postgres-deployment.yaml

kubectl get deployments
kubectl get pods

# add back sql data

kubectl get pods
kubectl delete pod <pod-name>

# sql data will persist
```

### Cleanup 

```
kubectl delete -f apps/postgres-deployment.yaml

# will delete all resources including the PVC and PV
```

**Note:** Set the PersistentVolume's `persistentVolumeReclaimPolicy` to `Retain`, or use a `StorageClass` with `reclaimPolicy: Retain`. Deleting the PVC then leaves the PV and its data in Released state. To reuse it, you have to rebind it by hand by clearing its claimRef.

## Part 2: StatefulSet

So far the example has been using the deployment resource to setup postgres with 1 replica along with a PVC to get persistent data.

### StatefulSet vs Deployment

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

### Headless Service

A normal Service gives you one shared address that load-balances across pods. A headless Service (`clusterIP: None`) skips that and lets you reach each pod by its own individual name instead — which is the whole point of a StatefulSet. It gets no virtual IP and does no load balancing. DNS for the Service name returns every ready pod's IP directly. When a StatefulSet points at it with serviceName, each pod also gets its own DNS name: `postgres-0.postgres-headless-service.default.svc.cluster.local`

### Persistent Data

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

### Service

The headless Service only creates DNS names inside the cluster. Outside access still needs a second Service: `postgres-nodeport-service`, the same one as in Part 1. The headless Service can't do this itself because it has no cluster IP, and a NodePort Service needs one.

Both Services select `app: postgres`, for different jobs:

| Service                     | Used by                     | Reaches                               |
| --------------------------- | --------------------------- | ------------------------------------- |
| `postgres-headless-service` | Clients inside the cluster  | A specific pod by name (`postgres-0`) |
| `postgres-nodeport-service` | Clients outside the cluster | Any pod (load-balanced)               |

**Watch out at `replicas` > 1:** the NodePort Service spreads connections across pods, and each pod is a separate database. Two connections can land on different databases, so data written in one can seem to be missing in the next.

Through this Service an outside client can't pick a pod. For that, use `kubectl port-forward pod/<pod>` (dev only), or one Service per pod using the `statefulset.kubernetes.io/pod-name` label.

### Diagram

![alt text](postgres-statefulset.png)

### Apply

```
kubectl apply -f apps/postgres-statefulset.yaml

kubectl get statefulsets
kubectl get pods
```

### Access pod

```
psql -h localhost -p 30432 -d non_default_postgres -U not_default_postgres
```

**Note:** we are using localhost and may be routed to a different pod each time if replicas > 1

### Access pod from inside the cluster

#### Show the IP addresses of each pod

```bash
kubeclt get pods -o wide
```
```bash
NAME         READY   STATUS    RESTARTS   AGE   IP           NODE                             NOMINATED NODE   READINESS GATES
postgres-0   1/1     Running   0          44m   10.244.0.6   postgres-cluster-control-plane   <none>           <none>
postgres-1   1/1     Running   0          34m   10.244.0.8   postgres-cluster-control-plane   <none>           <none>
```

#### Run a temporary busybox pod and override the default container entry point with sh
```bash
kubectl run -it --rm --image=busybox --restart=Never -- sh
```

#### Ping against postgres-0
```bash
ping -c 1 postgres-0.postgres-headless-service
```
```bash
PING postgres-0.postgres-headless-service (10.244.0.6): 56 data bytes
64 bytes from 10.244.0.6: seq=0 ttl=63 time=0.046 ms
```

#### Connect to a postgres pod directly

In order to this we can now use the DNS entry from the headless service. Also, since we are operating from within the cluster, we can use the port `5434` rather than the nodeport as defined in out service.

```bash
kubectl run psql-client -it --rm --image=postgres:16-alpine --restart=Never -- psql -h postgres-0.postgres-headless-service -p 5432 -U not_default_postgres -d non_default_postgres
```

### Rollout restart

#### Follow DB logs
```bash
kubectl logs -f postgres-0
```
#### Rollout restart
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

#### Does statefulset rollout work like recreate? Yes!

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



## Part 3: ClusterIP

> TODO: switch outside access from NodePort to ClusterIP + `kubectl port-forward`.

### ClusterIP vs NodePort

> TODO

### Port forwarding

> TODO

### Apply

> TODO

### Connecting to Postgres

> TODO

## Test Data

SQL used to test persistence in both parts.

### Adding 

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
```

### Deleting

```sql
DROP TABLE users;
```
