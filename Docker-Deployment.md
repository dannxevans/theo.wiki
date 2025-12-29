# Docker Deployment

Deploy THEO using Docker and Docker Compose for containerized deployment.

---

## 🐳 Quick Start

**Prerequisites:**
- Docker 20.10+
- Docker Compose 2.0+

**Deploy:**

```bash
git clone https://github.com/dannxevans/theo.git
cd theo
docker-compose up -d
```

**Access:**
- Frontend: http://localhost:8080
- Backend API: http://localhost:1066

---

## 📦 Docker Compose

### docker-compose.yml

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    container_name: theo-backend
    ports:
      - "1066:1066"
    volumes:
      - ./data:/app/data
    environment:
      - ENV=prod
      - DATABASE_URL=sqlite:///data/theo.db
    restart: unless-stopped

  frontend:
    build: ./frontend
    container_name: theo-frontend
    ports:
      - "8080:80"
    depends_on:
      - backend
    restart: unless-stopped

volumes:
  data:
```

### Commands

**Start services:**
```bash
docker-compose up -d
```

**View logs:**
```bash
docker-compose logs -f
docker-compose logs backend  # Backend only
```

**Stop services:**
```bash
docker-compose down
```

**Rebuild:**
```bash
docker-compose build
docker-compose up -d
```

**Update:**
```bash
git pull
docker-compose down
docker-compose build
docker-compose up -d
```

---

## 🏗️ Dockerfiles

### Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM python:3.9-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Create data directory
RUN mkdir -p /app/data

# Expose port
EXPOSE 1066

# Run application
CMD ["python", "app.py"]
```

### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
FROM node:16 AS build

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci

# Build application
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

# Copy built files
COPY --from=build /app/dist /usr/share/nginx/html

# Copy nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Configuration

```nginx
# frontend/nginx.conf
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    # SPA fallback
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API proxy
    location /api/ {
        proxy_pass http://backend:1066;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Enable gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
}
```

---

## 💾 Data Persistence

### Volumes

**Named volume:**
```yaml
volumes:
  theo-data:
    driver: local

services:
  backend:
    volumes:
      - theo-data:/app/data
```

**Bind mount:**
```yaml
services:
  backend:
    volumes:
      - ./data:/app/data  # Local directory
```

### Backup

**Backup database:**
```bash
docker exec theo-backend cp /app/data/theo.db /app/data/backup.db
docker cp theo-backend:/app/data/backup.db ./backup.db
```

**Restore database:**
```bash
docker cp ./backup.db theo-backend:/app/data/theo.db
docker-compose restart backend
```

---

## 🔧 Configuration

### Environment Variables

**docker-compose.yml:**

```yaml
services:
  backend:
    environment:
      - ENV=prod
      - DATABASE_URL=sqlite:///data/theo.db
      - DEBUG=False
      - THEO_S3_BACKUP_BUCKET=my-bucket
      - THEO_S3_BACKUP_KEY=theo/theo.db
```

**Or use .env file:**

```bash
# .env
ENV=prod
DATABASE_URL=sqlite:///data/theo.db
DEBUG=False
```

```yaml
services:
  backend:
    env_file:
      - .env
```

### Custom Ports

```yaml
services:
  backend:
    ports:
      - "8080:1066"  # Host:Container

  frontend:
    ports:
      - "80:80"
```

---

## 📊 Monitoring

### Health Checks

```yaml
services:
  backend:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:1066/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### Logs

**View logs:**
```bash
docker-compose logs -f --tail=100
```

**Export logs:**
```bash
docker-compose logs > theo-logs.txt
```

---

## 🚀 Production Deployment

### With External Database

```yaml
services:
  backend:
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/theo
    depends_on:
      - db

  db:
    image: postgres:14
    environment:
      - POSTGRES_DB=theo
      - POSTGRES_USER=theo
      - POSTGRES_PASSWORD=secure_password
    volumes:
      - postgres-data:/var/lib/postgresql/data
```

### With Reverse Proxy

```yaml
services:
  frontend:
    expose:
      - "80"  # Don't publish, let proxy handle

  nginx-proxy:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx-proxy.conf:/etc/nginx/nginx.conf
      - ./certs:/etc/nginx/certs
```

### With SSL

Use Let's Encrypt + nginx-proxy or Traefik for automatic SSL.

---

## 🔒 Security

### Best Practices

1. **Change default password** immediately
2. **Use environment variables** for secrets
3. **Enable HTTPS** with reverse proxy
4. **Limit exposed ports**
5. **Run as non-root** user:

```dockerfile
# Add to Dockerfile
RUN useradd -m -u 1000 theo
USER theo
```

6. **Scan images:**
```bash
docker scan theo-backend
```

---

## 🐛 Troubleshooting

### Container Won't Start

```bash
# Check logs
docker-compose logs backend

# Inspect container
docker inspect theo-backend

# Enter container
docker exec -it theo-backend /bin/sh
```

### Database Issues

```bash
# Check database exists
docker exec theo-backend ls -la /app/data/

# Reset database
docker exec theo-backend rm /app/data/theo.db
docker-compose restart backend
```

### Network Issues

```bash
# Check network
docker network ls
docker network inspect theo_default

# Test connectivity
docker exec theo-frontend ping backend
```

---

## 📖 Related Documentation

- [[Local Development]] - Development setup
- [[AWS ECS Deployment]] - Cloud deployment
- [[Database Backups]] - Backup strategies
- [[Security Best Practices]] - Production security

---

**Last Updated**: December 29, 2025
