# Lesson 2: Pod lifecycle & health <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [What you should learn](#what-you-should-learn)
- [Sub-lessons](#sub-lessons)
- [Cluster Setup](#cluster-setup)
- [Test Data](#test-data)

How Kubernetes decides a pod is starting, ready, broken or finished, and how probes and shutdown settings change that. Builds on the Postgres StatefulSet from [Lesson 1](../01-postgres/README-01-postgres.md).

Each sub-lesson has its own snapshot of the manifests. Run commands from the sub-lesson's folder.

## What you should learn

After this lesson you should be able to explain:

**Lifecycle**
- [ ] Pod phases vs container states, and what each `reason` means
- [ ] `restartPolicy` and how CrashLoopBackOff timing works
- [ ] Reading `kubectl describe`, events and `kubectl logs --previous`

**Probes**
- [ ] Readiness vs liveness vs startup: what each controls and what happens on failure
- [ ] `exec` vs `tcpSocket` vs `httpGet` probes, and which fits Postgres
- [ ] The timing fields, and how to size them
- [ ] How readiness affects Service endpoints and StatefulSet rollouts
- [ ] Why an overly strict liveness probe is dangerous

**Shutdown**
- [ ] The termination sequence: `preStop`, SIGTERM, grace period, SIGKILL
- [ ] How Postgres shutdown modes map to Kubernetes signals

## Sub-lessons

| Sub-lesson | Covers |
| ---------- | ------ |
| [2a Pod lifecycle](02a-lifecycle/README-02a-lifecycle.md) | Pod phases, container states, `restartPolicy`, CrashLoopBackOff, events |
| [2b Readiness probe](02b-readiness/README-02b-readiness.md) | Readiness probes, `exec` vs `tcpSocket`, timing fields, Ready vs Service endpoints |
| [2c Liveness probe](02c-liveness/README-02c-liveness.md) | Liveness probes, restarts, and the danger of an overly strict probe |
| [2d Startup probe](02d-startup/README-02d-startup.md) | Startup probes for slow starts, holding off liveness and readiness |
| [2e Graceful shutdown](02e-shutdown/README-02e-shutdown.md) | SIGTERM, `terminationGracePeriodSeconds`, `preStop`, Postgres shutdown modes |

## Cluster Setup

Uses the Lesson 1 cluster: [kind-cluster.yaml](../01-postgres/kind-cluster.yaml). Copy it here if this lesson needs a different cluster.

## Test Data

Same SQL as [Lesson 1](../01-postgres/README-01-postgres.md#test-data). Add it inline where a sub-lesson first connects with `psql`.
