# 1c ClusterIP <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [ClusterIP vs NodePort](#clusterip-vs-nodeport)
- [Port forwarding](#port-forwarding)
- [Apply](#apply)
- [Connecting to Postgres](#connecting-to-postgres)

Starting point: [postgres.yaml](postgres.yaml) is a copy of the 1b snapshot.

> TODO: switch outside access from NodePort to ClusterIP + `kubectl port-forward`.

## ClusterIP vs NodePort

> TODO

## Port forwarding

> TODO

## Apply

> TODO

## Connecting to Postgres

> TODO

> TODO: through the port-forward, `SELECT * FROM users;`. If the 1b PVC was kept, the data is still there. Otherwise insert the [test data](../README-01-postgres.md#adding) first.

---

Previous: [1b StatefulSet](../01b-statefulset/README-01b-statefulset.md) | [Lesson overview](../README-01-postgres.md)
