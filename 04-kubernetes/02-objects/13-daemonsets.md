# DaemonSets (my addition)

> Part of **Kubernetes objects** (GeeksforGeeks Kubernetes tutorial, section 2). Notes are in my own words.

This topic is not in the GfG list, but you will meet it on the first day with a real cluster.

## What it is and why it exists

A **DaemonSet** runs **one Pod on every node** (or on every node you choose). There is no `replicas` field: the number of nodes decides.

```text
node-1: [log-agent] [web] [api]
node-2: [log-agent] [web]
node-3: [log-agent] [db]          <- new node joins: a log-agent appears by itself
```

It is for work that belongs to the **machine**, not to an app:

| Job | Examples |
|---|---|
| Network | Cilium, Calico, kube-proxy |
| Logs | Fluent Bit |
| Metrics | Prometheus node-exporter |
| Storage | CSI node drivers |
| Security | Falco |

See which ones your cluster already has:

```bash
kubectl get daemonsets -A
```

## Example: a small node agent

It prints the load of its node every few seconds.

```bash
kubectl create namespace obj-ds
```

```yaml
# file: agent.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1             # default: update one node at a time
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      tolerations:                  # also run on control plane nodes
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: agent
          image: busybox:1.37
          command:
            - sh
            - -c
            - |
              trap 'exit 0' TERM
              while true; do
                echo "$NODE_NAME load: $(cat /proc/loadavg)"
                sleep 5 & wait $!
              done
          env:
            - name: NODE_NAME       # the Pod learns the name of its node
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
          resources:                # keep it small: it is paid on every node
            requests: {cpu: 10m, memory: 16Mi}
            limits: {memory: 32Mi}
          volumeMounts:
            - {name: varlog, mountPath: /host/log, readOnly: true}
      volumes:
        - name: varlog
          hostPath:                 # a folder of the node itself
            path: /var/log
```

```bash
kubectl apply -f agent.yaml -n obj-ds
kubectl rollout status daemonset/node-agent -n obj-ds --timeout=80s
kubectl get daemonset node-agent -n obj-ds
kubectl get pods -n obj-ds -o wide                      # one per node
kubectl logs -n obj-ds -l app=node-agent --prefix --tail=1
kubectl exec daemonset/node-agent -n obj-ds -- ls /host/log
```

`DESIRED` is the number of matching nodes. If `READY` is lower, one node has a problem.

`hostPath` gives a Pod access to the node's disk. An agent may need that; a normal app should not have it. Mount it read-only when you can.

## How the Pods get on the nodes

The DaemonSet controller creates one Pod per matching node and ties it to this node with a node affinity. Then the normal scheduler places it.

It also adds tolerations, so agents stay where other Pods must leave:

| Taint on the node | DaemonSet Pod |
|---|---|
| `not-ready`, `unreachable` | Stays, no time limit |
| `disk-pressure`, `memory-pressure`, `pid-pressure` | Can still start |
| `unschedulable` (a cordoned node) | Can still start |
| `control-plane` | **Not automatic**: add the toleration yourself, as above |

This is why `kubectl drain` needs `--ignore-daemonsets`. See [Nodes](07-nodes.md) and [Scheduling](../03-scheduling/README.md).

## Only some nodes

Add a `nodeSelector` (or a node affinity) to the template. Example: a GPU agent only on GPU nodes. With no matching node, there are zero Pods, and this is not an error:

```bash
kubectl patch daemonset node-agent -n obj-ds \
  -p '{"spec":{"template":{"spec":{"nodeSelector":{"notes-demo":"agent"}}}}}'
kubectl wait --for=jsonpath='{.status.desiredNumberScheduled}'=0 daemonset/node-agent -n obj-ds --timeout=60s

NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" notes-demo=agent
kubectl wait --for=jsonpath='{.status.numberReady}'=1 daemonset/node-agent -n obj-ds --timeout=80s
```

The Pod came as soon as the node got the label. Remove the label, and the Pod goes.

## Update and rollback

| Strategy | What happens after a change |
|---|---|
| **RollingUpdate** (default) | Old Pod stops, new Pod starts, node by node |
| **OnDelete** | Nothing, until you delete each old Pod yourself |

The commands are the same as for a Deployment:

```bash
kubectl set env daemonset/node-agent LOG_LEVEL=debug -n obj-ds
kubectl rollout status daemonset/node-agent -n obj-ds --timeout=80s
kubectl rollout history daemonset/node-agent -n obj-ds
kubectl rollout undo daemonset/node-agent -n obj-ds
kubectl rollout status daemonset/node-agent -n obj-ds --timeout=80s
```

By default there is a short gap on each node, because the old Pod stops before the new one starts. `maxSurge: 1` with `maxUnavailable: 0` starts the new one first. It doesn't work if the Pod uses a `hostPort`, because two Pods can't hold the same port.

## DaemonSet or something else?

| You need | Use |
|---|---|
| Exactly one per node | **DaemonSet** |
| N copies, place not important | Deployment |
| N copies, spread well over nodes | Deployment + [topology spread](../03-scheduling/README.md) |
| Something only for one app | Sidecar in its Pod |
| Control plane parts without an API server | Static Pods |

## Common mistakes

- **No resource limits.** A leaking agent then hurts every node at the same time.
- **Big requests.** 200m CPU × 100 nodes = 20 cores for one agent.
- **Missing Pods on control plane nodes.** Add the toleration.
- **Trying `kubectl scale`.** A DaemonSet can't be scaled. To switch it off, use a `nodeSelector` that matches nothing.
- **Important agent, no priority.** On a full node it stays `Pending`. Give it a priority class.

## Clean up

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[-1:].metadata.name}')
kubectl label node "$NODE" notes-demo-
kubectl delete namespace obj-ds
```

---

← [Jobs and CronJobs](12-jobs-and-cronjobs.md) | [Section overview](README.md) · [Quick view](notes.md)
