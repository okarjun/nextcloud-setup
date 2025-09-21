# 🛠️ Installing Nextcloud (Docker Method)

## 1. Install Docker & Docker Compose
Ubuntu/Debian:
```bash
sudo apt update
sudo apt install docker.io docker-compose -y
```

Windows/Mac: Install Docker Desktop from [docker.com](https://www.docker.com/).

## 2. Prepare docker-compose.yml
Use the provided file in this repo.

## 3. Start Containers
```bash
docker compose up -d
```

## 4. Access Nextcloud
Go to [http://localhost:8080](http://localhost:8080) and create your admin account.
