# Cricology Scaling Plan for 1 Million Users

## SCALING ROADMAP BY USER MILESTONE

```
10K ───────▶ 50K ───────▶ 100K ───────▶ 500K ───────▶ 1M
   M4           M6           M8             M10           M12
```

---

## PHASE 1: 0 → 10K Users (MVP Launch ~ Month 4)

### Architecture
```
Single-region (ap-south-1, Mumbai)
├── 2x t3.medium (frontend) → ECS Fargate
├── 2x t3.medium (backend API) → ECS Fargate
├── 1x db.r6g.large (PostgreSQL Aurora)
├── 1x cache.r6g.large (Redis)
└── CloudFront CDN
```

### Database
- Aurora Serverless v2 (min 2 ACU, max 8 ACU)
- Single writer instance
- No replicas yet
- pgBouncer for connection pooling
- Daily backups (7-day retention)

### Capacity
```
Concurrent users: 500
API requests/min: 5,000
Database connections: 100
Redis memory: 13GB
Storage: 20GB
```

### Cost
```
Compute:    ~$400/mo
Database:   ~$300/mo
Redis:      ~$100/mo
CDN:        ~$50/mo
Total:      ~$850/mo
```

---

## PHASE 2: 10K → 50K Users (Growth ~ Month 6)

### Architecture
```
Single-region (ap-south-1)
├── Auto-scaling frontend (2-5 t3.large)
├── Auto-scaling backend (2-5 t3.large)
├── 1 writer + 1 reader (db.r6g.large)
├── Redis cluster (2 shards)
├── CloudFront + Cloudflare WAF
└── Basic monitoring (CloudWatch + Sentry)
```

### Upgrades
- Add read replica for analytics queries
- Enable TimescaleDB compression
- Implement Redis caching layer
- Add CDN caching for static assets
- Basic auto-scaling policies
- WebSocket connections: Socket.io with Redis adapter

### Capacity
```
Concurrent users: 2,500
API requests/min: 25,000
Database connections: 200
Redis memory: 26GB
Storage: 100GB
```

### Cost
```
Compute:    ~$1,200/mo
Database:   ~$800/mo
Redis:      ~$300/mo
CDN:        ~$200/mo
Monitoring: ~$150/mo
Total:      ~$2,650/mo
```

---

## PHASE 3: 50K → 100K Users (AI Launch ~ Month 8)

### Architecture
```
Single-region + Multi-AZ
├── Frontend: 3-8 instances (t3.large → t3.xlarge)
├── Backend: 3-8 instances (t3.large → t3.xlarge)
├── ML Service: 2-4 instances (g4dn.xlarge, GPU)
├── AI Chat: 2 instances (g4dn.xlarge)
├── 1 writer + 2 readers (db.r6g.xlarge)
├── Redis cluster (4 shards, 3 replicas)
├── Kafka (2 brokers, ms.kafka.t3.small)
├── CloudFront + Cloudflare Enterprise
├── Datadog APM + ELK Stack
└── GitHub Actions CI/CD
```

### New Infrastructure
- Kafka for event streaming (live scores, analytics)
- GPU instances for ML inference
- Redis cluster mode for high availability
- Read replicas for analytics/ML workloads
- Connection pooling with RDS Proxy
- S3 for data lake + model storage

### Capacity
```
Concurrent users: 5,000
API requests/min: 60,000
WebSocket connections: 10,000
Database connections: 400
Redis memory: 52GB
Storage: 500GB
Kafka throughput: 10K msg/sec
```

### Cost
```
Compute:        ~$3,500/mo
Database:       ~$2,000/mo
Redis:          ~$800/mo
CDN + WAF:      ~$500/mo
Kafka:          ~$400/mo
GPU Instances:  ~$2,000/mo
Monitoring:     ~$500/mo
Total:          ~$9,700/mo
```

---

## PHASE 4: 100K → 500K Users (Scale ~ Month 10)

