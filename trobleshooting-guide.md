# --- Handle specific user intents ---

    if "troubleshoot" in question_lower or "troubleshooting" in question_lower:
        return (
         "🛠 **Docker Troubleshooting Guide**\n\n"
        "**1️⃣ Inspect running containers:**\n"
        "```bash\ndocker ps -a  # List all containers with status\n```\n\n"

        "**2️⃣ Access a container shell:**\n"
        "```bash\ndocker exec -it <container_name_or_id> bash\n```\n\n"

        "**3️⃣ Stop and remove all containers (if needed):**\n"
        "```bash\ndocker stop $(docker ps -a -q)\ndocker rm $(docker ps -a -q)\n```\n\n"

        "**4️⃣ Inspect container filesystem or logs:**\n"
        "```bash\ndocker exec -it <container_name_or_id> ls -l /app/app/data/db\ndocker logs <container_name_or_id>\n```\n\n"

        "**5️⃣ Clean up Docker system:**\n"
        "```bash\ndocker system prune -a -v\n```\n\n"

        "**6️⃣ If a container is not starting:**\n"
        "- Check logs with `docker logs <container_name_or_id>`\n"
        "- Check for port conflicts using `sudo lsof -i :<port>`\n"
        "- Ensure volumes and file permissions are correct\n"
        "- Try restarting the container manually\n"
        "- Remove the container and pull a fresh image if issues persist\n\n"

        "**7️⃣ Networking Troubleshooting:**\n"
        "```bash\n"
        "docker network ls                    # List all Docker networks\n"
        "docker network inspect <network>     # Inspect a specific network\n"
        "docker network connect <net> <ctr>   # Reconnect container to a network\n"
        "docker exec -it <ctr> ping 8.8.8.8   # Test connectivity inside container\n"
        "sudo systemctl restart docker        # Restart Docker networking\n"
        "sudo iptables -F && sudo systemctl restart docker  # Reset networking firewall\n"
        "```\n\n"

        "**8️⃣ Volume & Storage Troubleshooting:**\n"
        "```bash\n"
        "docker volume ls                     # List volumes\n"
        "docker volume inspect <volume_name>  # Inspect a specific volume\n"
        "docker volume rm <volume_name>       # Remove unused volume\n"
        "docker run -v /host/path:/container/path <image_name>  # Mount manually\n"
        "ls -l /path/to/volume && chmod -R 755 /path/to/volume  # Fix permissions\n"
        "```\n\n"

        "**9️⃣ Docker Compose Troubleshooting:**\n"
        "```bash\n"
        "docker-compose ps                   # Check service states\n"
        "docker-compose logs -f              # Tail logs for services\n"
        "docker-compose down && docker-compose up -d  # Recreate stack\n"
        "docker-compose config               # Validate YAML configuration\n"
        "```\n\n"

        "**🔟 Kubernetes (K8s) Quick Fixes:**\n"
        "```bash\n"
        "kubectl get pods -A                 # View all pods\n"
        "kubectl describe pod <pod_name>     # Inspect events and errors\n"
        "kubectl logs <pod_name>             # View logs\n"
        "kubectl get svc                     # Check exposed services\n"
        "kubectl rollout restart deploy/<deployment>  # Restart deployments\n"
        "kubectl get events --sort-by=.metadata.creationTimestamp  # Show cluster events\n"
        "```\n\n"

        "📦 **11️⃣ Port Conflict Troubleshooting:**\n"
        "```bash\n"
        "sudo lsof -i :80                    # Check if port 80 is in use\n"
        "sudo fuser -k 80/tcp                # Kill process using port 80\n"
        "```\n\n"

        "📚 **More Useful Resources:**\n"
        "- 🔗 [Essential DevOps Commands You Should Know](https://www.linkedin.com/pulse/essential-devops-commands-you-should-know-examples-your-khajuria-inq7c/?trackingId=jhzzWv0ZGJ9TZjKzer7npQ%3D%3D)\n"
        "- 🧩 [Why /entrypoint.sh Works in mysql:8.0 but Fails in mysql:8](https://www.linkedin.com/pulse/why-entrypointsh-works-mysql80-fails-mysql8-how-i-found-khajuria-cfm9c/?trackingId=M6fG%2F7LwT8mZ87gG1%2BJWYw%3D%3D)\n"
        "- 🚨 [PHP 8.0 Build Failure on Ubuntu 20.04 (Focal)? Here's the Fix](https://www.linkedin.com/pulse/php-80-build-failure-ubuntu-2004-focal-heres-why-how-i-khajuria-ncvrc/?trackingId=C%2F4WgPGJTzjyJOq3yyy5sg%3D%3D)\n"
        "- 🌐 [Docker Build Failing with DNS Errors? Here's the Fix](https://www.linkedin.com/pulse/docker-build-failing-dns-errors-heres-how-i-fixed-ubuntu-khajuria-uyzpc/?trackingId=xw5z16mCGa2I5dEWzHJDlw%3D%3D)\n\n"

        "✅ Follow these steps to resolve most Docker, Compose, and Kubernetes issues effectively."
        )    