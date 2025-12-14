# Installation Guide

This guide provides step-by-step instructions for installing The Hive on both local development and production environments using Docker Compose.

## Prerequisites

- Docker Engine 20.10 or later
- Docker Compose 2.0 or later
- Git (to clone the repository)

Verify installation:
```bash
docker --version
docker compose version
```

## Local Development Installation

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd swe573-practice
```

### Step 2: Navigate to Infrastructure Directory

```bash
cd the_hive/infra
```

### Step 3: Start Services

```bash
docker compose up -d
```

This will start:
- PostgreSQL database (port 5433)
- FastAPI backend (port 8000)
- React frontend (port 5173)

### Step 4: Initialize Database

Wait for all services to be healthy, then initialize the database:

```bash
docker compose exec backend python scripts/init_db.py
```

### Step 5: Seed Semantic Tags (Optional)

```bash
docker compose exec backend python scripts/seed_semantic_tags.py
```

### Step 6: Access the Application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

### Step 7: Verify Installation

Check that all containers are running:

```bash
docker compose ps
```

All services should show "Up" status.

### Default Login Credentials

After database initialization:
- **Regular users**: username `alice` (or bob, carol, etc.), password `UserPass123!`
- **Moderator**: username `moderator`, password `ModeratorPass123!`

### Useful Commands

```bash
# View logs
docker compose logs -f

# Stop services
docker compose down

# Stop and remove volumes (fresh start)
docker compose down -v

# Restart a specific service
docker compose restart backend

# Rebuild after code changes
docker compose up -d --build
```

## Production Installation

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd swe573-practice/the_hive/infra
```

### Step 2: Create Environment File

Create a `.env` file in the `infra` directory:

```bash
nano .env
```

Add the following variables (adjust values for your environment):

```env
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your-secure-password-here
POSTGRES_DB=the_hive

# Backend
DATABASE_URL=postgresql://postgres:your-secure-password-here@db:5432/the_hive
SECRET_KEY=your-secret-key-here-generate-with-openssl-rand-hex-32
ADMIN_SESSION_SECRET=your-admin-secret-here-generate-with-openssl-rand-hex-32
CORS_ORIGINS=https://yourdomain.com,https://www.yourdomain.com
APP_ENV=production

# Frontend
VITE_API_BASE_URL=https://yourdomain.com/api/v1
VITE_MAP_DEFAULT_LAT=41.0082
VITE_MAP_DEFAULT_LNG=28.9784
VITE_MAP_DEFAULT_ZOOM=12
```

**Generate secure secrets:**
```bash
openssl rand -hex 32  # For SECRET_KEY
openssl rand -hex 32  # For ADMIN_SESSION_SECRET
```

### Step 3: Create Nginx Configuration

Create `nginx.prod.conf` in the `infra` directory with your domain configuration.

### Step 4: Start Services

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

This will start:
- PostgreSQL database
- FastAPI backend
- React frontend (production build)
- Nginx reverse proxy (ports 80 and 443)

### Step 5: Initialize Database

```bash
docker compose -f docker-compose.prod.yml exec backend python scripts/init_db.py
```

### Step 6: Seed Semantic Tags

```bash
docker compose -f docker-compose.prod.yml exec backend python scripts/seed_semantic_tags.py
```

### Step 7: Configure SSL (Recommended)

If using HTTPS, set up SSL certificates with Let's Encrypt and update nginx configuration accordingly.

### Step 8: Verify Installation

Check container status:

```bash
docker compose -f docker-compose.prod.yml ps
```

Test endpoints:
- Frontend: http://yourdomain.com (or https://yourdomain.com)
- API: http://yourdomain.com/api/v1/health
- API Docs: http://yourdomain.com/docs

### Production Maintenance Commands

```bash
# View logs
docker compose -f docker-compose.prod.yml logs -f

# View logs for specific service
docker compose -f docker-compose.prod.yml logs -f backend

# Stop services
docker compose -f docker-compose.prod.yml down

# Restart services
docker compose -f docker-compose.prod.yml restart

# Update application (after code changes)
docker compose -f docker-compose.prod.yml up -d --build

# Backup database
docker compose -f docker-compose.prod.yml exec db pg_dump -U postgres the_hive > backup_$(date +%Y%m%d).sql

# Restore database
docker compose -f docker-compose.prod.yml exec -T db psql -U postgres the_hive < backup.sql
```

### Reset Everything

```bash
# Stop and remove all containers, volumes, and networks
docker compose down -v

# Remove all images
docker compose down --rmi all

# Start fresh
docker compose up -d --build
```
