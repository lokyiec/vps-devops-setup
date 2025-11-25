# VPS DevOps Setup

Production-ready infrastructure for hosting web apps using **Docker Compose**, **Traefik v3**, and **Portainer**.

## 🚀 Tech Stack
* **Traefik v3** (Reverse Proxy & Auto SSL)
* **Portainer** (Container Management)
* **Docker Compose** (Orchestration)

## 🔧 Quick Start

1. **Clone & Network Setup**
   ```bash
   git clone [https://github.com/lokyiec/vps-devops-setup.git](https://github.com/lokyiec/vps-devops-setup.git)
   cd vps-devops-setup
   docker network create traefik-network
   docker network create portainer-network
   ```

2. **Configuration**
   ```bash
   cp .env.example .env
   # Edit .env with your email and domain
   ```

3. **Deploy**
   ```bash
   docker-compose up -d
   ```

## 📝 How to add an App
To expose a new container, add these labels to its `docker-compose.yml`:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.myapp.rule=Host(`app.yourdomain.com`)"
  - "traefik.http.routers.myapp.entrypoints=websecure"
  - "traefik.http.routers.myapp.tls.certresolver=letsencrypt"
```
