## Prerequisites

- You have access to an `autopilot` GKE cluster with default settings.
- `gcloud`, `kubectl`, and `helm` are installed (Cloud Shell includes these).
- Permissions to allocate static IPs and deploy Helm charts.
- Your cluster should be able to allocate at least 8 vCPUs, 20 GB of memory and 100 GB disk.

---

## 1. Prepare Texera Installation

Access your cluster using Cloud Shell, execute the following bash commands:

```bash
git clone https://github.com/Texera/texera.git
cd texera/deployment/k8s
cd texera-helmchart/
helm dependency build
cd ..
```

---

## 2. Reserve Two Static IPs (for Texera and MinIO)

Replace `<YOUR_PROJECT_REGION>` and `<YOUR_PROJECT_NAME>` with your values:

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

Open the file and make the following changes:

### Change the default storage class

```yaml
# Before:
storageClass: local-path

# After:
storageClass: standard-rwo
```

### Enable MinIO Ingress
```yaml
minio:
  mode: standalone

  customIngress:
    # Before:
    enabled: false
    ingressClassName: ""
    texeraHostname: ""

    # After:
    enabled: true
    ingressClassName: "nginx-minio"
    texeraHostname: "<TEXERA_STATIC_IP>"  # This should be the external IP for Texera
```

### Update MinIO's pre-signed endpoint

```yaml
# Before:
pre_signed_endpoint: http://localhost:31000

# After:
pre_signed_endpoint: http://<MINIO_STATIC_IP>
```

### Disable default hostname for ingress (use static IP)

```yaml
# Before:
hostname: "localhost"

# After:
hostname: ""
```

---

## 5. Deploy Texera

```bash
helm install texera texera-helmchart --namespace texera --create-namespace
```

---

## Done!

You should now be able to access:

- **Texera Web UI**: `http://<TEXERA_STATIC_IP>`