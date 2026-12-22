# 2a Pod lifecycle <!-- omit from toc -->

## Table of Contents <!-- omit from toc -->
- [Pod phases](#pod-phases)
- [Container states](#container-states)
- [Restart policy and backoff](#restart-policy-and-backoff)
- [Reading pod status](#reading-pod-status)
- [Experiment: crash a pod](#experiment-crash-a-pod)
- [Experiment: bad image](#experiment-bad-image)
- [Cleanup](#cleanup)

## Overview

Pods follow a defined lifecycle, starting in the `Pending` phase, moving through `Running` if at least one of its primary containers starts OK, and then through either the `Succeeded` or `Failed` phases depending on whether any container in the Pod terminated in failure.

While a Pod runs, the `kubelet` manages containers and translates the Pod's spec for the container runtime. The kubelet also manages executing probes that track the health of your application.

Pods are only scheduled **once** in their lifetime; assigning a Pod to a specific node is called `binding`, and the process of selecting which node to use is called scheduling. Once a Pod has been scheduled and is bound to a node, Kubernetes tries to run that Pod on the node. 

While a Pod is running, the `kubelet` is able to restart containers to handle some kind of faults. Within a Pod, Kubernetes tracks different container states and determines what action to take to make the Pod healthy again. 


Starting point: write `podinfo.yaml` here: a podinfo Deployment (`ghcr.io/stefanprodan/podinfo`, 3 replicas) and a ClusterIP Service. No probes yet.

## References

- https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- https://github.com/stefanprodan/podinfo/blob/master/docs/api.md 

## Pod phases

- `Pending`: The pod has been accepted by the cluster but the container(s) have not yet started. This includes:
    - Time the pod spends waiting to be scheduled
    - Time spent downloading container images over the network.

- `Running`: The pod has been bound to a node and all containers have been created and also at least one container is running or is in the process of starting or restarting. 

- `Succeeded`: All pods have successfully been terminated. They will not be restarted

- `Failed`: All containers in the pod have terminated and at least on container terminated in failure. Failures include:
    - non-zero status
    - system terminated

- `Unknown`: For some reason the state of the Pod could not be obtained. This phase typically occurs due to an error in communicating with the node where the Pod should be running.

### Kubectl status vs Pod phase

When a pod is failing to start repeatedly, `CrashLoopBackOff` may appear in the Status field of some kubectl commands. Similarly, when a pod is being deleted, `Terminating` may appear in the Status field of some kubectl commands.

Make sure not to confuse `Status`, a kubectl display field for user intuition, with the pod's `phase`. 

## Container states

Once the scheduler assigns a Pod to a Node, the kubelet starts creating containers for that Pod using a container runtime. There are three possible container states: Waiting, Running, and Terminated.

To check the state of a Pod's containers, you can use `kubectl describe pod <name-of-pod>`

- `Waiting`: Container is not in the `Running` or `Terminated` state. The container is still running the operations it requires in order to complete start up: for example, pulling the container image from a container image registry, or applying Secret data
- `Running`: Container is executing without issues
- `Terminated`: Container began execution and then either ran to completion or failed for some reason.

**Pod phase vs container state:** the phase is one coarse value for the whole pod. Each container also has its own state plus a **reason** that says why.

| State      | Common reasons                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------------------- |
| Waiting    | `ContainerCreating`, `ErrImagePull`, `ImagePullBackOff`, `CrashLoopBackOff`, `CreateContainerConfigError` |
| Running    | None, just a start time                                                                              |
| Terminated | `Completed` (exit 0), `Error` (non-zero exit), `OOMKilled` (too much memory)                         |

- Exit codes above 128 mean killed by a signal: 137 = 128 + 9 (SIGKILL, e.g. out of memory), 143 = 128 + 15 (SIGTERM).
- **Last State** holds the previous run's Terminated state, reason and exit code. That's where to look for why a crash-looping container died.

## Restart policy and backoff

Kubernetes handles container failures based on the `restartPolicy` (`Always`, `OnFailure`, `Never`) defined in the pod spec.

1. Initial crash: pod is restarted based on the `restartPolicy`.
2. Repreated crashes: an exponential backoff delay for subsequent restarts
3. `CrashLoopBackOff` state: backoff delay mechanism is currently in effect
4. Back off reset: if a container runs successfully for a certain duration, the delay is rest

## Reading pod status

- `kubectl describe pod <podname>`: pod level description
- `kubectl logs <podname> -c <containername>`: logs from the container
- `kubectl events`: get all recent events
- `kubectl events --for <object>/<objectname>`: get all recent events for a specific object (deployment, pod, ect)
- `kubectl logs --previous <podname>`: print the logs of the previous container if it exists (can also do `-p`)

## Experiment: Apply

```bash
kubectl apply -f podinfo.yaml
kubectl get pods

# NAME                       READY   STATUS    RESTARTS   AGE
# podinfo-78686b45cf-5qk7x   1/1     Running   0          13s
# podinfo-78686b45cf-glvdb   1/1     Running   0          13s
# podinfo-78686b45cf-ldnvz   1/1     Running   0          13s
```

Lets get the pods container port so we can enable port forwarding:

```bash
k describe deployment podinfo | grep Port

#    Port:          9898/TCP
```

Enable port forwarding:

```bash
kubectl port-forward deployment/podinfo 9898:9898

# Forwarding from 127.0.0.1:9898 -> 9898
# Forwarding from [::1]:9898 -> 9898
```

Check healthz:
```bash
curl http://localhost:9898/healthz

# {
#   "status": "OK"
# }
```

## Experiment: crash a pod

Lets watch the pods' statuses

```bash
kubectl get pods -w
```

Lets now crash one of the podinfo pods

```bash
curl http://localhost:9898/panic
```

Result: 

```bash
NAME                       READY   STATUS    RESTARTS   AGE
podinfo-78d45f4889-8qsgh   1/1     Running   0          22m
podinfo-78d45f4889-ftk9q   1/1     Running   0          22m
podinfo-78d45f4889-tqwj7   1/1     Running   0          22m
podinfo-78d45f4889-ftk9q   0/1     Error     0          22m
podinfo-78d45f4889-ftk9q   1/1     Running   1 (1s ago)   22m
```

```bash
k describe pod podinfo-78d45f4889-ftk9q | grep State

    # State:          Running
    # Last State:     Terminated
```

For fun we can simulate a `CrashLoopBackOff` by continously sending

```bash
curl http://localhost:9898/panic
```

```bash
NAME                       READY   STATUS    RESTARTS      AGE
podinfo-78d45f4889-8qsgh   1/1     Running   0             60m
podinfo-78d45f4889-ftk9q   1/1     Running   1 (37m ago)   60m
podinfo-78d45f4889-tqwj7   1/1     Running   0             60m
podinfo-78d45f4889-ftk9q   0/1     Error     1 (38m ago)   60m
podinfo-78d45f4889-ftk9q   1/1     Running   2 (0s ago)    60m
podinfo-78d45f4889-ftk9q   0/1     Error     2 (6s ago)    61m
podinfo-78d45f4889-ftk9q   0/1     CrashLoopBackOff   2 (11s ago)   61m
```

```bash
kubectl logs -p podinfo-78d45f4889-ftk9q

# {"level":"info","ts":"2026-12-22T16:56:57.668Z","caller":"app/app.go:144","msg":"Starting podinfo","version":"7.1.0","revision":"22cc9488154ed7ab702cb3977d833e484edc4f81","port":"9898"}
# {"level":"info","ts":"2026-12-22T16:56:57.669Z","caller":"app/app.go:170","msg":"loaded the JWT signing key","mode":"hmac","algorithm":"HS256","demo":true}
# {"level":"info","ts":"2026-12-22T16:56:57.670Z","caller":"http/artifact.go:111","msg":"Artifact loaded","path":"./kustomize","digest":"sha256:10c0e5495daf610b9eb2ca4a18a119dccf4d42fa928f6fc96c441bbdc3f98e4e","size":1115}
# {"level":"info","ts":"2026-12-22T16:56:57.671Z","caller":"http/server.go:337","msg":"Starting HTTP Server.","addr":":9898"}
# {"level":"info","ts":"2026-12-22T17:19:39.510Z","caller":"http/panic.go:19","msg":"Panic command received"}
```

```bash
kubectl events pod podinfo-78d45f4889-ftk9q | grep podinfo-78d45f4889-ftk9q

# 27m                   Normal   SuccessfulCreate    ReplicaSet/podinfo-78d45f4889   Created pod: podinfo-78d45f4889-ftk9q
# 27m                   Normal   Scheduled           Pod/podinfo-78d45f4889-ftk9q    Successfully assigned default/podinfo-78d45f4889-ftk9q to postgres-cluster-control-plane
# 27m                   Normal   Pulled              Pod/podinfo-78d45f4889-ftk9q    Successfully pulled image "ghcr.io/stefanprodan/podinfo" in 510ms (510ms including waiting). Image size: 37729222 bytes.
# 4m22s                 Normal   Pulled              Pod/podinfo-78d45f4889-ftk9q    Successfully pulled image "ghcr.io/stefanprodan/podinfo" in 350ms (350ms including waiting). Image size: 37729222 bytes.
# 4m22s (x2 over 27m)   Normal   Started             Pod/podinfo-78d45f4889-ftk9q    Container started
# 4m22s (x2 over 27m)   Normal   Created             Pod/podinfo-78d45f4889-ftk9q    Container created
# 4m22s (x2 over 27m)   Normal   Pulling             Pod/podinfo-78d45f4889-ftk9q    Pulling image "ghcr.io/stefanprodan/podinfo
```

## Experiment: bad image

Lets temporarily update the tag to a nonexistent one for testing a bad image pull.

```yaml
      containers:
        - name: podinfo
          image: ghcr.io/stefanprodan/podinfo:notarealtag
          ports:
            - containerPort: 9898
```

Watch status

```bash
kubectl get pods -w
```

Apply new manifest

```bash
kubectl apply -f podinfo.yaml
```

Result, notice that there are still 3 running pods due to the rollout. But the new pod cannot start because it cannot pull the image. 

```bash
NAME                       READY   STATUS    RESTARTS      AGE
podinfo-78d45f4889-8qsgh   1/1     Running   0             49m
podinfo-78d45f4889-ftk9q   1/1     Running   1 (26m ago)   49m
podinfo-78d45f4889-tqwj7   1/1     Running   0             49m
podinfo-68774c67f-jlfjz    0/1     Pending   0             0s
podinfo-68774c67f-jlfjz    0/1     Pending   0             0s
podinfo-68774c67f-jlfjz    0/1     ContainerCreating   0             0s
podinfo-68774c67f-jlfjz    0/1     ContainerCreating   0             1s
podinfo-68774c67f-jlfjz    0/1     ErrImagePull        0             1s
podinfo-68774c67f-jlfjz    0/1     ImagePullBackOff    0             16s
podinfo-68774c67f-jlfjz    0/1     ErrImagePull        0             30s
podinfo-68774c67f-jlfjz    0/1     ImagePullBackOff    0             42s
podinfo-68774c67f-jlfjz    0/1     ErrImagePull        0             57s
```

Get pod phase, it will be in `Pending`

```bash
kubectl describe pod podinfo-68774c67f-42pxg | grep Status

# Status:           Pending
#   Type                        Status
```

Get Events

```bash
Events:
  Type     Reason     Age                  From               Message
  ----     ------     ----                 ----               -------
  Normal   Scheduled  3m49s                default-scheduler  Successfully assigned default/podinfo-68774c67f-jlfjz to postgres-cluster-control-plane
  Normal   Pulling    43s (x5 over 3m49s)  kubelet            spec.containers{podinfo}: Pulling image "ghcr.io/stefanprodan/podinfo:notarealtag"
  Warning  Failed     43s (x5 over 3m49s)  kubelet            spec.containers{podinfo}: Failed to pull image "ghcr.io/stefanprodan/podinfo:notarealtag": rpc error: code = NotFound desc = failed to pull and unpack image "ghcr.io/stefanprodan/podinfo:notarealtag": failed to resolve reference "ghcr.io/stefanprodan/podinfo:notarealtag": ghcr.io/stefanprodan/podinfo:notarealtag: not found
  Warning  Failed     43s (x5 over 3m49s)  kubelet            spec.containers{podinfo}: Error: ErrImagePull
  Normal   BackOff    6s (x14 over 3m49s)  kubelet            spec.containers{podinfo}: Back-off pulling image "ghcr.io/stefanprodan/podinfo:notarealtag"
  Warning  Failed     6s (x14 over 3m49s)  kubelet            spec.containers{podinfo}: Error: ImagePullBackOff
```


## Cleanup

```bash
kubectl delete -f podinfo.yaml
kubectl get pods,svc,pvc,pv
```
---

[Lesson overview](../README-02-pod-lifecycle.md) | Next: [2b Readiness probe](../02b-readiness/README-02b-readiness.md)
