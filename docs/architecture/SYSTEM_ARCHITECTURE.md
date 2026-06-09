# Cricology System Architecture

## HIGH-LEVEL ARCHITECTURE DIAGRAM

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             CLOUDFLARE CDN                                  │
│                       (DDoS Protection, SSL, Caching)                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│                       AWS CLOUDFRONT (Static Assets)                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
┌─────────────────────────────────────────────────────────────────────────────┐
│              AWS APPLICATION LOAD BALANCER (ALB)                            │
│        (SSL Termination, Routing, Health Checks, Sticky Sessions)           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────────┐
        ▼                           ▼                               ▼
┌───────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐
│   Next.js App      │   │   Express API          │   │   Python ML API       │
│   (Frontend)       │   │   (Backend)            │   │   (FastAPI)           │
│   ECS Fargate      │   │   ECS Fargate          │   │   ECS Fargate + GPU   │
│   Auto-scaling     │   │   Auto-scaling         │   │   Auto-scaling        │
└───────────────────┘   └───────────────────────┘   └───────────────────────┘
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐
│   Static Assets   │   │   Redis Cluster        │   │   Model Registry      │
│   S3 + CloudFront │   │   (Cache + Sessions    │   │   S3 + SageMaker      │
│                   │   │    + Real-time Data)   │   │                       │
└───────────────────┘   └───────────────────────┘   └───────────────────────┘
                                    │
                                    ▼
                     ┌─────────────────────────────┐
                     │   PostgreSQL (RDS Aurora)     │
                     │   + TimescaleDB Extension     │
                     │   + Read Replicas (x3)        │
                     └─────────────────────────────┘
                                    │
                                    ▼
                     ┌─────────────────────────────┐
                     │   Data Pipeline               │
                     │   - Kafka (Event Streaming)   │
                     │   - Airflow (Orchestration)   │
                     │   - Spark (Batch Processing)  │
                     │   - S3 Data Lake              │
                     └─────────────────────────────┘
```

---

## MICROSERVICES ARCHITECTURE

### Service Breakdown

```
┌─────────────────────────────────────────────────────────────────────┐
│                         API GATEWAY                                  │
│                  (Kong / AWS API Gateway)                             │
│         Rate Limiting | Auth | Routing | Caching                     │
└─────────────────────────────────────────────────────────────────────┘
         │            │            │            │            │
         ▼            ▼            ▼            ▼            ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │  Match   │ │  Player  │ │ Fantasy  │ │  Auth    │ │  News    │
   │ Service  │ │ Service  │ │ Service  │ │ Service  │ │ Service  │
   └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
         │            │            │            │            │
         ▼            ▼            ▼            ▼            ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
   │Scouting  │ │  AI     │ │Analytics │ │Payment   │ │  Admin   │
   │Service   │ │ Service │ │ Service  │ │Service   │ │ Service  │
   └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
