# Argo CD Multi-Cluster Deployment

A complete end-to-end setup demonstrating GitOps-based multi-cluster deployment using Argo CD. This project showcases how to manage multiple Kubernetes clusters from a centralized Argo CD control plane, enabling automated deployments, environment isolation, and secure cluster onboarding.

## Features

🌐 Centralized GitOps control plane using Argo CD

🏗️ Multi-cluster management (dev, stage, prod or any number of clusters)

🔐 Secure cluster onboarding using service accounts & RBAC

🔄 Automated application sync across clusters

📁 Declarative Kubernetes manifests stored in Git

🧩 Supports Helm, Kustomize, or plain YAML

📊 Health & status monitoring via Argo CD UI and CLI

⚙️ Works on EKS, AKS, GKE, or self-managed clusters