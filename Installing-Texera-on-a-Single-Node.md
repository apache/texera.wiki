This document describes how to set up and run Texera on a single machine using "Docker Compose".

## Prerequisites

Before starting, make sure your computer meets the following requirements:

| Resource Type | Minimum | Recommended |
|-------------|---------|-------------|
| CPU Cores   | 2       | 8          |
| Memory      | 4GB     | 16GB       |
| Disk Space  | 20GB    | 50GB       |

You also need to install and launch Docker Desktop on your computer. Choose the right installation link for your computer:

| Operating System | Installation Link |
|-----------------|-------------------|
| macOS | [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/) |
| Windows | [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/) |
| Linux | [Docker Desktop for Linux](https://docs.docker.com/desktop/install/linux-install/) |

After installing Docker Desktop, verify that Docker and Docker Compose are available by running the following commands from the command line:
```bash
docker --version
docker compose version
```
You should see outputs like the following (your versions may be different):
```
$ docker --version
Docker version 27.5.1, build 9f9e405
$ docker compose version
Docker Compose version v2.23.0-desktop.1
```


## Download Texera Installer (a few kilobytes)

Download [texera-single-node-release](https://drive.google.com/file/d/1zZDYoQu9Kis6ecYh2l9aI4zwK5V8FrF_/view?usp=sharing) and extract it.

## Launch Texera

Go to the extracted directory using the following command:
```
cd texera-single-node-release-1-0-0
```

Run the following command to start Texera:

```bash
docker compose up
```

The system is ready when you see the following content in the terminal:
```
...
texera-access-message              | ===============================================
texera-access-message              | Texera is ready!
texera-access-message              | ===============================================
texera-access-message              | 
texera-access-message              | To access Texera, open your browser and navigate to:
texera-access-message              |     http://localhost:8080
texera-access-message              | 
texera-access-message              | The following account has been created for you:
texera-access-message              |     Username: texera
texera-access-message              |     Password: texera
texera-access-message              | 
texera-access-message              | ===============================================
```

Open your browser and navigate to:
```
http://localhost:8080
```

An account `texera` with password `texera` is setup and pre-filled for you. You can click on the `Sign In` button to login, 
<img width="1715" alt="texera-single-node-instruction" src="https://github.com/user-attachments/assets/d853f94e-7245-4fd5-aca1-eb9424976f09" />

and you should see the following page: 
<img width="1707" alt="Screenshot 2025-04-02 at 11 59 37 PM" src="https://github.com/user-attachments/assets/75583155-dd94-4596-8f09-38c9905da33b" />


## Stop, Restart, and Uninstall Texera

### Stop
Press `Ctrl+C` in the terminal or close the terminal window. Your data will be preserved.

### Restart
Same as the way you [launch Texera](#launch-texera).

### Uninstall
To remove Texera and all its data, run the following command:
```bash
docker compose down -v
```
> ⚠️ Warning: This will permanently delete all the data used by Texera.

## Advanced Settings

### Enable Support of the R Programming Language
To support R UDF operators, do the following:
1. Stop Texera 
2. In the installation folder, edit the file `docker-compose.yml` 
3. Find the `computing-unit-master` service section
4. Change the image tag from `single-node-release-1-0-0` to `single-node-release-1-0-0-R`
5. Lauch Texera again.  Notice that it will pull a large Docker image for R of ~3 GB.

### Run Texera on other ports
By default, Texera uses:
- Port 8080 for its web interface
- Port 9000 for its MinIO service

To change these ports:
1. Open `docker-compose.yml`
2. For web interface port (8080):
   - Find the `nginx` service section
   - Change the port mapping from `"8080:8080"` to your desired port mapping, e.g., `"8081:8080"`
3. For the MinIO port (9000):
   - Find the `minio` service section
   - Change the port mapping from `"9000:9000"` to your desired port mapping, e.g., `"9001:9000"`

### Map Volumes to Local Directories
By default, Docker manages its volume locations. To change them to your own directories:
1. Open `docker-compose.yml`
2. Find the `volumes` section under COMMENTS
3. For each volume you want to map, add the following configuration:
   ```yaml
   volume_name:
     driver: local
     driver_opts:
       type: none
       o: bind
       device: /path/to/your/local/directory
   ```
   For example, to map the workflow result data:
   ```yaml
   workflow_result_data:
     driver: local
     driver_opts:
       type: none
       o: bind
       device: /path/to/your/workflow_results
   ```