### Architecture
```
Multi-region (ap-south-1 primary, us-east-1 DR)
├── Frontend: 5-15 instances per region
├── Backend: 5-15 instances per region
├── ML Service: 4-8 GPU instances (auto-scale)
├── AI Chat: 4-6 GPU instances
├── 1 writer + 3 readers per region (db.r6g.2xlarge)
├── Redis cluster (8 shards, 3 replicas, global)
├── Kafka (4 brokers, ms.kafka.t3.small)
├── EKS for ML workloads (spot instances)
├── Global load balancing (Route53 + CloudFront)
├── Full observability stack
└── Disaster recovery (active-passive)
```

### Upgrades
- Database read replicas in both regions
- Global Redis with active-passive replication
- Database sharding preparation (partition by tenant_id)
- ML model serving with GPU auto-scaling
- CDN with origin shielding
- Rate limiting per user (Redis-based)
- Full-text search with Elasticsearch
- Image optimization pipeline (WebP, AVIF)

### Capacity
```
Concurrent users: 25,000
API requests/min: 300,000
WebSocket connections: 50,000
Database connections: 1,000
Redis memory: 104GB
Storage: 2TB
Kafka throughput: 50K msg/sec
```

### Cost
```
Compute:        ~$12,000/mo
Database:       ~$6,000/mo
Redis:          ~$2,500/mo
CDN + WAF:      ~$2,000/mo
Kafka:          ~$1,200/mo
GPU Instances:  ~$5,000/mo
Elasticsearch:  ~$1,000/mo
Monitoring:     ~$1,500/mo
Total:          ~$31,200/mo
```

---

## PHASE 5: 500K → 1M Users (Scale+ ~ Month 12)

### Architecture
```
Multi-region active-active (ap-south-1, ap-southeast-1, us-east-1)
├── Frontend: 10-30 instances per region
├── Backend: 10-30 instances per region
├── ML Service: 8-16 GPU instances (spot + on-demand)
├── AI Chat: 6-10 GPU instances
├── Database: Aurora Global Database
│   ├── 1 writer + 5 readers per region
│   ├── db.r6g.4xlarge (primary)
│   └── db.r6g.2xlarge (readers)
├── Redis: Global Datastore (active-active)
│   └── 12 shards, 3 replicas per region
├── Kafka: Multi-region (8 brokers)
├── EKS: Full Kubernetes with Karpenter
├── ArgoCD: GitOps deployment
├── AI: SageMaker multi-model endpoints
└── Full SRE runbook + chaos engineering
```

### Database Scaling Strategy
```
┌──────────────────────────────────────────────────────────────┐
│                          SHARDING STRATEGY                     │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  Users:       Hash-based (user_id mod 4 shards)              │
│  Matches:     Range-based (by date, yearly partitions)       │
│  BallByBall:  Hash-based (match_id mod 8 shards)            │
│  Analytics:   TimescaleDB hypertable (auto-partition)        │
│                                                               │
│  Shard key: user_id % 4 → shard_0, shard_1, shard_2, shard_3│
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  pgpool-II / Citus (distributed PostgreSQL)          │    │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐               │    │
│  │  │S0 R/W│ │S1 R/W│ │S2 R/W│ │S3 R/W│               │    │
│  │  │ + 2R │ │ + 2R │ │ + 2R │ │ + 2R │               │    │
│  │  └──────┘ └──────┘ └──────┘ └──────┘               │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### Performance Targets at 1M Users
```
Metric                    Target            Strategy
─────────────────────────────────────────────────────────────
API p50 response          < 50ms            Multi-layer cache
API p99 response          < 200ms           CDN + Redis + DB
Page load time            < 1.5s            SSR + ISR + CDN
Live score delay          < 1s              WebSocket + Redis
DB query p95              < 50ms            Indexes + replicas
Cache hit ratio           > 92%             Redis + CDN
Uptime                    99.99%            Multi-region HA
Error rate                < 0.01%           Canary + auto-rollback
WebSocket connections     100K              Horizontal scale
Concurrent users          50K               Auto-scaling
```

### Cost at 1M Users
```
Compute:        ~$35,000/mo
Database:       ~$18,000/mo
Redis:          ~$6,000/mo
CDN + WAF:      ~$5,000/mo
Kafka:          ~$3,000/mo
GPU:            ~$12,000/mo
Elasticsearch:  ~$3,000/mo
Monitoring:     ~$4,000/mo
Infra team:     ~$40,000/mo (5 SREs)
Total:          ~$126,000/mo
Revenue:        ~$254,000/mo (M12)
Gross Margin:   50%+
```

---

## CACHING MASTER PLAN

### Cache Layers
```
Layer 1: Browser
    - Service Worker cache (offline support)
    - HTTP Cache-Control headers (max-age)
    - SWR strategy for data freshness

