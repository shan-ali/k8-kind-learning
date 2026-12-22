# 2d Startup probe <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [What startup controls](#what-startup-controls)
- [Experiment: slow start](#experiment-slow-start)
- [Fix with a startup probe](#fix-with-a-startup-probe)
- [Cleanup](#cleanup)

Starting point: copy `../02c-liveness/podinfo.yaml` here once 2c is finished.

## What startup controls

> TODO: holding off liveness and readiness until the app has started

## Experiment: slow start

> TODO: make startup slow (a podinfo option, or a `sleep` before it starts) and watch a strict liveness probe kill it before it's up

## Fix with a startup probe

> TODO: size `failureThreshold` x `periodSeconds` to the worst-case start time

## Cleanup

> TODO

---

Previous: [2c Liveness probe](../02c-liveness/README-02c-liveness.md) | [Lesson overview](../README-02-pod-lifecycle.md) | Next: [2e Graceful shutdown](../02e-shutdown/README-02e-shutdown.md)
