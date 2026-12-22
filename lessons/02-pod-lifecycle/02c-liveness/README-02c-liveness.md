# 2c Liveness probe <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [What liveness controls](#what-liveness-controls)
- [Readiness vs liveness](#readiness-vs-liveness)
- [Experiment: failing health check](#experiment-failing-health-check)
- [Pitfalls](#pitfalls)
- [Cleanup](#cleanup)

Starting point: copy `../02b-readiness/podinfo.yaml` here once 2b is finished.

## What liveness controls

> TODO: restarting a container that is stuck or broken

## Readiness vs liveness

> TODO: removed from endpoints vs restarted

## Experiment: failing health check

> TODO: make one pod's `/healthz` fail (see podinfo's options) and watch liveness restart it, where readiness alone only removes it from endpoints. Bonus: try freezing the process with `kill -STOP` via `kubectl exec`. Why is it ignored for PID 1, and where could you send it from instead?

## Pitfalls

> TODO: too-strict liveness probes, and restarts piling up under load

## Cleanup

> TODO

---

Previous: [2b Readiness probe](../02b-readiness/README-02b-readiness.md) | [Lesson overview](../README-02-pod-lifecycle.md) | Next: [2d Startup probe](../02d-startup/README-02d-startup.md)
