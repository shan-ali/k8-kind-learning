# Lesson 1: Postgres <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Sub-lessons](#sub-lessons)
- [References](#references)
- [Cluster Setup](#cluster-setup)
- [Test Data](#test-data)
  - [Adding](#adding)
  - [Deleting](#deleting)

Kubernetes workload, storage and networking basics, using Postgres as the example app.

Each sub-lesson has its own snapshot of the manifests, so any step can be rebuilt on its own. Run commands from the sub-lesson's folder.

## Sub-lessons

| Sub-lesson | Covers |
| ---------- | ------ |
| [1.1 Deployment](01-deployment/README.md) | Deployment, NodePort, PVC, `Recreate` strategy |
| [1.2 StatefulSet](02-statefulset/README.md) | StatefulSet, `volumeClaimTemplates`, headless Service, per-pod DNS |
| [1.3 ClusterIP](03-clusterip/README.md) | ClusterIP, `kubectl port-forward` (TODO) |

See what changed between steps: `diff 01-deployment/postgres.yaml 02-statefulset/postgres.yaml`

## References
- https://www.youtube.com/watch?v=30KAInyvY_o

## Cluster Setup

See: [kind-cluster.yaml](kind-cluster.yaml)

- single node setup
- control plane + app on same node
- kind creates a container for each "node" in kubernetes, they are 1:1

```
kind create cluster --config kind-cluster.yaml
```

## Test Data

SQL used to test persistence in every sub-lesson.

### Adding 

```sql
CREATE TABLE users (
    id         SERIAL PRIMARY KEY,
    name       TEXT NOT NULL,
    email      TEXT UNIQUE,
    age        INT,
    active     BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now()
);

INSERT INTO users (name, email, age) VALUES ('Alice', 'alice@example.com', 30);

INSERT INTO users (name, email, age) VALUES
    ('Bob',  'bob@example.com',  25),
    ('Cara', 'cara@example.com', 41);

SELECT * FROM users;
```

### Deleting

```sql
DROP TABLE users;
```
