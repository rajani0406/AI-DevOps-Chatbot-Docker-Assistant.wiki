🛠 Docker Troubleshooting Guide
1️⃣ Inspect Running Containers
docker ps -a  # List all containers with status

2️⃣ Access a Container Shell
docker exec -it <container_name_or_id> bash

3️⃣ Stop and Remove All Containers (if needed)
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)

4️⃣ Inspect Container Filesystem or Logs
docker exec -it <container_name_or_id> ls -l /app/app/data/db
docker logs <container_name_or_id>

5️⃣ Clean Up Docker System
docker system prune -a -v

6️⃣ If a Container Is Not Starting

Check logs:

docker logs <container_name_or_id>


Check for port conflicts:

sudo lsof -i :<port>


Ensure volumes and file permissions are correct

Try restarting the container manually

Remove the container and pull a fresh image if issues persist

7️⃣ Networking Troubleshooting
docker network ls                     # List all networks
docker network inspect <network>      # Inspect a specific network
docker network connect <net> <ctr>    # Reconnect container to a network
docker exec -it <ctr> ping 8.8.8.8   # Test connectivity
sudo systemctl restart docker         # Restart Docker networking
sudo iptables -F && sudo systemctl restart docker  # Reset firewall

8️⃣ Volume & Storage Troubleshooting
docker volume ls
docker volume inspect <volume_name>
docker volume rm <volume_name>
docker run -v /host/path:/container/path <image_name>
ls -l /path/to/volume && chmod -R 755 /path/to/volume  # Fix permissions

9️⃣ Docker Compose Troubleshooting
docker-compose ps
docker-compose logs -f
docker-compose down && docker-compose up -d
docker-compose config

🔟 Kubernetes (K8s) Quick Fixes
kubectl get pods -A
kubectl describe pod <pod_name>
kubectl logs <pod_name>
kubectl get svc
kubectl rollout restart deploy/<deployment>
kubectl get events --sort-by=.metadata.creationTimestamp

📦 11️⃣ Port Conflict Troubleshooting
sudo lsof -i :80
sudo fuser -k 80/tcp

📚 More Useful Resources

🔗 [Essential DevOps Commands](https://www.linkedin.com/pulse/essential-devops-commands-you-should-know-examples-your-khajuria-inq7c/)

🧩 [Why /entrypoint.sh Works in MySQL:8.0 but Fails in MySQL:8](https://www.linkedin.com/pulse/why-entrypointsh-works-mysql80-fails-mysql8-how-i-found-khajuria-cfm9c/)

🚨 [PHP 8.0 Build Failure on Ubuntu 20.04](https://www.linkedin.com/pulse/php-80-build-failure-ubuntu-2004-focal-heres-why-how-i-khajuria-ncvrc/)

🌐 [Docker Build Failing with DNS Errors](https://www.linkedin.com/pulse/docker-build-failing-dns-errors-heres-how-i-fixed-ubuntu-khajuria-uyzpc/)

✅ Tip: Follow these steps to resolve most Docker, Compose, and Kubernetes issues effectively.