```

### Service Details

#### 1. Match Service
- **Purpose**: Live scores, ball-by-ball data, match schedules
- **Tech**: Node.js/Express, WebSocket (Socket.io)
- **Database**: PostgreSQL (match data), Redis (live data)
- **External APIs**: CricAPI, Cricbuzz, Sportmonks
- **Scaling**: Horizontal (CPU-bound - parsing)

#### 2. Player Service
- **Purpose**: Player profiles, stats, rankings, milestones
- **Tech**: Node.js/Express
- **Database**: PostgreSQL (read replicas for stats)
- **Cache**: Redis (player summaries, rankings)
- **Scaling**: Horizontal (read-heavy, cache-friendly)

#### 3. Fantasy Service
- **Purpose**: Team generator, predictions, optimization
- **Tech**: Node.js/Express + Python (optimization engine)
- **Database**: PostgreSQL, Redis (leaderboards)
- **Scaling**: Horizontal, burst capacity during IPL/major events

#### 4. AI Service
- **Purpose**: Predictions, ML models, chatbot
- **Tech**: Python/FastAPI, PyTorch, XGBoost, LangChain
- **Database**: PostgreSQL (predictions), S3 (models)
- **Infrastructure**: GPU instances for training, CPU for inference
- **Scaling**: Horizontal with model sharding

#### 5. Analytics Service
- **Purpose**: Advanced stats, heatmaps, wagon wheels, trends
- **Tech**: Node.js/Express + Python (computation)
- **Database**: TimescaleDB (time-series), PostgreSQL
- **Cache**: Redis (computed results)
- **Scaling**: CPU-intensive, cache-first strategy

#### 6. Scouting Service
- **Purpose**: Talent identification, scouting reports
- **Tech**: Node.js/Express
- **Database**: PostgreSQL
- **Scaling**: Moderate load, enterprise-focused

#### 7. Auth Service
- **Purpose**: Authentication, authorization, session management
- **Tech**: Node.js/Express
- **Database**: PostgreSQL (user data), Redis (sessions)
- **Scaling**: Horizontal (stateless JWT + Redis sessions)
- **Providers**: JWT, OAuth (Google, Facebook), Magic Link

#### 8. Payment Service
- **Purpose**: Subscriptions, payments, invoices
- **Tech**: Node.js/Express
- **Integration**: Stripe, Razorpay, PayPal
- **Database**: PostgreSQL (subscriptions, transactions)
- **Scaling**: Horizontal

---

## DATA FLOW ARCHITECTURE

### Real-time Match Data Flow

```
External API ──> Data Ingestion Worker ──> Kafka ──> Match Service (process)
                                                        │
                                                        ├──> PostgreSQL (persist)
                                                        ├──> Redis (live cache)
                                                        └──> WebSocket (push to clients)
                                                              │
                                                              ▼
                                                        Next.js Frontend
                                                        (SWR + WebSocket)
```

### AI Prediction Flow

```
Match Scheduled ──> Prediction Trigger
                        │
                        ▼
              ┌─────────────────────┐
              │ Feature Engineering  │
              │ - Team form          │
              │ - Head-to-head       │
              │ - Venue stats        │
              │ - Player form        │
              │ - Weather data       │
              │ - Toss history       │
              └─────────────────────┘
                        │
                        ▼
              ┌─────────────────────┐
              │ ML Model Ensemble    │
              │ - XGBoost (60%)      │
              │ - Random Forest(25%) │
              │ - Neural Net (15%)   │
              └─────────────────────┘
                        │
                        ▼
              ┌─────────────────────┐
              │ Ensemble Aggregation │
              │ - Weighted average   │
              │ - Confidence calc    │
              │ - Feature importance │
              └─────────────────────┘
                        │
                        ▼
              ┌─────────────────────┐
              │ Cache & Store        │
              │ - Redis (5min TTL)   │
              │ - PostgreSQL (log)   │
              └─────────────────────┘
                        │
                        ▼
                   Frontend Display
              (Prediction cards with
               confidence % + reasoning)
```

### Analytics Computation Flow

```
Analytics Request ──> API Gateway ──> Analytics Service
                                          │
                                    Cache Hit? ──Yes──> Return cached
                                          │
                                         No
                                          ▼
                              ┌────────────────────┐
                              │ Compute Engine      │
                              │ - Aggregate stats   │
                              │ - Generate heatmaps │
                              │ - Calculate metrics │
                              │ - Trend analysis    │
                              └────────────────────┘
                                          │
                                          ▼
                                    Cache Result
                                          │
                                          ▼
                                    Return Response
