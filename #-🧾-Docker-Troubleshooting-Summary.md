

| 🧩 **Category** | ⚠️ **Common Issue** | 🧠 **Root Cause / Description** | 🛠️ **Quick Fix / Command** |
|------------------|--------------------|----------------------------------|-----------------------------|
| 🚀 **Container Startup** | Container crashes immediately | Wrong `CMD` or missing environment variables; dependencies not loaded properly | Check logs using `docker logs <container_id>` and fix `ENTRYPOINT` or environment variables |
| 🌐 **Networking** | `Connection refused` / Unreachable container | Incorrect port mapping, missing network bridge, or container not listening on correct port | Verify ports with `docker ps`, inspect network, or recreate bridge using `docker network prune && docker network create bridge` |
| 🧱 **Image Build** | `COPY failed: file not found` | Invalid file path or missing files in Docker build context | Check build context; rebuild without cache using `docker build --no-cache -t myapp:latest .` |
| 🧺 **Volume / Mounts** | `Permission denied` or files not syncing | Host folder permissions mismatch or missing directory | Fix with `sudo chown -R $USER:$USER /data`; use named volumes (`docker volume create`) |
| 🧩 **Docker Compose** | YAML syntax or dependency errors | Indentation errors, invalid service names, or missing `.env` file | Validate file with `docker-compose config`; verify all dependencies and `.env` |
| ⚓ **Port Conflicts** | `Bind for 0.0.0.0:<port> failed: port is already allocated` | Host port is already in use by another process or container | Identify with `sudo lsof -i :<port>`; kill process or remap port with `-p 8081:80` |
| 💾 **Resource Limits** | `OOMKilled` / container stopped unexpectedly | Memory or CPU limits exceeded | Monitor with `docker stats`; increase limits using `--memory="1g" --cpus="1.5"` |
| 📜 **Logs / Debugging** | Empty or missing logs | Log file not correctly configured or redirected | Use `docker logs -f <container_id>`; attach shell using `docker exec -it <container_id> bash` |
| 🧹 **Disk Space** | `no space left on device` | Old or unused containers, images, and volumes occupying space | Clean up system using `docker system prune -a --volumes`; check usage via `docker system df` |
| ☁️ **AWS EC2 Deployment** | Container unreachable externally | Security group inbound rules missing; incorrect port forwarding | Add inbound rules in AWS Security Group; verify EC2 host-port mapping |
| 🤖 **Ansible Integration** | `Got permission denied while connecting to Docker daemon` | Ansible user lacks access to Docker socket or Python Docker SDK missing | Add user to docker group `sudo usermod -aG docker ansible`; install SDK `pip install docker` |
| 🔁 **CI/CD Pipelines** | `docker push` / `build` failure in pipeline | Missing Docker credentials or registry authentication | Add credentials to CI/CD secrets; use `docker login -u $DOCKER_USER -p $DOCKER_PASS` |
| 🌀 **Image Cache Reuse** | Container still using old image | Docker reused cached image layers even after deletion | Force rebuild `docker build --no-cache -t myapp:latest .`; clear cache `docker image prune -f` |
| 📈 **Auto Scaling / Infra Deploy** | New container misconfigured after scale-up | Configuration not applied on new instances | Use automation tools (Ansible, cloud-init, or startup scripts) to apply configuration during scaling events |

---

### 💡 General Best Practices

| ✅ **Action** | 🧭 **Purpose** | 💻 **Command / Example** |
|---------------|----------------|---------------------------|
| Inspect all containers | Identify running/stopped containers | `docker ps -a` |
| View logs quickly | Debug application or system issues | `docker logs -f <container_id>` |
| Rebuild cleanly | Avoid cached layers | `docker build --no-cache -t app:v2 .` |
| Remove unused resources | Free up disk space | `docker system prune -a --volumes` |
| Check resource usage | Identify memory or CPU bottlenecks | `docker stats` |
| Verify image source | Prevent using wrong image version | `docker inspect <container_id> | grep Image` |

While building Docker images, encountered the error “Temporary failure resolving”, which usually occurs due to DNS resolution issues within the Docker build environment. To fix this, updated Docker’s daemon configuration using the following steps:

sudo vi /etc/docker/daemon.json


Then, I added the DNS configuration below:

{ "dns": ["8.8.8.8", "4.4.4.4"] }


After saving the file, I restarted Docker with:

sudo systemctl restart docker


Alternatively, connecting to a different network (such as another Wi-Fi or mobile hotspot) can also resolve this issue.
For more details, refer to this helpful discussion: [AskUbuntu – Temporary Failure Resolving Error](https://askubuntu.com/questions/91543/apt-get-update-fails-to-fetch-files-temporary-failure-resolving-error)
.

Another common issue faced was port conflicts, where a container failed to start because the required port was already in use. For example, if port 80 was occupied by Apache, resolved it by stopping the service:

sudo systemctl stop apache2


After that, restarting the container or updating the port mapping in the docker-compose.yml file (e.g., changing "8080:80") fixed the problem.

Sometimes, a container would fail to start because a dependent service (such as a database, cache, or API) was not running. In such cases, just checked the container status with:

docker ps --filter "name=<dependent_service>"


and started it if necessary:

docker start <dependent_service>


Lastly, it’s important to check for version mismatches between Docker, Docker Compose, and the images being used. Running the following commands helped ensure compatibility:

docker --version
docker-compose version


If mismatches were found, updating Docker and Compose to their latest stable versions resolved most build and runtime inconsistencies.

Overall, these steps—addressing DNS errors, port conflicts, dependency containers, and version mismatches—have proven to be reliable solutions for most real-world Docker troubleshooting scenarios.

---

🧰 **Author:** Rajani
📅 **Last Updated:** November 2025  
📍 **Version:** v2.1 – Tabular Detailed Summary  
📘 **Focus:** Quick diagnosis & resolution for common Docker runtime issues in DevOps and Cloud Environments.

---
