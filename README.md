# E-Commerce Product Catalog

A multi-container Docker application for managing product catalogs with React frontend, Flask backend, PostgreSQL database, and Redis caching.

## Features

- 🛍️ Full CRUD operations for product management
- ⚡ Redis caching with automatic invalidation
- 🎨 Modern responsive UI with React
- 🔒 Secure architecture with environment variables
- 🐳 Production-ready Docker setup
- 📊 Real-time cache indicators

## Technology Stack

- **Frontend**: React 18
- **Backend**: Flask (Python 3.11)
- **Database**: PostgreSQL 15
- **Cache**: Redis 7
- **Orchestration**: Docker Compose

## Architecture

```
┌─────────────────────────────────────────────────────┐
│              Docker Bridge Network                  │
│                                                     │
│  ┌──────────┐      ┌──────────┐                    │
│  │ Frontend │◄────►│ Backend  │                    │
│  │  :3000   │      │  :5000   │                    │
│  └──────────┘      └────┬─────┘                    │
│                          │                          │
│                  ┌───────┴────────┐                 │
│                  │                │                 │
│           ┌──────▼──────┐  ┌─────▼──────┐          │
│           │ PostgreSQL  │  │   Redis    │          │
│           │   :5432     │  │   :6379    │          │
│           │  (internal) │  │ (internal) │          │
│           └─────────────┘  └────────────┘          │
└─────────────────────────────────────────────────────┘
```

## Quick Start

### Prerequisites

- Docker & Docker Compose installed
- Ports 3000 and 5000 available

### 1. Setup Environment

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your values (or use defaults)
# DB_NAME=ecommerce
# DB_USER=postgres
# DB_PASSWORD=your_secure_password
# HOST_IP=localhost
```

### 2. Build and Run

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f
```

### 3. Access Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api
- **Health Check**: http://localhost:5000/api/health

## API Endpoints

| Method | Endpoint              | Description           | Cache         |
|--------|-----------------------|-----------------------|---------------|
| GET    | /api/health           | Health check          | No            |
| GET    | /api/products         | Get all products      | Yes (5 min)   |
| GET    | /api/products/:id     | Get single product    | Yes (5 min)   |
| POST   | /api/products         | Create product        | Invalidates   |
| PUT    | /api/products/:id     | Update product        | Invalidates   |
| DELETE | /api/products/:id     | Delete product        | Invalidates   |

## Project Structure

```
.
├── docker-compose.yml          # Container orchestration
├── .env.example                # Environment template
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
│       ├── __init__.py
│       ├── main.py
│       ├── models.py
│       ├── routes.py
│       └── cache.py
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
│       ├── App.js
│       ├── App.css
│       └── components/
│           ├── ProductList.js
│           └── ProductForm.js
└── database/
    └── init.sql                # DB initialization + sample data
```

## Docker Commands

### Basic Operations

```bash
# Start services
docker-compose up -d

# Stop services
docker-compose stop

# Restart services
docker-compose restart

# View logs
docker-compose logs -f

# Check status
docker-compose ps

# Rebuild after code changes
docker-compose build
docker-compose up -d --force-recreate

# Stop and remove everything
docker-compose down

# Remove including volumes (data loss!)
docker-compose down -v
```

### Service Management

```bash
# Restart specific service
docker-compose restart backend

# Rebuild specific service
docker-compose build frontend
docker-compose up -d frontend

# Execute commands in containers
docker-compose exec postgres psql -U postgres -d ecommerce
docker-compose exec redis redis-cli KEYS "*"
docker-compose exec backend python -c "print('Hello')"
```

## Testing

### API Testing

```bash
# Health check
curl http://localhost:5000/api/health

# Get all products
curl http://localhost:5000/api/products

# Get single product
curl http://localhost:5000/api/products/1

# Create product
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"New Product","description":"Test","price":99.99,"stock":10}'

# Update product
curl -X PUT http://localhost:5000/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Updated Product","description":"New desc","price":149.99,"stock":5}'

# Delete product
curl -X DELETE http://localhost:5000/api/products/1
```

### Cache Verification

```bash
# First request (from database)
curl http://localhost:5000/api/products | grep source
# Output: "source": "database"

# Second request (from cache - faster!)
curl http://localhost:5000/api/products | grep source
# Output: "source": "cache"

# Create/Update/Delete invalidates cache
curl -X POST http://localhost:5000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","description":"Test","price":50,"stock":5}'

# Next request fetches from database again
curl http://localhost:5000/api/products | grep source
# Output: "source": "database"
```

### Database Operations

