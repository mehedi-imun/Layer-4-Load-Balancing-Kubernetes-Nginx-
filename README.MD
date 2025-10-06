# AWS K3s Cluster with Nginx Layer 4 Load Balancer

This project demonstrates setting up a lightweight Kubernetes cluster (K3s) on AWS EC2 instances, deploying a Flask application, and using Nginx as a Layer 4 load balancer to distribute traffic across worker nodes.

---

## Project Overview

- **K3s Cluster**: Lightweight Kubernetes cluster with 1 master and 2 worker nodes
- **Flask App**: Simple Python Flask application deployed on worker nodes
- **Nginx Load Balancer**: Layer 4 load balancer to distribute TCP traffic among worker nodes using NodePort
- **AWS Infrastructure**: Pulumi used to create VPC, Subnets, EC2 instances, Security Groups, and Key Pairs

---

## Architecture

```
[User Request]
      |
      v
[Nginx Layer 4 Load Balancer]
      |
      +------------------+
      |                  |
      v                  v
[Worker Node 1]    [Worker Node 2]
  Flask Pod          Flask Pod
NodePort: 30001    NodePort: 30001
      |
      v
Response back to user
```

- Users access the service via Nginx public IP
- Nginx distributes incoming requests to worker nodes on NodePort 30001
- Worker nodes run pods with Flask app

---

## Project Structure

```
aws-k3s-infra/
│
├── manifest/               # Kubernetes manifests
│   └── flask-server.yml   # Deployment + Service definitions
│
├── Pulumi/                 # Pulumi project files for AWS infra
│
├── nginx/                  # Nginx Dockerfile and config make it aws nginx server 
│
├── flask-server/           # Flask application & Dockerfile
│
├── .gitignore
└── README.md
```

---

## Prerequisites

- AWS account and credentials
- Pulumi installed
- Docker installed locally
- SSH access to EC2 instances
- Basic knowledge of Kubernetes and Docker

---

## Setup Instructions

### 1. Deploy AWS Infrastructure

Configure AWS CLI:
```bash
aws configure
```

Deploy Pulumi stack:
```bash
cd Pulumi
pulumi up
```

---

### 2. SSH Configuration

Configure `~/.ssh/config` to simplify SSH:

```bash
Host master
    HostName <master-ip>
    User ubuntu
    IdentityFile <path-to-key>.pem

Host worker1
    HostName <worker1-ip>
    User ubuntu
    IdentityFile <path-to-key>.pem

Host worker2
    HostName <worker2-ip>
    User ubuntu
    IdentityFile <path-to-key>.pem

Host nginx
    HostName <nginx-ip>
    User ubuntu
    IdentityFile <path-to-key>.pem
```

Set correct permissions:
```bash
chmod 600 <path-to-key>.pem
```

---

### 3. Install K3s Cluster

**On Master:**
```bash
ssh master
curl -sfL https://get.k3s.io | sh -
sudo cat /var/lib/rancher/k3s/server/node-token
```

**On Worker Nodes:**
```bash
# Worker 1
ssh worker1
curl -sfL https://get.k3s.io | K3S_URL=https://<master-private-ip>:6443 K3S_TOKEN=<token> sh -

# Worker 2
ssh worker2
curl -sfL https://get.k3s.io | K3S_URL=https://<master-private-ip>:6443 K3S_TOKEN=<token> sh -
```

**Verify Cluster:**
```bash
ssh master
kubectl get nodes
```

---

### 4. Deploy Flask App

Label worker nodes:
```bash
kubectl label nodes worker1 role=worker-node
kubectl label nodes worker2 role=worker-node
```

Apply manifest:
```bash
kubectl apply -f manifest/flask-server.yml
kubectl get all -o wide
```

---

### 5. Configure Nginx Layer 4 Load Balancer

SSH into Nginx instance:
```bash
ssh nginx
```

Install Docker (if not installed):
```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl start docker
sudo usermod -aG docker ubuntu
exit && ssh nginx
```

Create working directory:
```bash
mkdir ~/nginx && cd ~/nginx
```

Create `nginx.conf` with worker node **private IPs**:
```nginx
events {
    worker_connections 1024;
}

stream {
    upstream flask_backend {
        server <worker1-private-ip>:30001;
        server <worker2-private-ip>:30001;
    }

    server {
        listen 80;
        proxy_pass flask_backend;
    }
}
```

Create `Dockerfile`:
```dockerfile
FROM nginx:alpine
RUN rm /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Build and run Docker container:
```bash
docker build -t custom-nginx .
docker run -d -p 80:80 --name my_nginx --restart unless-stopped custom-nginx
```

Verify:
```bash
docker ps
docker logs my_nginx
```

---

## Testing

### Browser Test
```
http://<nginx-public-ip>
```

### Command Line Test
```bash
# Test Nginx load balancer
curl http://<nginx-public-ip>

# Test worker nodes directly
curl http://<worker1-public-ip>:30001
curl http://<worker2-public-ip>:30001
```

### Telnet Test
```bash
# Test Nginx
telnet <nginx-public-ip> 80

# Test worker nodes
telnet <worker1-public-ip> 30001
telnet <worker2-public-ip> 30001
```

---

## Cleanup

Stop Nginx:
```bash
ssh nginx
docker stop my_nginx && docker rm my_nginx
```

Delete Kubernetes resources:
```bash
ssh master
kubectl delete -f manifest/flask-server.yml
```

Destroy infrastructure:
```bash
cd Pulumi
pulumi destroy
```

---

## Key Points

- **Layer 4 Load Balancer**: Distributes TCP traffic fast and efficiently
- **K3s**: Lightweight and easy to set up for small clusters
- **Pulumi**: Automates AWS infrastructure provisioning
- **NodePort**: Exposes pods externally without complex ingress setup
- **Private IPs**: Nginx uses worker private IPs for internal communication

---

## References

- [K3s Official Documentation](https://docs.k3s.io/)
- [Nginx Stream Module Documentation](http://nginx.org/en/docs/stream/ngx_stream_core_module.html)
- [Pulumi AWS Documentation](https://www.pulumi.com/docs/clouds/aws/)