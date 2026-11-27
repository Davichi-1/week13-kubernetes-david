cd ~/Desktop/week13-kubernetes-david
cat > README.md <<'EOF'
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
A Deployment is how I tell Kubernetes "keep this many copies of my app running". If a Pod crashes or gets deleted, the Deployment makes a new one by itself. I started with 1 replica to check the app worked, then scaled to 2. With 2 copies, if one stops, the other one still answers requests, and the traffic is shared between them.

## How the Service selector connects to the Pods
Pod IP addresses change whenever a Pod is replaced, so I can't depend on them. The Service gives one fixed address and name (`lw-web`). It finds my Pods by label: the Service selector `app: lw-web` matches the label `app: lw-web` on my Pods. Kubernetes keeps a list of the ready Pods that match (the EndpointSlice), and the Service sends traffic to those.

## Readiness probe and resources
- **Readiness probe:** every 5 seconds, Kubernetes opens `/` on port 80 of the container. If it answers, the Pod is "ready" and gets traffic. If not, it is left out until it answers.
- **Request (100m CPU, 64Mi memory):** the minimum amount Kubernetes reserves for the container when deciding where to place it.
- **Limit (250m CPU, 128Mi memory):** the most the container is allowed to use. Going over the CPU limit slows it down, and going over the memory limit gets it killed.

## Fault: symptom, diagnosis, cause, fix
- **Symptom:** after I changed the Service selector to `app: wrong-label`, the request from my test Pod failed with `Connection refused`.
- **Diagnosis:** the Pods were still `1/1 Running` with the label `app=lw-web`, so the app was fine. But `describe service lw-web` showed `Selector: app=wrong-label` and an empty `Endpoints` line, and the EndpointSlice had `endpoints: null`.
- **Root cause:** the Service selector didn't match any Pod label, so the Service had nowhere to send traffic, even though the Pods were healthy.
- **Fix:** I put `app: lw-web` back and ran `kubectl apply -f service.yaml`.
- **Recovery:** the Service listed both Pod IPs again (10.244.0.5 and 10.244.0.6), `wget` returned the Nginx page, and the Deployment showed `2/2`.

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
EOF
git add README.md && git commit -m "Reword README explanations" && git push
git rev-parse HEAD
cat evidence/01-context-and-node.txt