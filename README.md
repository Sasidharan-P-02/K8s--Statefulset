# Kubernetes StatefulSet Lab

Hands-on lab for learning Kubernetes StatefulSets using Minikube.

## Objective

Learn how StatefulSets provide:

* Stable Pod identities
* Stable network identities
* Persistent storage
* Ordered deployment and scaling
* Ordered rolling updates

---

# Theory

## What is a StatefulSet?

A StatefulSet is a Kubernetes workload resource used to manage stateful applications that require:

* Stable Pod names
* Stable network identities
* Persistent storage
* Ordered deployment and scaling
* Ordered rolling updates

Unlike Deployments, StatefulSets maintain the identity of each Pod even if the Pod is recreated.

---

## Why StatefulSet is Needed

Deployments are designed for stateless applications where Pods are interchangeable.

Examples:

* Nginx
* React applications
* Spring Boot applications
* APIs

Stateful applications require:

* Unique identities
* Persistent data
* Predictable hostnames

Examples:

* MySQL
* PostgreSQL
* MongoDB
* Cassandra
* Kafka
* Elasticsearch

StatefulSets solve these requirements.

---

## Key Features

### Stable Pod Names

Pods receive predictable names:

```text
nginx-0
nginx-1
nginx-2
```

If a Pod is recreated, it retains the same name.

---

### Stable Network Identity

Each Pod receives a stable DNS name:

```text
nginx-0.nginx-headless-svc.default.svc.cluster.local

nginx-1.nginx-headless-svc.default.svc.cluster.local

nginx-2.nginx-headless-svc.default.svc.cluster.local
```

Applications communicate using DNS rather than changing IP addresses.

---

### Persistent Storage

Each Pod gets its own PVC:

```text
nginx-0 → data-nginx-0

nginx-1 → data-nginx-1

nginx-2 → data-nginx-2
```

If a Pod is deleted and recreated, the same PVC is reattached.

---

### Ordered Deployment

Pods are created sequentially:

```text
nginx-0
   ↓
nginx-1
   ↓
nginx-2
```

The next Pod is created only after the previous Pod becomes Ready.

---

### Ordered Scaling

Scale Up:

```text
0 → 1 → 2 → 3 → 4
```

Scale Down:

```text
4 → 3 → 2 → 1 → 0
```

---

### Ordered Rolling Updates

Pods are updated one at a time in reverse order.

Example:

```text
Highest ordinal pod updated first

nginx-2
   ↓
nginx-1
   ↓
nginx-0
```

---

## Headless Service

StatefulSets require a Headless Service.

A Headless Service is created using:

```yaml
clusterIP: None
```

Benefits:

* No virtual Cluster IP
* Direct Pod discovery
* Stable DNS records
* Required for StatefulSet networking

Example:

```text
nginx-0.nginx-headless-svc.default.svc.cluster.local
```

---

## StatefulSet vs Deployment

| Deployment                                | StatefulSet                                            |
| ----------------------------------------- | ------------------------------------------------------ |
| Does not provide stable Pod names         | Provides stable Pod names                              |
| Pod names change when Pods are recreated  | Pod names remain the same after recreation             |
| Does not provide stable DNS identities    | Provides stable DNS identities                         |
| Pods are interchangeable                  | Each Pod has a unique identity                         |
| Shared or optional storage                | Dedicated PVC for each Pod                             |
| No ordered Pod creation                   | Ordered Pod creation                                   |
| No ordered Pod deletion                   | Ordered Pod deletion                                   |
| No ordered scaling                        | Ordered scaling                                        |
| No ordered rolling updates                | Ordered rolling updates                                |
| Suitable for stateless applications       | Suitable for stateful applications                     |
| Best for web applications and APIs        | Best for databases and distributed systems             |
| Examples: Nginx, React, Spring Boot, APIs | Examples: MySQL, PostgreSQL, MongoDB, Kafka, Cassandra |

---

## Architecture

```text
                 Headless Service
                        |
        ---------------------------------
        |               |               |
      nginx-0         nginx-1         nginx-2
        |               |               |
   data-nginx-0   data-nginx-1   data-nginx-2
        PVC            PVC            PVC
```

---

## Real-World Example

```text
MySQL Cluster

mysql-0 (Primary)
     │
     ├── mysql-pvc-0

mysql-1 (Replica)
     │
     ├── mysql-pvc-1

mysql-2 (Replica)
     │
     ├── mysql-pvc-2
```

Each database instance maintains its own identity, storage, and network address.

---

## Prerequisites

* Minikube
* kubectl
* Docker Desktop

Start Minikube:

