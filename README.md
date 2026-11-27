# Week 13 - Kubernetes: Deploy, Scale and Troubleshoot Nginx

**Name:** David Chidera Tobias
**Cluster tool:** kind v0.33.0 (Kubernetes v1.37.0) on an AWS EC2 Ubuntu server (t3.medium, 3.7 GiB RAM)
**Image:** `nginx:stable-alpine`
**Namespace:** `lw-week13`

## Prerequisites
Docker, kubectl and kind installed on the Ubuntu EC2 server (`sudo apt install docker.io`, kubectl and kind binaries downloaded and installed to `/usr/local/bin`).

## Setup, apply and check commands
    kind create cluster --name lw-week13
    kubectl config current-context
    kubectl get nodes
    kubectl create namespace lw-week13
    kubectl apply -f deployment.yaml -f service.yaml
    kubectl -n lw-week13 rollout status deployment/lw-web --timeout=120s
    kubectl -n lw-week13 get deployments,pods,services
    kubectl -n lw-week13 get pods --show-labels
    kubectl -n lw-week13 get endpointslices -l kubernetes.io/service-name=lw-web

`deployment.yaml` is committed with `replicas: 2` (the final state). To repeat the 1 to 2 scaling, set it to 1 first, apply, then run:

    kubectl -n lw-week13 scale deployment/lw-web --replicas=2

In-cluster test and fault:

    kubectl -n lw-week13 run lw-client --image=busybox:1.37 --restart=Never --command -- sleep 3600
    kubectl -n lw-week13 exec lw-client -- wget -T 5 -qO- http://lw-web
    kubectl -n lw-week13 patch service lw-web --type=merge -p '{"spec":{"selector":{"app":"wrong-label"}}}'
    kubectl apply -f service.yaml

## What a Deployment does and why 2 replicas
A Deployment keeps the number of Pods I ask for running. It creates them through a ReplicaSet and replaces any that fail. I started with 1 replica, then scaled to 2 so that if one Pod dies the other still serves traffic and the load is shared.

## How the Service selector connects to the Pods
The Service `lw-web` has a stable ClusterIP and DNS name. Its selector `app: lw-web` matches the Pod label `app: lw-web`. Kubernetes lists the IPs of the ready matching Pods in an EndpointSlice, and the Service sends traffic to those IPs.

## Readiness probe and resources
- **Readiness probe:** every 5 seconds (after a 3 second delay) Kubernetes sends an HTTP GET to `/` on port 80. A Pod only receives Service traffic while this succeeds.
- **Requests** (100m CPU, 64Mi memory): the minimum the scheduler reserves for the container.
- **Limits** (250m CPU, 128Mi memory): the maximum it may use. Above the CPU limit it is throttled; above the memory limit it is killed.

## Fault: symptom, diagnosis, cause, fix
- **Symptom:** after changing the Service selector to `app: wrong-label`, the request from `lw-client` failed with `Connection refused` (exit code 1).
- **Diagnosis:** `get pods --show-labels` showed both Pods still `1/1 Running` with `app=lw-web`. `describe service lw-web` showed `Selector: app=wrong-label` and empty `Endpoints`. The EndpointSlice showed `endpoints: null`.
- **Root cause:** the selector matched no Pods, so the Service had no backends even though the Pods were healthy.
- **Fix:** restored `app: lw-web` with `kubectl apply -f service.yaml`.
- **Recovery:** endpoints returned (10.244.0.5 and 10.244.0.6), `wget` returned the Nginx page, and the Deployment was `2/2`.

## Other problems
- On my first EC2 instance (about 1 GB RAM) cluster creation failed at the StorageClass step, and later the Deployment never created a Pod. I resized the instance to t3.medium, deleted the cluster with `kind delete cluster --name lw-week13`, recreated it, and everything worked.
- The node showed `NotReady` for a few seconds right after cluster creation, then became `Ready`.

## Evidence (in `evidence/`)
- `01-context-and-node.txt`: context and Ready node
- `02-apply.txt`, `02-one-replica.txt`: deploy with 1 replica
- `03-port-forward-http.txt`: HTTP 200 and Nginx page
- `04-two-replicas.txt`, `04-reapply.txt`: scaled to 2/2
- `05-baseline-service-test.txt`: in-cluster request before the fault
- `06-fault.txt`, `07-diagnosis.txt`: wrong selector, failed request, diagnostics
- `08-recovery.txt`: restored selector, working request, 2/2

## Cleanup
    kubectl delete namespace lw-week13
    kind delete cluster --name lw-week13