```bash
# Access PostgreSQL CLI
docker-compose exec postgres psql -U postgres -d ecommerce

# Run SQL query
docker-compose exec postgres psql -U postgres -d ecommerce \
  -c "SELECT * FROM products LIMIT 5;"

# Check table structure
docker-compose exec postgres psql -U postgres -d ecommerce -c "\d products"

# Count products
docker-compose exec postgres psql -U postgres -d ecommerce \
  -c "SELECT COUNT(*) FROM products;"
```

### Redis Operations

```bash
# Check connection
docker-compose exec redis redis-cli ping

# View cached keys
docker-compose exec redis redis-cli KEYS "*"

# Check TTL
docker-compose exec redis redis-cli TTL "products:all"

# Clear cache
docker-compose exec redis redis-cli FLUSHALL
```

## Troubleshooting

### Port Already in Use

```bash
# Find process using port
lsof -i :5000  # or :3000

# Kill process
kill -9 <PID>

# Or change port in docker-compose.yml
```

### Backend Can't Connect to Database

```bash
# Check if postgres is healthy
docker-compose ps postgres

# View postgres logs
docker-compose logs postgres

# Test connection
docker-compose exec postgres pg_isready -U postgres
```

### Frontend Can't Reach Backend

```bash
# Check HOST_IP in .env
cat .env

# Rebuild frontend with correct HOST_IP
docker-compose build frontend
docker-compose up -d frontend

# Test backend
curl http://localhost:5000/api/health
```

### Changes Not Reflected

```bash
# Rebuild and force recreate
docker-compose build
docker-compose up -d --force-recreate
```

### View Logs for Errors

```bash
# All services
docker-compose logs

# Specific service
docker-compose logs backend
docker-compose logs -f frontend  # Follow mode
```

## Production Deployment

### Security Checklist

- [ ] Use strong passwords in `.env`
- [ ] Never commit `.env` to git
- [ ] Use secrets management (AWS Secrets Manager, etc.)
- [ ] Run containers as non-root users
- [ ] Enable HTTPS with reverse proxy (NGINX)
- [ ] Set resource limits
- [ ] Configure proper logging
- [ ] Scan images for vulnerabilities

### Resource Limits

Add to `docker-compose.yml`:

```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
```

### Database Backup

```bash
# Create backup
docker-compose exec postgres pg_dump -U postgres ecommerce > backup.sql

# Restore backup
cat backup.sql | docker-compose exec -T postgres psql -U postgres ecommerce
```

### AWS EC2 Deployment

**Security Group Rules:**
- Port 22 (SSH)
- Port 3000 (Frontend)
- Port 5000 (Backend API)

**Install Docker:**
```bash
sudo dnf update -y
sudo dnf install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -a -G docker ec2-user
```

**Install Docker Compose:**
```bash
sudo curl -SL https://github.com/docker/compose/releases/download/v2.24.0/docker-compose-linux-x86_64 \
  -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

**Deploy:**
```bash
# Upload project files
# Update .env with EC2 public IP
# Run docker-compose up -d
```

## Caching Strategy

### How It Works

1. **TTL (5 minutes)**: Cached data expires automatically after 300 seconds
2. **Cache Invalidation**: Write operations (POST/PUT/DELETE) clear the cache
3. **Separate Keys**: 
   - `products:all` - all products list
   - `product:1`, `product:2` - individual products

### Benefits

- ⚡ Faster response times (Redis vs PostgreSQL)
- 📉 Reduced database load
- 🚀 Better scalability
- 📊 Real-time source indicator in UI

## Cleanup

```bash
# Remove containers
docker-compose down

# Remove containers + volumes
docker-compose down -v

# Remove everything (containers + volumes + images)
docker-compose down -v --rmi all

# Full Docker cleanup
docker system prune -a --volumes
```

## Quick Reference

| Task | Command |
|------|---------|
| Start | `docker-compose up -d` |
| Stop | `docker-compose stop` |
| Logs | `docker-compose logs -f` |
| Status | `docker-compose ps` |
| Rebuild | `docker-compose build` |
| Restart | `docker-compose restart` |
| Clean | `docker-compose down -v` |

## Sample Data

The application comes with 10 pre-loaded products:
- Laptop ($1299.99)
- Wireless Mouse ($29.99)
- USB-C Hub ($49.99)
- Mechanical Keyboard ($89.99)
- Monitor 27" ($399.99)
- Webcam HD ($79.99)
- Laptop Stand ($39.99)
- Headphones ($199.99)
- External SSD ($129.99)
- Phone Stand ($19.99)

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is for educational purposes.

---

**Built with 🐳 Docker | Made with ❤️ for learning**


**signed by Paradise**