```bash
minikube start --driver=docker
```

Verify:

```bash
kubectl get nodes

kubectl get storageclass
```

---

## Repository Structure

```text
k8s-statefulset/
├── README.md
├── headless-service.yaml
└── statefulset.yaml
```

---

## Deploy Headless Service

Apply:

```bash
kubectl apply -f headless-service.yaml
```

Verify:

```bash
kubectl get svc
```

Expected:

```text
NAME                 TYPE        CLUSTER-IP
nginx-headless-svc   ClusterIP   None
```

---

## Deploy StatefulSet

Apply:

```bash
kubectl apply -f statefulset.yaml
```

Verify:

```bash
kubectl get statefulset

kubectl get pods

kubectl get pvc
```

Expected Pods:

```text
nginx-0
nginx-1
nginx-2
```

Expected PVCs:

```text
data-nginx-0
data-nginx-1
data-nginx-2
```

---

## Verify Stable Pod Identity

```bash
kubectl exec -it nginx-0 -- hostname
```

Expected:

```text
nginx-0
```

---

## Verify Stable DNS

```bash
kubectl exec -it nginx-0 -- getent hosts nginx-1.nginx-headless-svc
```

Expected:

```text
10.x.x.x nginx-1.nginx-headless-svc.default.svc.cluster.local
```

---

## Verify Persistent Storage

Create test data:

```bash
kubectl exec -it nginx-0 -- bash
```

Inside container:

```bash
echo "Hello StatefulSet" > /usr/share/nginx/html/index.html
```

Delete Pod:

```bash
kubectl delete pod nginx-0
```

Verify:

```bash
kubectl exec -it nginx-0 -- bash

cat /usr/share/nginx/html/index.html
```

Expected:

```text
Hello StatefulSet
```

---

## Scaling StatefulSet

### Scale Up

```bash
kubectl scale statefulset nginx --replicas=5
```

Expected:

```text
nginx-0
nginx-1
nginx-2
nginx-3
nginx-4
```

Additional PVCs:

```text
data-nginx-3
data-nginx-4
```

---

### Scale Down

```bash
kubectl scale statefulset nginx --replicas=2
```

Deletion Order:

```text
nginx-4
nginx-3
nginx-2
```

Verify PVCs are retained:

```bash
kubectl get pvc
```

Expected:

```text
data-nginx-0
data-nginx-1
data-nginx-2
data-nginx-3
data-nginx-4
```

Even though Pods are deleted, PVCs remain available.

---

## Rolling Update

Update image:

```yaml
image: nginx:alpine
```

Apply:

```bash
kubectl apply -f statefulset.yaml
```

Watch rollout:

```bash
kubectl get pods -w
```

Update Order:

```text
nginx-2
   ↓
nginx-1
   ↓
nginx-0
```

Verify:

```bash
kubectl describe pod nginx-0 | grep Image

kubectl describe pod nginx-1 | grep Image
```

Expected:

```text
Image: nginx:alpine
```

---

## Real-World Use Cases

StatefulSets are commonly used for:

* MySQL
* PostgreSQL
* MongoDB
* Cassandra
* Kafka
* Elasticsearch
* ZooKeeper
* Redis Cluster

---

## Interview Questions

1. What is a StatefulSet?
2. Why do we need StatefulSets?
3. What is the difference between Deployment and StatefulSet?
4. What is a Headless Service?
5. Why is a Headless Service required for StatefulSets?
6. How are Pod names generated in a StatefulSet?
7. What happens when a StatefulSet Pod is deleted?
8. What happens to PVCs when scaling down?
9. How do StatefulSets perform rolling updates?
10. Name some real-world StatefulSet use cases.

---

## StatefulSet Workflow

```text
StatefulSet
      │
      ▼
Creates Headless Service
      │
      ▼
Creates Stable Pod Names
      │
      ▼
Creates Dedicated PVCs
      │
      ▼
Provides Stable DNS
      │
      ▼
Supports Ordered Scaling
      │
      ▼
Supports Rolling Updates
```

---

## Key Takeaways

* StatefulSets manage stateful applications.
* Each Pod gets a stable identity.
* Each Pod gets a dedicated PVC.
* Headless Services provide stable DNS.
* Pods are created and deleted in order.
* Rolling updates happen sequentially.
* Data survives Pod recreation.
* PVCs remain after scale down.
* Ideal for databases and distributed systems.

---

## Cleanup

```bash
kubectl delete -f statefulset.yaml

kubectl delete -f headless-service.yaml
```

Verify cleanup:

```bash
kubectl get pods

kubectl get pvc

kubectl get svc
```