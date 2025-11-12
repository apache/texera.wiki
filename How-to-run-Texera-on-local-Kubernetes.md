# How to run Texera on local Kubernetes

This document explains how to run Texera on Kubernetes locally for development purposes.

---

## 1. Prerequisites

Before you begin, you will need a local Kubernetes cluster manager. We use **Minikube** in this instruction.

1.  [Install Minikube](https://minikube.sigs.k8s.io/docs/start/).
2.  Start your cluster:
    ```bash
    minikube start
    ```
3.  Verify that your node is running. You should see `minikube` in your node list when you run:
    ```bash
    kubectl get nodes
    ```

---

## 2. Install Texera using Helm

All the necessary Kubernetes files are located in the `bin/k8s` directory of this repository.

1.  Navigate to the `bin` directory:
    ```bash
    cd bin
    ```
2.  Install the Texera Helm chart. This command will install all Texera services into a new `texera-dev` namespace.
    ```bash
    helm install texera k8s --namespace texera-dev --create-namespace
    ```

> **Note:** If you get an error about missing Helm dependencies, navigate to the `k8s` directory and run the dependency update command, then try the installation again:
>
> ```bash
> cd k8s
> helm dependency update
> cd ..
> helm install texera k8s --namespace texera-dev --create-namespace
> ```

---

## 3. Verify the Installation

Wait for the required deployments to be in the `Running` state. You can check their status by running:

```bash
kubectl get deployments -n texera-dev