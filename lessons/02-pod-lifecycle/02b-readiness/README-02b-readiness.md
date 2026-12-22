# 2b Readiness probe <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [What readiness controls](#what-readiness-controls)
- [Probe types](#probe-types)
- [Timing fields](#timing-fields)
- [Experiment: endpoints](#experiment-endpoints)
- [Experiment: stuck StatefulSet](#experiment-stuck-statefulset)
- [Cleanup](#cleanup)

Starting point: copy `../02a-lifecycle/podinfo.yaml` here once 2a is finished.

## What readiness controls

> TODO: Ready, Service endpoints, and controllers waiting on Ready

## Probe types

> TODO: `exec`, `tcpSocket`, `httpGet`, `grpc`: which fits an HTTP app like podinfo, and when you'd use `exec` instead

## Timing fields

> TODO: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`

## Experiment: endpoints

> TODO: `curl` the Service in a loop from a temporary pod (podinfo replies with its pod name), then make one pod unready with podinfo's readiness toggle. Watch its name disappear from the replies and from `kubectl get endpointslices`, without a restart.

## Experiment: stuck StatefulSet

> TODO: run podinfo as a StatefulSet with a readiness probe and roll out a broken template. In lesson 1 (no probe) it fixed itself. Does it now?

## Cleanup

> TODO

---

Previous: [2a Pod lifecycle](../02a-lifecycle/README-02a-lifecycle.md) | [Lesson overview](../README-02-pod-lifecycle.md) | Next: [2c Liveness probe](../02c-liveness/README-02c-liveness.md)
