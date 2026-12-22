# 2e Graceful shutdown <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Termination sequence](#termination-sequence)
- [Postgres shutdown modes](#postgres-shutdown-modes)
- [Experiment: short grace period](#experiment-short-grace-period)
- [`preStop` hooks](#prestop-hooks)
- [Cleanup](#cleanup)

Back to Postgres: shutdown matters most for something holding data. Starting point: [postgres.yaml](postgres.yaml) is a copy of the [1c](../../01-postgres/01c-clusterip/README-01c-clusterip.md) snapshot.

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
