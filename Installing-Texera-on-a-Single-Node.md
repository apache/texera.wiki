Texera provides a Docker Compose setup for launching all core services and dependencies on a single machine.

## Prerequisites

Before starting, make sure your computer meets the minimum hardware requirement:
- 2 CPU cores
- 4GB of memory
- 20GB of free disk space

For better performance, we recommend:
- 8 CPU cores
- 16GB of memory
- 50GB of free disk space

You also need to install and launch Docker Desktop on your computer. Choose the right installation link for your computer:

| Operating System | Installation Link |
|-----------------|-------------------|
| macOS | [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/) |
| Windows | [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/) |
| Linux | [Docker Desktop for Linux](https://docs.docker.com/desktop/install/linux-install/) |

After installing Docker Desktop, verify that Docker and Docker Compose are available by executing the below commands from the command line:
```bash
docker --version
docker compose version
```
You should see outputs like the following:
```
$ docker --version
Docker version 27.5.1, build 9f9e405
$ docker compose version
Docker Compose version v2.23.0-desktop.1
```


## Installation

1. Download the latest release tarball from the releases page
2. Extract the tarball to your desired location
3. Navigate to the `deployment/single-node` directory

## Launch Texera

Run the following command to start Texera:

```bash
docker compose up
```

The system is ready when you see the following content showing in the terminal:
```
...
texera-example-data-loader         | [INFO] Workflow upload process completed!
texera-example-data-loader         | Texera Example Data has been loaded successfully!
...
```

## Access Texera

Open your browser and navigate to:
```
http://localhost:8080
```

To create your first account:
1. Click "About" in the left navigation bar
2. Click "Sign Up"
3. Enter your desired username and password

## Stop, Restart & Uninstall Texera

### Stop
Press `Ctrl+C` in the terminal or close the terminal window. Your data will be preserved.

### Restart
Run `docker compose up` in the `deployment/single-node` directory.

### Uninstall
To remove Texera and all data:
```bash
docker compose down -v
```
> ⚠️ Warning: This will permanently delete all stored data.

## Advanced Settings

### Use R in Texera
To enable support:
1. Open `docker-compose.yml`
2. Find the `computing-unit-master` service section
3. Change the image line from:
   ```yaml
   image: texera/computing-unit-master:single-node
   ```
   to:
   ```yaml
   image: texera/computing-unit-master:single-node-R
   ```

### Run Texera on different ports
By default, Texera uses:
- Port 8080 for web interface
- Port 9000 for backend services

To change these ports:
1. Open `docker-compose.yml`
2. For web interface port (8080):
   - Find the `nginx` service section
   - Change the port mapping from `"8080:80"` to your desired port, e.g., `"8081:80"`
3. For backend port (9000):
   - Find the `backend` service section
   - Change the port mapping from `"9000:9000"` to your desired port, e.g., `"9001:9000"`
4. If you changed the web interface port, also update `nginx.conf`:
   - Find the `listen` directive
   - Change `listen 80;` to `listen 8081;` (or your chosen port)