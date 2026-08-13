# AWS EC2 Multi-Node Kubernetes Deployment: Medilite-Plus Web Application

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

## 📌 Project Overview

This project demonstrates the setup of a multi-node **Kubernetes cluster hosted on AWS EC2** infrastructure to deploy and manage **Medilite-Plus**, an Nginx-backed web application. 

The deployment highlights core container orchestration concepts including cluster initialization with 

    ┌──────────────────────────────────────────────────────────┐
    │ KUBEADM                                                  │
    │ Easily bootstrap a secure Kubernetes cluster             │
    │                                                          │
    │ Please give us feedback at:                              │
    │ https://github.com/kubernetes/kubeadm/issues             │
    └──────────────────────────────────────────────────────────┘

Example usage:

    Create a two-machine cluster with one control-plane node
    (which controls the cluster), and one worker node
    (where your workloads, like Pods and Deployments run).

    ┌──────────────────────────────────────────────────────────┐
    │ On the first machine:                                    │
    ├──────────────────────────────────────────────────────────┤
    │ control-plane# kubeadm init                              │
    └──────────────────────────────────────────────────────────┘

    ┌──────────────────────────────────────────────────────────┐
    │ On the second machine:                                   │
    ├──────────────────────────────────────────────────────────┤
    │ worker# kubeadm join <arguments-returned-from-init>      │
    └──────────────────────────────────────────────────────────┘

    You can then repeat the second step on as many other machines as you like.

Usage:
  kubeadm [command]

Available Commands:
  certs       Commands related to handling kubernetes certificates
  completion  Output shell completion code for the specified shell (bash or zsh)
  config      Manage configuration for a kubeadm cluster persisted in a ConfigMap in the cluster
  help        Help about any command
  init        Run this command in order to set up the Kubernetes control plane
  join        Run this on any machine you wish to join an existing cluster
  kubeconfig  Kubeconfig file utilities
  reset       Performs a best effort revert of changes made to this host by 'kubeadm init' or 'kubeadm join'
  token       Manage bootstrap tokens
  upgrade     Upgrade your cluster smoothly to a newer version with this command
  version     Print the version of kubeadm

Flags:
      --add-dir-header           If true, adds the file directory to the header of the log messages
  -h, --help                     help for kubeadm
      --log-file string          If non-empty, use this log file (no effect when -logtostderr=true)
      --log-file-max-size uint   Defines the maximum size a log file can grow to (no effect when -logtostderr=true). Unit is megabytes. If the value is 0, the maximum file size is unlimited. (default 1800)
      --one-output               If true, only write logs to their native severity level (vs also writing to each lower severity level; no effect when -logtostderr=true)
      --rootfs string            [EXPERIMENTAL] The path to the 'real' host root filesystem.
      --skip-headers             If true, avoid header prefixes in the log messages
      --skip-log-headers         If true, avoid headers when opening log files (no effect when -logtostderr=true)
  -v, --v Level                  number for the log level verbosity

Additional help topics:
  kubeadm alpha      Kubeadm experimental sub-commands

Use "kubeadm [command] --help" for more information about a command., node joining, pod replication across worker nodes, declarative manifest configurations, and automated self-healing.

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
```

---

## 📋 Infrastructure Summary

| Resource Component | Details | Description |
| :--- | :--- | :--- |
| **Cloud Provider** | AWS EC2 | 3 Ubuntu 22.04 LTS Instances |
| **Control Plane** |  | Master node initialized via [init] Using Kubernetes version: v1.29.15
[preflight] Running pre-flight checks |
| **Worker Nodes** | Node 1 & Node 2 | Joined using token authentication |
| **Image Repository** |  | Custom Nginx web application |
| **Deployment Replicas** |  | Load-balanced across worker nodes |

---

## ⚙️ Kubernetes Deployment Syntax

The application is deployed using the following Kubernetes  manifest ():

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

## 🚀 Step-by-Step Deployment Guide

### **1. Cluster Initialization & Node Joining**

On the **Master Node**, initialize the cluster:
```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

Configure local kubectl controls the Kubernetes cluster manager.

 Find more information at: https://kubernetes.io/docs/reference/kubectl/

Basic Commands (Beginner):
  create          Create a resource from a file or from stdin
  expose          Take a replication controller, service, deployment or pod and expose it as a new Kubernetes service
  run             Run a particular image on the cluster
  set             Set specific features on objects

Basic Commands (Intermediate):
  explain         Get documentation for a resource
  get             Display one or many resources
  edit            Edit a resource on the server
  delete          Delete resources by file names, stdin, resources and names, or by resources and label selector

Deploy Commands:
  rollout         Manage the rollout of a resource
  scale           Set a new size for a deployment, replica set, or replication controller
  autoscale       Auto-scale a deployment, replica set, stateful set, or replication controller

Cluster Management Commands:
  certificate     Modify certificate resources
  cluster-info    Display cluster information
  top             Display resource (CPU/memory) usage
  cordon          Mark node as unschedulable
  uncordon        Mark node as schedulable
  drain           Drain node in preparation for maintenance
  taint           Update the taints on one or more nodes

Troubleshooting and Debugging Commands:
  describe        Show details of a specific resource or group of resources
  logs            Print the logs for a container in a pod
  attach          Attach to a running container
  exec            Execute a command in a container
  port-forward    Forward one or more local ports to a pod
  proxy           Run a proxy to the Kubernetes API server
  cp              Copy files and directories to and from containers
  auth            Inspect authorization
  debug           Create debugging sessions for troubleshooting workloads and nodes
  events          List events

Advanced Commands:
  diff            Diff the live version against a would-be applied version
  apply           Apply a configuration to a resource by file name or stdin
  patch           Update fields of a resource
  replace         Replace a resource by file name or stdin
  wait            Experimental: Wait for a specific condition on one or many resources
  kustomize       Build a kustomization target from a directory or URL

Settings Commands:
  label           Update the labels on a resource
  annotate        Update the annotations on a resource
  completion      Output shell completion code for the specified shell (bash, zsh, fish, or powershell)

Subcommands provided by plugins:

Other Commands:
  api-resources   Print the supported API resources on the server
  api-versions    Print the supported API versions on the server, in the form of "group/version"
  config          Modify kubeconfig files
  plugin          Provides utilities for interacting with plugins
  version         Print the client and server version information

Usage:
  kubectl [flags] [options]

Use "kubectl <command> --help" for more information about a given command.
Use "kubectl options" for a list of global command-line options (applies to all commands). access:
```bash
mkdir -p /root/.kube
sudo cp -i /etc/kubernetes/admin.conf /root/.kube/config
sudo chown 0:0 /root/.kube/config
```

On **Worker Node 1** and **Worker Node 2**, join the cluster:
```bash
sudo kubeadm join 172.31.24.184:6443 --token <your-token>     --discovery-token-ca-cert-hash sha256:<your-hash>
```

---

### **2. Deploying & Exposing Application**

Apply deployment and expose via NodePort:
```bash
kubectl apply -f deployment.yml
kubectl expose deployment nginx-deployment --type=NodePort --port=80
```

---

## 🔍 Verification Commands

```bash
kubectl get nodes -o wide
kubectl get deployments
kubectl get pods -o wide
kubectl get svc nginx-deployment
```
