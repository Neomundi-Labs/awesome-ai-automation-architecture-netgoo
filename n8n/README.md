# n8n Self-Hosted Resources

Production-grade resources for running n8n at scale — from single-node Docker to Kubernetes clusters with PgBouncer.

## What is n8n?

n8n is an open-source workflow automation tool that can be self-hosted. It provides a visual DAG (Directed Acyclic Graph) interface for building complex data pipelines, with full source-code access and zero vendor lock-in.

### Key Advantages
- **Zero per-operation tax** — Unlike Zapier/Make, no per-task billing
- **Full determinism** — Self-hosted, full control over execution
- **PgBouncer-level concurrency** — Handle 100k+ daily executions
- **400+ integrations** — Connect to any tool with full source access
- **No vendor lock-in** — Export workflows, run anywhere

## Official Resources

- **[n8n Official Website](https://n8n.io/)**
- **[n8n Documentation](https://docs.n8n.io/)**
- **[n8n GitHub](https://github.com/n8n-io/n8n)** — 45k+ stars
- **[n8n Community Forum](https://community.n8n.io/)**

## Deployment Options

### 1. Docker Compose (Quick Start)
Best for small teams and development.

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_ENCRYPTION_KEY=your-encryption-key
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=your-password
    depends_on:
      - postgres
  postgres:
    image: postgres:16
    environment:
      - POSTGRES_DB=n8n
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=your-password
    volumes:
      - postgres_data:/var/lib/postgresql/data
volumes:
  postgres_data:
```

### 2. Queue Mode (Production)
For high-concurrency workloads with Redis BullMQ.

```yaml
version: '3.8'
services:
  n8n-main:
    image: n8nio/n8n:latest
    environment:
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
      - N8N_ENCRYPTION_KEY=your-key
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=pgbouncer
    ports:
      - "5678:5678"
  n8n-worker:
    image: n8nio/n8n:latest
    command: worker
    environment:
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
      - N8N_ENCRYPTION_KEY=your-key
    deploy:
      replicas: 4
  redis:
    image: redis:7-alpine
  pgbouncer:
    image: edoburu/pgbouncer
    environment:
      - DB_TYPE=postgres
      - DB_HOST=postgres
      - DB_USER=n8n
      - DB_PASSWORD=your-password
      - POOL_MODE=transaction
      - MAX_CLIENT_CONN=500
      - DEFAULT_POOL_SIZE=15
  postgres:
    image: postgres:16
```

### 3. Kubernetes (Enterprise)
For large-scale deployments with auto-scaling.

- **Helm Chart**: [n8n-helm-chart](https://github.com/n8n-io/n8n-helm-chart)
- **Auto-scaling**: HPA based on queue depth
- **Monitoring**: Prometheus + Grafana dashboards

## PgBouncer Configuration

```ini
[databases]
n8n = host=postgres-primary port=5432 dbname=n8n

[pgbouncer]
listen_port = 6432
listen_addr = *
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 500
default_pool_size = 15
reserve_pool_size = 5
reserve_pool_timeout = 3
server_lifetime = 3600
server_idle_timeout = 600
```

**Result**: 500 client connections multiplexed onto 20 PostgreSQL server connections (96% reduction in memory footprint).

## Cost Comparison (500k executions/month)

| Platform | Monthly Cost | Annual Cost | 10-Year Cost | Reduction vs Zapier |
|----------|-------------|-------------|--------------|---------------------|
| Zapier | $2,399 | $28,788 | $287,880 | Baseline |
| Make.com | $266 | $3,192 | $31,920 | 83.4% |
| **n8n Self-Hosted** | **$180** | **$2,160** | **$21,600** | **92.5%** |

### n8n Infrastructure Cost Breakdown
| Component | Specification | Monthly Cost |
|-----------|--------------|-------------|
| n8n Main + Workers | 3× 4GB VPS (Kubernetes) | $36 |
| PostgreSQL Primary | Managed DB (2GB RAM, 40GB SSD) | $25 |
| Redis Cluster | Managed Redis (1GB, 3-node HA) | $15 |
| PgBouncer | Sidecar on main node | $0 |
| Monitoring + Backups | Grafana + Prometheus + automated DB backups | $4 |
| Engineering Overhead | Part-time DevOps (~2 hrs/week) | $80 |
| **Total** | | **$160/mo** |

*Note: $180/mo includes 12.5% contingency buffer.*

## Worker Topology Architecture

| Component | Count | Purpose |
|-----------|-------|---------|
| **Main Process** | 1x | Webhook triggers, UI, API, workflow management |
| **Worker Nodes** | 2-4x | Dedicated execution, 10 concurrent each |
| **PostgreSQL Primary** | 1x | Workflow definitions, execution logs, credentials |
| **Redis Cluster** | 3x | BullMQ queue, rate-limit counters, circuit breaker state |

## Production Failure Protocols

### Database Connection Pool Exhaustion
**Fix**: PgBouncer in transaction mode with pool_size=15 per worker.

### Worker Node Memory Leak
**Fix**: Kubernetes liveness probe on memory threshold (80% RSS). Auto-roll worker pod when threshold exceeded.

### Saga Compensation Failure
**Fix**: Dead Letter Queue for failed compensations. Idempotency key = SHA-256(lead_id + operation_type).

### Rate-Limit Cascade
**Fix**: RLRP circuit breaker per API endpoint. 429 triggers exponential backoff (500ms, 2000ms, 8000ms).

## n8n Articles from Wenboom

- [n8n Queue Mode Docker Compose & Redis Setup](https://www.wenboom.com/trends/n8n-queue-mode-docker-compose-redis) *(coming soon)*
- [n8n Postgres vs SQLite Queue Mode Benchmark](https://www.wenboom.com/trends/n8n-postgres-vs-sqlite-queue-mode-benchmark) *(coming soon)*
- [n8n vs Temporal vs Windmill Orchestration 2026](https://www.wenboom.com/trends/n8n-vs-temporal-vs-windmill-orchestration) *(coming soon)*
- [n8n Webhook Response Relay Size Fix](https://www.wenboom.com/trends/n8n-webhook-response-relay-size-fix) *(coming soon)*