```

---

## TECHNICAL STACK DETAILS

### Frontend Stack
| Component | Technology | Purpose |
|-----------|-----------|---------|
| Framework | Next.js 14 (App Router) | SSR, SSG, ISR, API routes |
| Language | TypeScript 5.x | Type safety |
| Styling | Tailwind CSS 3.x + CSS Modules | Utility-first styling |
| Animation | Framer Motion 11.x | Smooth transitions, micro-interactions |
| Charts | Recharts 2.x + D3.js 7.x | Graphs, heatmaps, wagon wheels |
| State Management | Zustand + React Query (TanStack) | Client state + server state |
| Forms | React Hook Form + Zod | Form validation |
| WebSocket | Socket.io Client | Real-time updates |
| PWA | next-pwa | Offline support, installable |
| Testing | Vitest + Playwright | Unit + E2E tests |

### Backend Stack
| Component | Technology | Purpose |
|-----------|-----------|---------|
| API Framework | Express.js (Node.js) | RESTful API |
| Language | TypeScript 5.x | Type safety |
| Auth | JWT (jsonwebtoken) + Passport.js | Authentication |
| ORM | Prisma + raw SQL for complex queries | Database access |
| Validation | Zod + express-validator | Request validation |
| Real-time | Socket.io 4.x | WebSocket connections |
| Queue | Bull (Redis) | Background jobs |
| Task Scheduling | node-cron + Agenda | Scheduled tasks |
| Testing | Jest + Supertest | API testing |

### AI/ML Stack
| Component | Technology | Purpose |
|-----------|-----------|---------|
| ML Framework | Python 3.11 + FastAPI | ML API microservice |
| Libraries | XGBoost, Scikit-learn, LightGBM | Traditional ML models |
| Deep Learning | PyTorch 2.x | Neural networks |
| NLP | LangChain + OpenAI/GPT-4 | AI chatbot, content generation |
| Model Serving | ONNX Runtime + BentoML | Model deployment |
| Feature Store | Redis + S3 | Feature management |
| MLOps | MLflow + AWS SageMaker | Model lifecycle |
| Vector DB | Pinecone / pgvector | RAG for chatbot |

### Database Stack
| Database | Purpose | Scaling Strategy |
|----------|---------|-----------------|
| PostgreSQL (Aurora) | Primary database | Read replicas (x3), sharding |
| TimescaleDB | Time-series analytics | Hypertables, compression |
| Redis Cluster | Caching, sessions, real-time | Cluster mode (6 nodes) |
| S3 | Data lake, backups, model storage | Lifecycle policies |

### Infrastructure Stack
| Component | Technology | Purpose |
|-----------|-----------|---------|
| Cloud | AWS | Primary cloud provider |
| Compute | ECS Fargate (Docker) | Serverless containers |
| Kubernetes | EKS | For ML workloads |
| CI/CD | GitHub Actions + ArgoCD | Deployment pipeline |
| Monitoring | Datadog / Grafana + Prometheus | Observability |
| Logging | ELK Stack (Elasticsearch, Logstash, Kibana) | Log aggregation |
| CDN | Cloudflare + AWS CloudFront | Global content delivery |
| DNS | Route53 + Cloudflare | DNS management |
| Secrets | AWS Secrets Manager + Parameter Store | Secrets management |
| IaC | Terraform + Pulumi | Infrastructure as code |

---

## SCALING ARCHITECTURE FOR 1M USERS

### Caching Strategy (Multi-Layer)

```
┌───────────────────────────────────────────────────────────┐
│                    BROWSER CACHE                           │
│     (Service Worker, HTTP Cache Headers, SWR)              │
└───────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────────────────────────────────────┐
│                    CDN CACHE                               │
│     (Cloudflare - Static Assets, API responses)            │
└───────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────────────────────────────────────┐
│                    REDIS CACHE                             │
│     Cluster Mode (6 shards, 3 replicas each)              │
│     - Live scores: 2s TTL                                 │
│     - Player stats: 5min TTL                              │
│     - Rankings: 1hr TTL                                   │
│     - Predictions: 5min TTL                               │
└───────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────────────────────────────────────┐
│                    APPLICATION CACHE                       │
│     (In-memory LRU cache per service instance)            │
└───────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────────────────────────────────────┐
│                    DATABASE CACHE                          │
│     (PostgreSQL shared buffers + TimescaleDB caching)     │
└───────────────────────────────────────────────────────────┘
```

### Database Scaling Strategy

```
1M Users / 200K DAU / 10K concurrent

┌─────────────────────────────────────────────────────┐
│                   WRITE MASTER                        │
│           (Primary - r6g.large → r6g.xlarge)         │
│           Writes: matches, ball_by_ball, users       │
└─────────────────────────────────────────────────────┘
                    │     │     │
        ┌───────────┘     │     └───────────┐
        ▼                 ▼                 ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  Read        │ │  Read        │ │  Read        │
│  Replica 1   │ │  Replica 2   │ │  Replica 3   │
│  (Analytics) │ │  (Scores)    │ │  (API)       │
└──────────────┘ └──────────────┘ └──────────────┘
        │                 │                 │
        ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────┐
│              pgBouncer (Connection Pooling)           │
└─────────────────────────────────────────────────────┘

