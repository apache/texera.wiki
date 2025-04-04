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

Download [texera-single-node-release](https://github.com/Texera/texera/releases/download/1.0.0/texera-single-node-release-1-0-0.zip) and extract it.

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

> Note: Texera does NOT support R operators by default. To enable R support, refer to the [Advanced Settings](#advanced-settings) section.

## Stop, Restart, and Uninstall Texera

### Stop
Press `Ctrl+C` in the terminal. 

If you closed the terminal already, you can stop Texera by opening a new terminal and going to the extracted installation folder to run `docker compose stop`:
```bash
cd texera-single-node-release-1-0-0
docker compose stop
```

### Restart
Same as the way you [launch Texera](#launch-texera).

### Uninstall
To remove Texera and all its data, go to extracted installation folder and run the following command:
```bash
cd texera-single-node-release-1-0-0
docker compose down -v
```
> ⚠️ Warning: This will permanently delete all the data used by Texera.

## Advanced Settings

Before making any of the changes below, please [stop Texera](#stop) first. Once you finish the changes, [restart Texera](#restart) to apply them.

All settings are changing the `docker-compose.yml` file in the installation folder.

### Enable Support of the R Programming Language
To support R UDF operators:
- Find `computing-unit-master` section and change the image tag from `single-node-release-1-0-0` to `single-node-release-1-0-0-R`

### Run Texera on other ports
By default, Texera uses:
- Port 8080 for its web service
- Port 9000 for its MinIO storage service

To change these ports:
- For Texera port (8080): 
  - Find the `nginx` service section and change the port mapping from `"8080:8080"` to your desired port mapping, e.g., `"8081:8080"`.
  - Find the `texera-access-message` service section and change the port in `${TEXERA_HOST}:8080` to be your desired port, e.g. `${TEXERA_HOST}:8081`
- For MinIO port (9000): 
  - Find the `minio` service section and change the port mapping from `"9000:9000"` to your desired port mapping, e.g., `"9001:9000"`.
  - Find the `lakefs` service section and update the port number of the `LAKEFS_BLOCKSTORE_S3_PRE_SIGNED_ENDPOINT`.

### Save Texera data to certain locations
By default, Docker manages Texera's data locations. To change them to your specified locations:
- Find the `persistent volumes` section. For each data volume you want to specify, add the following configuration:
   ```yaml
   volume_name:
     driver: local
     driver_opts:
       type: none
       o: bind
       device: /path/to/your/local/folder
   ```
   For example, to specify a certain folder to store `workflow_result_data`, add the following:
   ```yaml
   workflow_result_data:
     driver: local
     driver_opts:
       type: none
       o: bind
       device: /path/to/your/local/folder
   ```