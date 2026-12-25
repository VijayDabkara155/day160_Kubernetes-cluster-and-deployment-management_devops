# Day 160 – Kubernetes Cluster & Deployment Management

## Overview

On Day 160 of my DevOps learning journey, I practiced Kubernetes cluster management and application deployment using **k3d, Kubernetes, and Docker** on my local WSL environment.

I created multiple Kubernetes clusters, managed namespaces, deployed NGINX applications, practiced scaling, tested self-healing, and performed rolling updates and rollbacks.

## Environment

| Component | Version / Details |
|---|---|
| Operating System | Windows 10 + WSL Ubuntu |
| k3d | v5.9.0 |
| Kubernetes Client | v1.35.12 |
| Kubernetes Server | v1.35.5+k3s1 |
| Container Runtime | containerd |
| Application | NGINX |
| Container Platform | Docker |

## 1. Created Multiple Kubernetes Clusters

Created two Kubernetes clusters using k3d.

### Cluster 1

```bash
k3d cluster create mycluster1 --servers 1 --agents 1
```

### Cluster 2

```bash
k3d cluster create mycluster2 --servers 1 --agents 2
```

Verified clusters:

```bash
k3d cluster list
```

| Cluster | Servers | Agents |
|---|---:|---:|
| mycluster1 | 1 | 1 |
| mycluster2 | 1 | 2 |

## 2. Kubernetes Context Management

Checked available contexts:

```bash
kubectl config get-contexts
```

Switched between clusters:

```bash
kubectl config use-context k3d-mycluster1
```

```bash
kubectl config use-context k3d-mycluster2
```

Checked the active context:

```bash
kubectl config current-context
```

**Learning:** Kubernetes contexts allow us to manage multiple Kubernetes clusters using the same kubectl command-line tool.

## 3. Namespace Management

Created separate namespaces in both clusters.

```bash
kubectl create namespace staging
kubectl create namespace production
```

Verified namespaces:

```bash
kubectl get namespaces
```

Configured default namespaces for each context:

```bash
kubectl config set-context k3d-mycluster1 --namespace=staging
```

```bash
kubectl config set-context k3d-mycluster2 --namespace=production
```

Verified configuration:

```bash
kubectl config get-contexts
```

**Learning:** Namespaces provide logical isolation of Kubernetes resources within a cluster. The same namespace name can exist independently in different clusters.

## 4. Created a Standalone NGINX Pod

Switched to the first cluster:

```bash
kubectl config use-context k3d-mycluster1
```

Created an NGINX Pod in the staging namespace:

```bash
kubectl run mypod1 --image=nginx:latest
```

Verified:

```bash
kubectl get pods
kubectl get pods -o wide
```

**Result:** Pod successfully reached Running status.

## 5. Created Kubernetes Deployment

Switched to the second cluster:

```bash
kubectl config use-context k3d-mycluster2
```

Created an NGINX Deployment in the production namespace:

```bash
kubectl create deployment nginx-app \
  --image=nginx:1.27 \
  --replicas=3
```

Verified Deployment:

```bash
kubectl get deployments
```

Checked ReplicaSets:

```bash
kubectl get replicasets
```

Checked Pods:

```bash
kubectl get pods -o wide
```

**Result:** Three NGINX Pods successfully reached Running and Ready status.

## 6. Scaling Kubernetes Deployment

Practiced horizontal scaling.

### Scale Up: 3 to 5 Replicas

```bash
kubectl scale deployment nginx-app --replicas=5
```

Verified:

```bash
kubectl get pods -o wide
```

**Result:** Five NGINX Pods were running.

### Scale Down: 5 to 2 Replicas

```bash
kubectl scale deployment nginx-app --replicas=2
```

Verified:

```bash
kubectl get pods -o wide
```

**Result:** Kubernetes terminated excess Pods and maintained two running replicas.

## 7. Kubernetes Self-Healing

Tested automatic Pod recovery by manually deleting a Pod.

Listed Pods:

```bash
kubectl get pods
```

Deleted one Pod:

```bash
kubectl delete pod nginx-app-7dcd56f94f-cdlz8
```

Watched Pods:

```bash
kubectl get pods -w
```