Layer 2: CDN (Cloudflare + CloudFront)
    - Static assets: 1yr TTL (versioned)
    - API responses: 30s-5min TTL (vary by endpoint)
    - Stale-while-revalidate for background refresh
    - Cache invalidation via webhook on data change

Layer 3: Redis Cluster
    ┌─────────────────────────────────────────────┐
    │ Cache Level │ TTL    │ Examples              │
    │─────────────┼────────┼───────────────────────│
    │ Hot (L1)    │ 1-5s   │ Live scores, ball data│
    │ Warm (L2)   │ 5-60s  │ Match summaries        │
    │ Cold (L3)   │ 1-60min│ Player stats, rankings │
    │ Archive (L4)│ 1-24hr │ Historical records     │
    └─────────────────────────────────────────────┘

Layer 4: Application
    - In-memory LRU cache (lru-cache npm)
    - Per-instance: 50MB max
    - Frequently accessed: player names, team lists

Layer 5: Database
    - PostgreSQL shared_buffers (25% of RAM)
    - TimescaleDB caching for time-series
    - Materialized views for complex aggregations
```

### Cache Invalidation
```
┌──────────────────────────────────────────────────────────────┐
│  EVENT-DRIVEN INVALIDATION                                    │
│                                                               │
│  Score Update ──▶ Purge match:live:{id}                      │
│  Match End    ──▶ Purge match:*:{id}                         │
│  Player Update ──▶ Purge player:{id}:*                        │
│  News Publish ──▶ Purge news:feed                             │
│  Prediction   ──▶ Purge prediction:match:{id}                │
│  Daily Reset  ──▶ Purge ranking:*                             │
└──────────────────────────────────────────────────────────────┘
```

---

## DATA PARTITIONING STRATEGY

### Sharding Decision Matrix
```
Table           Size@1M  Strategy        Shard Key      Shards
─────────────── ──────── ─────────────── ────────────── ──────
users           1M rows  Hash            user_id        4
matches         500K      Range (date)   month/year     24/yr
ball_by_ball    500M      Hash            match_id       8
batting_records 50M       Hash            player_id      4
analytics_events 5B/mo   TimescaleDB    time            auto
predictions     10M      Hash            match_id       4
scouting_reports 100K     No sharding    -              1
```

---

## TEAM SCALING

### Engineering Team Growth
```
Phase 1 (0-3mo): 5 people
  - 2 Full Stack Engineers
  - 1 Backend Engineer
  - 1 Frontend Engineer
  - 1 ML Engineer

Phase 2 (4-6mo): 10 people
  +1 ML Engineer
  +1 DevOps/SRE
  +1 Data Engineer
  +1 Product Designer
  +1 QA Engineer

Phase 3 (7-9mo): 18 people
  +2 Backend Engineers
  +2 Frontend Engineers
  +1 ML Engineer
  +1 Data Scientist
  +1 Product Manager

Phase 4 (10-12mo): 25 people
  +2 Engineers (all teams)
  +1 SRE
  +1 Data Engineer
  +1 Developer Advocate
  +1 Customer Success
  +1 Content Writer
```

---

## PERFORMANCE BUDGETS

| Asset | Budget | Measurement |
|-------|--------|-------------|
| Initial HTML | < 100KB | Server response |
| JavaScript (initial) | < 200KB | Bundle analyzer |
| CSS (initial) | < 30KB | Bundle analyzer |
| Images (per page) | < 500KB | Lighthouse |
| WebFonts | < 50KB | Network |
| Total page weight | < 1MB | Lighthouse |
| Time to First Byte | < 200ms | Server timing |
| First Contentful Paint | < 1s | Lighthouse |
| Largest Contentful Paint | < 1.5s | Lighthouse |
| First Input Delay | < 100ms | Web Vitals |
| Cumulative Layout Shift | < 0.1 | Lighthouse |