Horizontal Sharding (future):
- Users: shard by user_id hash
- Matches: shard by date range
- Ball_by_ball: shard by match_id
```

### Auto-scaling Strategy

```
Frontend (Next.js):
  - Metric: CPU > 70% OR memory > 80%
  - Min: 2 instances (multi-AZ)
  - Max: 20 instances (peak traffic)
  - Scale-up: +2 every minute
  - Scale-down: -1 every 5 minutes

Backend API:
  - Metric: Request count > 1000/min per instance
  - Min: 3 instances (multi-AZ)
  - Max: 30 instances
  - Target: 500 concurrent connections per instance

ML Service:
  - Metric: Queue depth OR CPU > 60%
  - Min: 2 instances
  - Max: 10 instances (GPU)
  - Scheduled scaling: IPL matches

WebSocket:
  - Metric: Connection count
  - Min: 3 instances
  - Max: 15 instances
  - 10,000 connections per instance max
```

### Performance Targets

| Metric | Target | Measurement |
|--------|--------|------------|
| API Response Time (p50) | < 50ms | Datadog APM |
| API Response Time (p99) | < 200ms | Datadog APM |
| Page Load Time | < 1.5s | Lighthouse |
| Time to Interactive | < 2s | Lighthouse |
| Live Score Latency | < 2s | Internal monitoring |
| WebSocket Message Delay | < 500ms | Internal monitoring |
| Database Query Time (p95) | < 100ms | pg_stat_statements |
| Cache Hit Ratio | > 90% | Redis metrics |
| Uptime | 99.99% | CloudWatch |
| Error Rate | < 0.1% | Datadog |

---

## SECURITY ARCHITECTURE

```
┌─────────────────────────────────────────────────────────┐
│                    SECURITY LAYERS                        │
├─────────────────────────────────────────────────────────┤
│ 1. CLOUDFLARE WAF                                        │
│    - DDoS protection                                     │
│    - Rate limiting                                       │
│    - Bot management                                      │
│    - IP reputation filtering                             │
├─────────────────────────────────────────────────────────┤
│ 2. API GATEWAY                                           │
│    - Request validation                                  │
│    - Rate limiting (per user/endpoint)                   │
│    - API key validation                                  │
│    - Request signing verification                        │
├─────────────────────────────────────────────────────────┤
│ 3. APPLICATION LAYER                                     │
│    - JWT with short expiry (15min) + refresh tokens      │
│    - CORS configuration                                  │
│    - Helmet.js security headers                          │
│    - Input sanitization (XSS prevention)                 │
│    - SQL injection protection (parameterized queries)    │
│    - CSRF tokens                                         │
├─────────────────────────────────────────────────────────┤
│ 4. DATA LAYER                                            │
│    - Encryption at rest (AES-256)                        │
│    - Encryption in transit (TLS 1.3)                     │
│    - Column-level encryption (PII data)                  │
│    - Audit logging                                       │
│    - Backup encryption                                   │
└─────────────────────────────────────────────────────────┘
```

---

## DISASTER RECOVERY

| Scenario | RTO | RPO | Strategy |
|----------|-----|-----|----------|
| Single AZ failure | 5min | 0 | Multi-AZ deployment |
| Service failure | 2min | 0 | Auto-healing + health checks |
| Database failure | 15min | 5min | Aurora Multi-AZ + backups |
| Region failure | 30min | 15min | Multi-region (us-east-1 + ap-south-1) |
| Data corruption | 1hr | 24hr | Point-in-time recovery |
| Full disaster | 4hr | 1hr | Cross-region replication |

---

## OBSERVABILITY

### Metrics (Prometheus + Datadog)
- Request rate, latency, errors (RED metrics)
- CPU, memory, network per service
- Database connection pool, query latency
- Redis cache hit ratio, memory usage
- Queue depth (Bull/Kafka)
- WebSocket connection count
- Business metrics (signups, predictions, searches)

### Logging (ELK Stack)
- Structured JSON logging (structured-log)
- Request ID tracing across services
- Error tracking (Sentry)
- Audit logs for enterprise features
- API usage logs for billing

### Tracing (OpenTelemetry)
- Distributed tracing across microservices
- Database query tracing
- External API call tracing
- ML inference tracing
- Frontend performance tracing (RUM)
