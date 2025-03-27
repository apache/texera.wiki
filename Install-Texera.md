To install Texera, you may choose one of the two supported architectures depending on your needs:

- **Single Node Deployment**: ideal for quickly starting Texera on a local machine or testing deployments serving a small number of users.

- **Kubernetes-based Deployment**: recommended for production-level deployments at scale, supporting high availability serving a larger number of users.

## Single Node Deployment

Texera provides a Docker Compose setup for launching all core services and dependencies on a single machine.

### Prerequisites

Before starting, ensure you have the following:
- **Git** - Refer to https://git-scm.com/ for how to install Git;

- **Running Docker Engine with Docker Compose support** - Refer to https://docs.docker.com/get-started/ for how to install and launch Docker;

   > For 1st-time Docker users, we recommend you to directly install and launch [Docker Desktop](https://docs.docker.com/get-started/get-docker/).

- Make sure ports **8080** and **9000** are free (not used by other processes on your host);

### Install Texera

Open a Terminal and execute the following commands:

```bash
git clone https://github.com/Texera/texera.git
cd texera/deployment/single-node
```
to clone the Texera repository and navigate to the `deployment/single-node` directory.

### Launch Texera

Run the following command to start all services:

```bash
docker compose up
```

This command will pull the necessary Docker images from [Texera Docker Image Repository](https://hub.docker.com/u/texera) and launch the following containers:

- Texera core services: community service, file service, workflow editing service, and execution service
- Dependent services: PostgreSQL database, MinIO object storage, and lakeFS versioning service

Docker will also create three named volumes — `postgres`, `minio`, and `workflow-result` — to persist system metadata and workflow input/output data. These volumes ensure your data is preserved across reboots and terminations.

Once you see the following content showing in your terminal:
```
...
texera-computing-unit-master       | [2025-03-27 05:34:44,977] [INFO] [io.dropwizard.server.ServerFactory] [main] - Starting ComputingUnitMaster 
texera-computing-unit-master       | [2025-03-27 05:34:45,017] [INFO] [org.eclipse.jetty.setuid.SetUIDListener] [main] - Opened application@3b663112{HTTP/1.1,[http/1.1]}{0.0.0.0:8085} 
texera-computing-unit-master       | [2025-03-27 05:34:45,040] [INFO] [io.dropwizard.websockets.WebsocketBundle] [main] - Registering websocket endpoints: 
texera-computing-unit-master       | 
texera-computing-unit-master       |     WS      /wsapi/workflow-websocket (edu.uci.ics.texera.web.resource.WorkflowWebsocketResource)
texera-computing-unit-master       |  
texera-computing-unit-master       | [2025-03-27 05:34:45,041] [INFO] [org.eclipse.jetty.server.Server] [main] - jetty-9.4.40.v20210413; built: 2021-04-13T20:42:42.668Z; git: b881a572662e1943a14ae12e7e1207989f218b74; jvm 11.0.26+4 
texera-computing-unit-master       | [2025-03-27 05:34:45,049] [INFO] [org.eclipse.jetty.server.session] [main] - DefaultSessionIdManager workerName=node0 
texera-computing-unit-master       | [2025-03-27 05:34:45,049] [INFO] [org.eclipse.jetty.server.session] [main] - No SessionScavenger set, using defaults 
texera-computing-unit-master       | [2025-03-27 05:34:45,049] [INFO] [org.eclipse.jetty.server.session] [main] - node0 Scavenging every 600000ms 
texera-computing-unit-master       | [2025-03-27 05:34:45,232] [WARN] [org.glassfish.jersey.internal.inject.Providers] [main] - A provider org.eclipse.jetty.server.session.SessionHandler registered in SERVER runtime does not implement any provider interfaces applicable in the SERVER runtime. Due to constraint configuration problems the provider org.eclipse.jetty.server.session.SessionHandler will be ignored.  
texera-computing-unit-master       | [2025-03-27 05:34:45,286] [INFO] [io.dropwizard.jersey.DropwizardResourceConfig] [main] - The following paths were found for the configured resources:
texera-computing-unit-master       | 
texera-computing-unit-master       |     NONE
texera-computing-unit-master       |  
texera-computing-unit-master       | [2025-03-27 05:34:45,286] [INFO] [org.eclipse.jetty.server.handler.ContextHandler] [main] - Started i.d.j.MutableServletContextHandler@304cad3a{/,null,AVAILABLE} 
texera-computing-unit-master       | [2025-03-27 05:34:45,295] [INFO] [org.eclipse.jetty.server.AbstractConnector] [main] - Started application@3b663112{HTTP/1.1,[http/1.1]}{0.0.0.0:8085} 
texera-computing-unit-master       | [2025-03-27 05:34:45,295] [INFO] [org.eclipse.jetty.server.Server] [main] - Started @2546ms 
texera-computing-unit-master       | [2025-03-27 05:34:47,164] [INFO] [org.jooq.Constants] [scala-execution-context-global-60] - 
texera-computing-unit-master       |                                       
...
```
This means that the Texera has been successfully launched.

### Access Texera

Once all containers are up and running, open the following URL in your browser:

```
http://localhost:8080
```

You should see the Texera web interface like the following:

<img width="1708" alt="Screenshot 2025-03-25 at 10 08 08 PM" src="https://github.com/user-attachments/assets/08ae8192-14e6-493f-900e-49e7118ee49b" />

### Terminate Texera

To stop and remove the running containers:

```bash
docker compose down
```

If you want to delete all persisted volumes (e.g., system metadata and saved files), run the below command instead:

```bash
docker compose down -v
```

> ⚠️ Be cautious: removing volumes will permanently delete all stored data.

### Advanced Settings

You can customize Texera deployment settings by modifying the following files in the `deployment/single-node`:

- **`docker-compose.yml`** - This file contains the service specification and data persistency control. You can modify this file to adjust service port mapping and volume mounting. For example, if you want to mount the postgres data to a directory you specified, go search for `volumes` section under `postgres` and do the following change:
```yaml
postgres:
...
  volumes:
    # change the mounting of /var/lib/postgresql/data to your specified folder
    - /path/to/the/local/folder:/var/lib/postgresql/data
    # - postgres_data:/var/lib/postgresql/data
    ...
```

- **`.env`** – This file contains environment variables such as database credentials and execution engine setting.

- **`nginx.conf`** – NGINX is used as a reverse proxy to route requests to different Texera services. You can modify this file to adjust routing rules, add HTTPS support, or customize proxy settings.

## Kubernetes-based Deployment

### Prerequisites

- A running Kubernetes cluster
- [`helm`](https://helm.sh/) installed and configured
- Port `30080` is available on your host machine (for NodePort ingress access)

### Launch the Whole Stack

Run the following command in current directory :
```shell
helm install texera texera-helmchart --namespace texera-dev --create-namespace
```
This will create a release named `texera`, a namespace named `texera-dev` and all the deployments and services under the namespace `texera-dev`.

**Please wait for around 1 minute for all the pods to be ready**. 
Once all the pods are ready, the service should be accessible via http://localhost:30080.

Note: If you’re using a non-default kubeconfig, append `--kubeconfig /path/to/your/kubeconfig` to the helm command.

### Terminate the whole stack

Run the following command:
```shell
 helm uninstall texera --namespace texera-dev
```


### Advanced settings:
**Enable Ingress Controller**

If your Kubernetes cluster does not already have NGINX Ingress installed, enable it by setting:

```yaml
ingress-nginx:
  enabled: true
```

**Use a Custom Storage Class**

If you're using a custom storage class, update these fields in values.yaml:

```yaml
postgresql.primary.persistence.storageClass: your-storage-class
minio.persistence.storageClass: your-storage-class
```

**Configure HTTPS and Hostname**

To expose Texera under a custom domain with HTTPS:
  1. Set `ingressPaths.hostname` to your domain name
  2. Either:
     * Provide a TLS secret name: `ingressPaths.tlsSecretName`
     * Or specify a cert-manager issuer: `ingressPaths.clusterIssuer`

Make sure DNS points to your cluster and cert-manager is set up if using automatic TLS.
