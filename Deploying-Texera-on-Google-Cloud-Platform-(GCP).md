## Prerequisites

- You have access to an `autopilot` GKE cluster with default settings.
- `gcloud`, `kubectl`, and `helm` are installed (Cloud Shell includes these).
- Permissions to allocate static IPs and deploy Helm charts.
- Your cluster should be able to allocate at least 8 vCPUs, 20 GB of memory and 100 GB disk.

---
## 0. Create an Autopilot GKE cluster

> 💡 Note: If you already have a GKE cluster and wish to use it for deploying Texera, you can skip this step and proceed directly to Step 1.

Navigate to GCP console -> Kubernetes Engine -> Clusters. Click on the `create` button.

<img width="2318" alt="step0 1" src="https://github.com/user-attachments/assets/081720e9-96a2-41cc-bd4c-49363099d3bb" />

Use all default values to create a cluster. You can also customize the cluster accordingly if you need to.
After 5-10 minutes, you should be able to see the status of your cluster to be a green checkmark(<img width="25" alt="step0 0" src="https://github.com/user-attachments/assets/e949dfb3-9699-40e1-a963-08f1bcdd1f57" />) state, with 0 vCPUs and 0 memory usage.
<img width="2052" alt="step0 2" src="https://github.com/user-attachments/assets/bd336251-efc8-4611-bc2a-6ca7870b5fbe" />
Click the 3-dots on the right, choose "connect".
<img width="2046" alt="step0 3" src="https://github.com/user-attachments/assets/6d1fc432-2dd1-4a9e-a778-b35412613734" />
In the pop-up window, click "Run in Cloud Shell".
<img width="977" alt="step0 4" src="https://github.com/user-attachments/assets/b367d130-09ef-4017-a501-6e46970ab51b" />




## 1. Prepare Texera Installation

After accessing your cluster using Cloud Shell, execute the following bash commands:

```bash
git clone https://github.com/Texera/texera.git
cd texera/deployment/k8s
cd texera-helmchart/
helm dependency build
cd ..
```

---

## 2. Reserve Two Static IPs (for Texera and MinIO)

Execute the bash command line by line. Replace `<YOUR_PROJECT_REGION>` and `<YOUR_PROJECT_NAME>` with your values:

```bash
# Static IP for Texera Ingress
gcloud compute addresses create texera-ip \
  --region=<YOUR_PROJECT_REGION> \
  --project=<YOUR_PROJECT_NAME>

gcloud compute addresses describe texera-ip \
  --region=<YOUR_PROJECT_REGION> --format="get(address)"

# Static IP for MinIO Ingress
gcloud compute addresses create minio-ip \
  --region=<YOUR_PROJECT_REGION> \
  --project=<YOUR_PROJECT_NAME>

gcloud compute addresses describe minio-ip \
  --region=<YOUR_PROJECT_REGION> --format="get(address)"
```

Take note of the two IPs: `<TEXERA_STATIC_IP>` and `<MINIO_STATIC_IP>`.

---

## 3. Install Two NGINX Ingress Controllers

Execute the following bash commands.

### Texera Ingress Controller

```bash
helm install nginx-texera ingress-nginx/ingress-nginx \
  --namespace texera --create-namespace \
  --set controller.ingressClassResource.name=nginx \
  --set controller.ingressClassResource.controllerValue="k8s.io/ingress-nginx" \
  --set controller.ingressClass=nginx \
  --set controller.service.loadBalancerIP=<TEXERA_STATIC_IP> \
  --set controller.service.annotations."cloud\.google\.com/load-balancer-type"="External" \
  --set rbac.create=true
```

### MinIO Ingress Controller

```bash
helm install nginx-minio ingress-nginx/ingress-nginx \
  --namespace texera \
  --set controller.ingressClassResource.name=nginx-minio \
  --set controller.ingressClassResource.controllerValue="k8s.io/nginx-minio" \
  --set controller.ingressClass=nginx-minio \
  --set controller.service.loadBalancerIP=<MINIO_STATIC_IP> \
  --set controller.service.annotations."cloud\.google\.com/load-balancer-type"="External" \
  --set rbac.create=true
```

---

## 4. Modify `values.yaml` in `texera-helmchart/`

In the current directory, open `texera-helmchart/values.yaml` in your preferred editor and apply the following changes:

### Find and replace the default storage class

```diff
- storageClass: local-path
+ storageClass: standard-rwo
```

### Enable MinIO Ingress
```diff
minio:
   mode: standalone
   customIngress:
-    enabled: false
-    ingressClassName: ""
-    texeraHostname: ""
+    enabled: true
+    ingressClassName: "nginx-minio"
+    texeraHostname: "<TEXERA_STATIC_IP>"  # This should be the external IP for Texera
```

### Update MinIO's pre-signed endpoint

```diff
- pre_signed_endpoint: http://localhost:31000
+ pre_signed_endpoint: http://<MINIO_STATIC_IP>
```

### Disable default hostname for ingress (use static IP)

```diff
ingressPaths:
  enabled: true
- hostname: "localhost"
+ hostname: ""
```

---

## 5. Deploy Texera

Execute the following bash command.

```bash
helm install texera texera-helmchart --namespace texera --create-namespace
```

---

## Done!

It may take 10-15 minutes to fully launch the deployment. After all services are up, you should now be able to access:

- **Texera Web UI**: `http://<TEXERA_STATIC_IP>`