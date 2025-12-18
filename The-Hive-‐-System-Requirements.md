# The Hive - System Requirements

## Hardware Requirements

### Development Environment

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 4 GB | 8 GB |
| **Disk Space** | 10 GB free | 20 GB free (SSD recommended) |

### Production Environment

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 2 cores (2.0 GHz) | 4+ cores (2.5 GHz+) |
| **RAM** | 2 GB | 4 GB+ |
| **Disk Space** | 20 GB (SSD) | 50 GB+ (SSD) |
| **Database Storage** | 10 GB | 50 GB+ (for growth) |

---

## Operating System

- **Linux** (Ubuntu 20.04+, Debian 11+, or similar)
- **macOS** (10.15 Catalina or later)
- **Windows** (10/11) with WSL2 (Ubuntu recommended)

---

## Software Dependencies

### Docker Deployment

| Software | Minimum Version | Recommended |
|----------|----------------|-------------|
| **Docker Engine** | 20.10 | Latest stable |
| **Docker Compose** | 2.0 | Latest stable |

### Backend Requirements

| Software | Minimum Version | Recommended |
|----------|----------------|-------------|
| **Python** | 3.11 | 3.11+ |
| **PostgreSQL** | 12.0 | 15.0+ |

**Key Python Dependencies:**
- FastAPI >= 0.104.0
- Uvicorn >= 0.24.0
- SQLModel >= 0.0.14
- psycopg[binary] >= 3.1.0
- bcrypt >= 4.1.0
- PyJWT >= 2.8.0

### Frontend Requirements

| Software | Minimum Version | Recommended |
|----------|----------------|-------------|
| **Node.js** | 18.0 | 20.0+ (LTS) |
| **npm** | 9.0 | 10.0+ |

**Key Node.js Dependencies:**
- React 18.2+
- Vite 5.0+
- TypeScript 5.2+
- Material-UI 5.14+
- Leaflet 1.9+

### Web Server (Production)

| Software | Minimum Version |
|----------|----------------|
| **nginx** | 1.18+ |

### PostgreSQL Configuration

- Minimum shared_buffers: 128 MB
- Minimum effective_cache_size: 256 MB
- Max connections: 100 (default)

---

## Network Requirements

### Development Ports

| Port | Service | Protocol |
|------|---------|----------|
| **5173** | Frontend (Vite dev server) | HTTP |
| **8000** | Backend API | HTTP |
| **5433** | PostgreSQL | TCP |

### Production Ports

| Port | Service | Protocol |
|------|---------|----------|
| **80** | HTTP | HTTP |
| **443** | HTTPS | HTTPS |
| **5432** | PostgreSQL | TCP (internal only) |

---

## Browser Requirements

| Browser | Minimum Version |
|---------|----------------|
| **Chrome** | 90+ |
| **Firefox** | 88+ |
| **Safari** | 14+ |
| **Edge** | 90+ |

Mobile is not supported.

---

## Docker Resources

### Container Images

| Service | Image | Size (approx.) |
|---------|-------|----------------|
| Backend | `python:3.11-slim` | ~150 MB |
| Frontend (dev) | `node:20-alpine` | ~180 MB |
| Frontend (prod) | `nginx:alpine` | ~25 MB |
| Database | `postgres:15-alpine` | ~220 MB |
| Reverse Proxy | `nginx:alpine` | ~25 MB |

**Total Image Size:** ~600 MB

### Memory Usage

| Service | Development | Production |
|---------|-------------|------------|
| PostgreSQL | ~100-200 MB | ~100-200 MB |
| Backend | ~150-300 MB | ~150-300 MB |
| Frontend | ~200-400 MB | ~50 MB |
| nginx | - | ~20 MB |
| **Total** | ~500 MB - 1 GB | ~400-700 MB |

---

## Environment Variables

| Variable | Description | Required For |
|----------|-------------|--------------|
| `DATABASE_URL` | PostgreSQL connection string | Backend |
| `SECRET_KEY` | JWT signing secret (32+ chars) | Backend |
| `ADMIN_SESSION_SECRET` | Admin session secret (32+ chars) | Backend |
| `POSTGRES_USER` | Database user | Database |
| `POSTGRES_PASSWORD` | Database password | Database |
| `POSTGRES_DB` | Database name | Database |
| `VITE_API_BASE_URL` | Backend API URL | Frontend |

---

## Resource Usage

### Development

| Resource | Typical | Peak |
|----------|---------|------|
| **CPU** | 5-15% | 30-50% |
| **RAM** | 1-2 GB | 3-4 GB |

### Production

| Resource | Typical | Peak (500 users) |
|----------|---------|------------------|
| **CPU** | 10-30% | 50-80% |
| **RAM** | 1-2 GB | 3-4 GB |

---

## Disk Space

| Component | Size |
|-----------|------|
| Application Code | 50 MB |
| Node Modules | 300-400 MB |
| Python Packages | 200-300 MB |
| Docker Images | 600 MB |
| Database (empty) | 50 MB |
| Database (with data) | 100 MB - 10 GB+ |

**Minimum Total:** ~1.5 GB  
**Recommended:** 20+ GB

