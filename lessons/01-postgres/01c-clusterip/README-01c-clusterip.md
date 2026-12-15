# 1c ClusterIP <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [ClusterIP vs NodePort](#clusterip-vs-nodeport)
- [Port forwarding](#port-forwarding)
- [Apply](#apply)
- [Connecting to Postgres](#connecting-to-postgres)

Starting point: [postgres.yaml](postgres.yaml) is a copy of the 1b snapshot.

> TODO: switch outside access from NodePort to ClusterIP + `kubectl port-forward`.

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

> TODO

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

> TODO: through the port-forward, `SELECT * FROM users;`. If the 1b PVC was kept, the data is still there. Otherwise insert the [test data](../README-01-postgres.md#adding) first.

---

Previous: [1b StatefulSet](../01b-statefulset/README-01b-statefulset.md) | [Lesson overview](../README-01-postgres.md)
