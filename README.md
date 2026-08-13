# AWS EC2 Multi-Node Kubernetes Deployment: Medilite-Plus Web Application

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

## Project Overview

This project demonstrates the setup of a multi-node Kubernetes cluster hosted on AWS EC2 infrastructure to deploy and manage Medilite-Plus, an Nginx-backed web application.

The deployment highlights core container orchestration concepts including cluster initialization with kubeadm, node joining, pod replication across worker nodes, declarative manifest configurations, and automated self-healing.

---

## Infrastructure Summary

| Resource Component | Details | Description |
| :--- | :--- | :--- |
| Cloud Provider | AWS EC2 | 3 Ubuntu 22.04 LTS Instances |
| Control Plane | 172.31.24.184 | Master node initialized via kubeadm init |
| Worker Nodes | Node 1 & Node 2 | Joined using token authentication |
| Image Repository | anveshpanjala/nginx-mediplus-lite:latest | Custom Nginx web application |
| Deployment Replicas | 2 | Load-balanced across worker nodes |

---

## Kubernetes Deployment Syntax

The application is deployed using the following Kubernetes Deployment manifest (deployment.yml):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: anveshpanjala/nginx-mediplus-lite:latest
        ports:
        - containerPort: 80
```

---

## Step-by-Step Deployment Guide

### 1. Cluster Initialization & Node Joining

On the Master Node, initialize the cluster:
```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

Configure local kubectl access:
```bash
mkdir -p /root/.kube
sudo cp -i /etc/kubernetes/admin.conf /root/.kube/config
sudo chown 0:0 /root/.kube/config
```

On Worker Node 1 and Worker Node 2, join the cluster:
```bash
sudo kubeadm join 172.31.24.184:6443 --token <your-token> --discovery-token-ca-cert-hash sha256:<your-hash>
```

---

### 2. Deploying & Exposing Application

Apply deployment and expose via NodePort:
```bash
kubectl apply -f deployment.yml
kubectl expose deployment nginx-deployment --type=NodePort --port=80
```

---

## Verification Commands

```bash
kubectl get nodes -o wide
kubectl get deployments
kubectl get pods -o wide
kubectl get svc nginx-deployment
```
