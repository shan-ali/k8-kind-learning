# k8-kind-learning <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Lessons](#lessons)
- [What a cluster is](#what-a-cluster-is)
- [What kind does](#what-kind-does)
- [Useful commands](#useful-commands)
- [Q\&A](#qa)

## Lessons

| Lesson | Focus |
| ------ | ----- |
| [1: Postgres](lessons/01-postgres/README-01-postgres.md) | Deployment → StatefulSet, PVCs, NodePort → ClusterIP, headless Services |
| [2: Pod lifecycle & health](lessons/02-pod-lifecycle/README-02-pod-lifecycle.md) | Pod phases, readiness/liveness/startup probes, graceful shutdown |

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

See [QA.md](QA.md).
