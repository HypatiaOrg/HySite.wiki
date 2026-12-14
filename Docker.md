# Docker

We use Docker to manage the services that comprise the website and to run the data processing pipeline.
For Docker installation see the [Recommended Software](https://github.com/HypatiaOrg/HySite/wiki/Recommended-Software#docker) wiki page.

Navigate your terminal to the `HySite` directory that has the docker `compose.yaml` file

# Check that the Docker daemon is running
```bash
docker version
```

You should see the versions of the Docker Client and Server.

An example output is shown below. If the Docker **Server** is not running, you will only see the Client version. 
Start the Docker daemon by running DockerDesktop on your computer https://docs.docker.com/desktop/, 
or starting the Docker service a Linux server https://docs.docker.com/engine/daemon/start/


```
Client:
 Version:           27.3.1
 API version:       1.47
 Go version:        go1.22.7
 Git commit:        ce12230
 Built:             Fri Sep 20 11:38:18 2024
 OS/Arch:           darwin/arm64
 Context:           desktop-linux

Server: Docker Desktop 4.35.1 (173168)
 Engine:
  Version:          27.3.1
  API version:      1.47 (minimum version 1.24)
  Go version:       go1.22.7
  Git commit:       41ca978
  Built:            Fri Sep 20 11:41:19 2024
  OS/Arch:          linux/arm64
  Experimental:     false
 containerd:
  Version:          1.7.21
  GitCommit:        472731909fa34bd7bc9c087e4c27943f9835f111
 runc:
  Version:          1.1.13
  GitCommit:        v1.1.13-0-g58aa920
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

```



# pull new versions of the images
This is the way to update NGINX and MongoDB images
```bash
docker compose pull
```

# To run in the background
```bash
docker compose up --build --detach
```

# To run in the foreground and view logs actively
```bash
docker compose up --build
```

Use `control-c` to exit and free up the terminal

# to close the containers and free up resources
```bash
docker compose down
```

# Delete all cached data not being used by running containers

Do this periodically to free up space on your own computer.

> [!WARNING]
> Do not run this on the website server. The weekly update job prunes unused images itself, and this command
> would delete the `:previous` images it keeps for a rollback
> (see [Keeping the Server Up to Date](https://github.com/HypatiaOrg/HySite/wiki/Keeping-the-Server-Up-to-Date)).

```bash
docker system prune --all --force
```