Verified Deployment:

```bash
kubectl get deployment nginx-app
```

Verified ReplicaSet:

```bash
kubectl get replicasets
```

**Result:** Kubernetes automatically created a replacement Pod.

Final status:

| Desired | Current | Ready |
|---:|---:|---:|
| 2 | 2 | 2 |

**Learning:** ReplicaSets maintain the desired number of Pods. When a managed Pod is deleted, Kubernetes creates a replacement automatically.

## 8. Kubernetes Rolling Updates

Updated the NGINX application image from version 1.27 to 1.28.

```bash
kubectl set image deployment/nginx-app \
  nginx=nginx:1.28
```

Checked rollout status:

```bash
kubectl rollout status deployment/nginx-app
```

Verified Pods:

```bash
kubectl get pods -o wide
```

Verified image:

```bash
kubectl get deployment nginx-app \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
echo
```

Expected output:

```text
nginx:1.28
```

Checked deployment history:

```bash
kubectl rollout history deployment/nginx-app
```

**Result:** Successfully updated the application from NGINX 1.27 to NGINX 1.28 using a rolling update.

## 9. Kubernetes Deployment Rollback

Practiced reverting an application to its previous version.

Executed:

```bash
kubectl rollout undo deployment/nginx-app
```

Checked rollout:

```bash
kubectl rollout status deployment/nginx-app
```

Verified the image:

```bash
kubectl get deployment nginx-app \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
echo
```

Expected output:

```text
nginx:1.27
```

**Result:** Successfully rolled back the application from NGINX 1.28 to NGINX 1.27.

## 10. Important Kubernetes Commands

| Command | Purpose |
|---|---|
| `k3d cluster list` | List k3d clusters |
| `kubectl config get-contexts` | List Kubernetes contexts |
| `kubectl config use-context` | Switch clusters |
| `kubectl get nodes` | Check cluster nodes |
| `kubectl get namespaces` | List namespaces |
| `kubectl get pods -o wide` | Display Pod details |
| `kubectl get deployments` | List Deployments |
| `kubectl get replicasets` | List ReplicaSets |
| `kubectl scale deployment` | Scale replicas |
| `kubectl delete pod` | Delete a Pod |
| `kubectl set image` | Update container image |
| `kubectl rollout status` | Check rollout status |
| `kubectl rollout history` | View deployment revisions |
| `kubectl rollout undo` | Roll back a Deployment |

## 11. Key Learnings

Today I learned and practically implemented:

- Creating multiple Kubernetes clusters using k3d.
- Managing multiple Kubernetes contexts.
- Understanding namespace isolation.
- Deploying standalone Pods.
- Creating and managing Kubernetes Deployments.
- Understanding the relationship between Deployments, ReplicaSets, and Pods.
- Scaling applications horizontally.
- Understanding Kubernetes self-healing.
- Performing rolling updates.
- Managing Deployment revisions.
- Rolling back application updates.

## 12. Day 160 Completion Status

- [x] Created two k3d Kubernetes clusters.
- [x] Practiced multi-cluster management.
- [x] Practiced context switching.
- [x] Created staging and production namespaces.
- [x] Configured default namespaces.
- [x] Deployed standalone NGINX Pod.
- [x] Created NGINX Deployment.
- [x] Practiced ReplicaSet management.
- [x] Scaled Deployment from 3 to 5 replicas.
- [x] Scaled Deployment from 5 to 2 replicas.
- [x] Tested Kubernetes self-healing.
- [x] Performed rolling updates.
- [x] Practiced Deployment rollback.

## 13. Next Learning Goals – Day 161

Topics planned for the next session:

1. Kubernetes Startup Probes.
2. Kubernetes Liveness Probes.
3. Kubernetes Readiness Probes.
4. CPU and Memory Requests.
5. CPU and Memory Limits.
6. Kubernetes Services.
7. ClusterIP and NodePort.
8. Application connectivity testing.

---

**Day 160 Status: Completed Successfully!**

Learning Kubernetes through practical implementation, troubleshooting, and hands-on experiments.

#DevOps #Kubernetes #K3d #Docker #Containerization #CloudNative #DevOpsJourney #LearningByDoing
