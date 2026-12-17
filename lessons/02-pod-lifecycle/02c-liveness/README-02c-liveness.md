# 2c Liveness probe <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [What liveness controls](#what-liveness-controls)
- [Readiness vs liveness](#readiness-vs-liveness)
- [Experiment: frozen process](#experiment-frozen-process)
- [Pitfalls](#pitfalls)
- [Cleanup](#cleanup)

Starting point: copy `../02b-readiness/postgres.yaml` here once 2b is finished.

## What liveness controls

> TODO: restarting a container that is stuck or broken

## Readiness vs liveness

> TODO: removed from endpoints vs restarted

## Experiment: frozen process

> TODO: freeze Postgres with `kill -STOP` and watch liveness restart it

## Pitfalls

> TODO: too-strict liveness probes, and restarts piling up under load

## Cleanup

> TODO

---

Previous: [2b Readiness probe](../02b-readiness/README-02b-readiness.md) | [Lesson overview](../README-02-pod-lifecycle.md) | Next: [2d Startup probe](../02d-startup/README-02d-startup.md)
