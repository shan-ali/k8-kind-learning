# 1c ClusterIP <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [ClusterIP vs NodePort](#clusterip-vs-nodeport)
- [Port forwarding](#port-forwarding)
  - [Enable port forwarding](#enable-port-forwarding)
  - [Connect to the pod](#connect-to-the-pod)
- [Apply](#apply)
- [Connecting to Postgres](#connecting-to-postgres)
  - [Temporary pod + headless service](#temporary-pod--headless-service)
  - [Temporary pod + service (ClusterIP)](#temporary-pod--service-clusterip)
  - [With port forwarding enabled](#with-port-forwarding-enabled)
- [Diagram](#diagram)
- [Cleanup](#cleanup)

Starting point: [postgres.yaml](postgres.yaml) is a copy of the 1b snapshot.

## ClusterIP vs NodePort

ClusterIP based service exposes your pods in the service to the rest of the cluster, not externally. The cluster will dynamically/statically allocate a virtual CLUSTER-IP to the service. The range of IPs are different from pods, and also a small set of lower numbers IPs are chosen for static IP so that there is a reduced risk of conflicts with dynamic ones.

The ClusterIP range is divided, based on the formula min(max(16, cidrSize / 16), 256), described as never less than 16 or more than 256 with a graduated step between them.

Service types are layers, not alternatives:

```
ClusterIP    = virtual IP + DNS name, inside the cluster only
NodePort     = ClusterIP + a port (30000-32767) on every node
LoadBalancer = NodePort  + an external load balancer
```

|                 | ClusterIP                    | NodePort                          |
| --------------- | ---------------------------- | --------------------------------- |
| Reachable from  | Pods in the cluster          | Pods + anything that can reach a node |
| Ports           | `port` → `targetPort`        | `nodePort` → `port` → `targetPort` |
| Laptop access   | `kubectl port-forward`       | `localhost:<nodePort>` (kind needs `extraPortMappings`) |

The 1b NodePort Service already has both. `kubectl get svc` shows a `CLUSTER-IP` and `5432:30432/TCP`:

| Client     | Path                                                                  |
| ---------- | --------------------------------------------------------------------- |
| Laptop     | `localhost:30432` → kind mapping → node:30432 → Service → pod:5432 |
| Pod        | `<service>:5432` → ClusterIP → pod:5432                               |

Why ClusterIP for a database:
- Most clients are apps inside the cluster. They only need the ClusterIP.
- The database isn't exposed on a port on every node.
- No node port to keep unique cluster-wide.
- Outside access is on purpose: `port-forward` for dev, LoadBalancer/Ingress for prod.

## Port forwarding

A temporary tunnel from a laptop port to a port inside one pod, through the API server (like `ssh -L`).

```
psql → localhost:<local-port> → kubectl → API server → kubelet → pod:<remote-port>
```

- No Service, kube-proxy, node port or kind `extraPortMappings` involved. Nothing is created in the cluster.
- `svc/...` or `statefulset/...` targets only pick **one pod** when the tunnel starts. No load balancing, and the tunnel breaks if that pod is deleted.
- Listens on `127.0.0.1` only, and only while the command runs. Uses your kubectl credentials (RBAC).
- Good for dev/debug on any cluster you can reach with kubectl. Not for serving real clients.

kubectl port-forward allows using resource name, such as a pod name, to select a matching pod to port forward to.

### Enable port forwarding

```bash
# kubectl port-forward <target> <local-port>:<remote-port>
kubectl port-forward postgres-0 5432:5432
# Forwarding from 127.0.0.1:5432 -> 5432
# Forwarding from [::1]:5432 -> 5432
```

We could also do 
```bash
kubectl port-forward statefulset/postgres 5432:5432
# Forwarding from 127.0.0.1:5432 -> 5432
# Forwarding from [::1]:5432 -> 5432
```

We can also leave `<local-port>` empty and kubectl will choose an unused local port like `kubectl port-forward statefulset/postgres :5432`

### Connect to the pod
```
psql -h localhost -p 5432 -d non_default_postgres -U not_default_postgres
```

**No password prompt?** Port-forward connects from inside the pod, so Postgres sees `127.0.0.1`. The image's `pg_hba.conf` trusts localhost and requires a password from anywhere else.

```sql
SELECT inet_client_addr();                                -- 127.0.0.1 or ::1
SELECT type, address, auth_method FROM pg_hba_file_rules; -- trust for localhost
```

| Connection                 | Postgres sees   | Password? |
| -------------------------- | --------------- | --------- |
| NodePort / temporary pod   | Node or pod IP  | Yes       |
| `port-forward` / `exec`    | Localhost       | No        |

Anyone allowed to `port-forward` or `exec` into the pod skips the database password, so RBAC on `pods/portforward` and `pods/exec` is part of database security.


## Apply

```bash
kubectl apply -f postgres.yaml
kubectl get svc,pods -o wide

# NAME                                 TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE   SELECTOR
# service/kubernetes                   ClusterIP   10.96.0.1     <none>        443/TCP    25h   <none>
# service/postgres-clusterip-service   ClusterIP   10.96.7.236   <none>        5432/TCP   19s   app=postgres
# service/postgres-headless-service    ClusterIP   None          <none>        <none>     19s   app=postgres

# NAME             READY   STATUS    RESTARTS   AGE   IP           NODE                             NOMINATED NODE   READINESS GATES
# pod/postgres-0   1/1     Running   0          19s   10.244.0.6   postgres-cluster-control-plane   <none>           <none>
```

## Connecting to Postgres

Unlike the `NodePort` setup, we do not have access from localhost to the pods in the cluster anymore. However there are a few ways we can access the `postgres-0` pod. 

### Temporary pod + headless service

Start a temporary pod in the cluster, use the headless service to route to the db. This does not use the ClusterIP service that we created 

```bash
kubectl run psql-client -it --rm --image=postgres:16-alpine --restart=Never -- psql -h postgres-0.postgres-headless-service -p 5432 -U not_default_postgres -d non_default_postgres
```

### Temporary pod + service (ClusterIP)

Start a temporary pod in the cluster, use the service and its DNS entry `postgres-clusterip-service.default.svc.cluster.local` to route to the db. 

```bash
kubectl run psql-client -it --rm --image=postgres:16-alpine --restart=Never -- psql -h postgres-clusterip-service.default.svc.cluster.local -p 5432 -U not_default_postgres -d non_default_postgres
```

### With port forwarding enabled

```
psql -h localhost -p 5432 -d non_default_postgres -U not_default_postgres
```

## Diagram

![alt text](postgres-clusterip.png)

## Cleanup

```bash
# 1. Stop any running port-forward (Ctrl-C in its terminal)

# 2. StatefulSet, its pods, the headless Service and the ClusterIP Service
kubectl delete -f postgres.yaml

# 3. The PVC from volumeClaimTemplates (survives step 2)
kubectl get pvc
kubectl delete pvc postgres-storage-postgres-0

# 4. Leftover temp pods, only if a kubectl run session dropped
kubectl delete pod psql-client busybox --ignore-not-found

# 5. Check nothing is left (only the built-in "kubernetes" Service should remain)
kubectl get statefulsets,pods,svc,pvc,pv
```

---

Previous: [1b StatefulSet](../01b-statefulset/README-01b-statefulset.md) | [Lesson overview](../README-01-postgres.md)
