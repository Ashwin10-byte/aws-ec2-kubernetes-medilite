# aws-ec2-kubernetes-medilite
Multi-node Kubernetes cluster on AWS EC2 hosting the Medilite-Plus Nginx web application using declarative deployment manifests and kubeadm.
# AWS EC2 Multi-Node Kubernetes Deployment: Medilite-Plus Web Application

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

## 📌 Project Overview

This project demonstrates the setup of a multi-node **Kubernetes cluster hosted on AWS EC2** infrastructure to deploy and manage **Medilite-Plus**, an Nginx-backed web application. 

The deployment highlights core container orchestration concepts including cluster initialization with `kubeadm`, node joining, pod replication across worker nodes, declarative manifest configurations, and automated self-healing.

---

## 🏗️ System Architecture

The setup consists of 3 AWS EC2 instances functioning as a production-grade Kubernetes cluster hosting 2 replicated application Pods across the worker nodes.

```mermaid
graph TD
    subgraph AWS Cloud / VPC
        subgraph Control Plane / Master Node
            KM[EC2: Master Node<br/>kubeadm / API Server]
        end

        subgraph Worker Nodes
            N1[EC2: Worker Node 1]
            N2[EC2: Worker Node 2]
        end

        subgraph Kubernetes Cluster
            DEP[Deployment: nginx-deployment<br/>Replicas: 2]
            P1[Pod: medilite-plus<br/>Container Port 80]
            P2[Pod: medilite-plus<br/>Container Port 80]
        end
    end

    KM -->|Orchestrates| N1
    KM -->|Orchestrates| N2
    DEP -->|Manages| P1
    DEP -->|Manages| P2
    N1 --- P1
    N2 --- P2

    style KM fill:#1e293b,stroke:#3b82f6,stroke-width:2px,color:#fff
    style N1 fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#fff
    style N2 fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#fff
    style DEP fill:#0f172a,stroke:#8b5cf6,stroke-width:2px,color:#fff
    style P1 fill:#1e1e2e,stroke:#06b6d4,stroke-width:2px,color:#fff
    style P2 fill:#1e1e2e,stroke:#06b6d4,stroke-width:2px,color:#fff
