# 2e Graceful shutdown <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Termination sequence](#termination-sequence)
- [Postgres shutdown modes](#postgres-shutdown-modes)
- [Experiment: short grace period](#experiment-short-grace-period)
- [`preStop` hooks](#prestop-hooks)
- [Cleanup](#cleanup)

Starting point: copy `../02d-startup/postgres.yaml` here once 2d is finished.

## Termination sequence

> TODO: Terminating, endpoints removal, `preStop`, SIGTERM, grace period, SIGKILL

## Postgres shutdown modes

> TODO: smart, fast, immediate: which one SIGTERM triggers

## Experiment: short grace period

> TODO: set a tiny `terminationGracePeriodSeconds` and look for crash recovery in the next start

## `preStop` hooks

> TODO: when you would need one

## Cleanup

> TODO

---

Previous: [2d Startup probe](../02d-startup/README-02d-startup.md) | [Lesson overview](../README-02-pod-lifecycle.md)
