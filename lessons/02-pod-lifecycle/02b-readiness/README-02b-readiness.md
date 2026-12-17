# 2b Readiness probe <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [What readiness controls](#what-readiness-controls)
- [Probe types](#probe-types)
- [Timing fields](#timing-fields)
- [Experiment: endpoints](#experiment-endpoints)
- [Experiment: stuck StatefulSet](#experiment-stuck-statefulset)
- [Cleanup](#cleanup)

Starting point: copy `../02a-lifecycle/postgres.yaml` here once 2a is finished.

## What readiness controls

> TODO: Ready, Service endpoints, and controllers waiting on Ready

## Probe types

> TODO: `exec`, `tcpSocket`, `httpGet`, `grpc`: which fits Postgres and why

## Timing fields

> TODO: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`

## Experiment: endpoints

> TODO: make the probe fail and watch the pod leave `kubectl get endpointslices`

## Experiment: stuck StatefulSet

> TODO: repeat the bad-template rollout from lesson 1 with a probe: does it still fix itself?

## Cleanup

> TODO

---

Previous: [2a Pod lifecycle](../02a-lifecycle/README-02a-lifecycle.md) | [Lesson overview](../README-02-pod-lifecycle.md) | Next: [2c Liveness probe](../02c-liveness/README-02c-liveness.md)
