# 2a Pod lifecycle <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Pod phases](#pod-phases)
- [Container states](#container-states)
- [Restart policy and backoff](#restart-policy-and-backoff)
- [Reading pod status](#reading-pod-status)
- [Experiment: missing password](#experiment-missing-password)
- [Cleanup](#cleanup)

Starting point: [postgres.yaml](postgres.yaml) is a copy of the [1c](../../01-postgres/01c-clusterip/README-01c-clusterip.md) snapshot.

## Pod phases

> TODO: Pending, Running, Succeeded, Failed, Unknown

## Container states

> TODO: Waiting, Running, Terminated, and their `reason` (e.g. `CrashLoopBackOff`, `Error`, `OOMKilled`)

## Restart policy and backoff

> TODO: `restartPolicy`, and how the CrashLoopBackOff wait grows

## Reading pod status

> TODO: `kubectl describe pod`, `kubectl get events`, `kubectl logs --previous`

## Experiment: missing password

> TODO: remove the Postgres env vars and follow every state change with `kubectl get pods -w`

## Cleanup

> TODO

---

[Lesson overview](../README-02-pod-lifecycle.md) | Next: [2b Readiness probe](../02b-readiness/README-02b-readiness.md)
