# AWS FinOps Container Optimization

A comprehensive simulation and reference architecture for applying FinOps (Cloud Financial Operations) best practices to AI/ML workloads running on AWS ECS and EKS. This project demonstrates measurable cost optimization across two vectors: **Kubernetes compute rightsizing** and **AI token-cost optimization**.

---

## Business Problem

Organizations running AI/ML workloads on AWS containers face two converging cost challenges:

| Cost Vector | Problem | Typical Waste |
|---|---|---|
| **Compute (K8s)** | Over-provisioned pods, unused reserved instances, reliance on on-demand pricing | 30-50% of compute spend |
| **AI/LLM Tokens** | Expensive models used for every task, no caching, no model routing | 40-60% of AI API spend |

Without structured FinOps practices, AI teams lack visibility into per-workload costs, cannot attribute spend to teams/projects, and have no automated mechanisms to rightsize or optimize. This simulation provides a **repeatable demonstration** of how to achieve ~50% total cost savings through a combination of Kubernetes rightsizing, spot instance adoption, semantic caching, and intelligent model routing.

---

## System Architecture

### High-Level Layers

```
┌──────────────────────────────────────────────────────────────────────┐
│                      FINOPS MANAGEMENT LAYER                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐ │
│  │  Budget  │  │  Policy  │  │  Cost    │  │  Showback/Chargeback │ │
│  │ Controls │  │  Engine  │  │  Alerts  │  │  Reports             │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
                                    │
┌──────────────────────────────────────────────────────────────────────┐
│                     ORCHESTRATION LAYER                              │
│  ┌─────────────────────┐  ┌─────────────────────┐                   │
│  │   ECS Cluster       │  │   EKS Cluster        │                   │
│  │  ┌───────────────┐  │  │  ┌───────────────┐  │                   │
│  │  │ AI Training   │  │  │  │ ML Inference  │  │                   │
│  │  │ Tasks (Fargate│  │  │  │ Pods (Spot +  │  │                   │
│  │  │  + EC2)       │  │  │  │  On-Demand)  │  │                   │
│  │  └───────────────┘  │  │  └───────────────┘  │                   │
│  └─────────────────────┘  └─────────────────────┘                   │
└──────────────────────────────────────────────────────────────────────┘
                                    │
┌──────────────────────────────────────────────────────────────────────┐
│                      AI SIMULATION LAYER                             │
│  ┌──────────────────┐  ┌───────────────┐  ┌──────────────────────┐  │
│  │  AI Gateway Mock │  │ Load Generator│  │   Inference API      │  │
│  │  (FastAPI)       │  │ (Async Python)│  │   (Simulated Model)  │  │
│  │  - Token costing │  │ - Pattern     │  │                      │  │
│  │  - Model routing │  │   generation  │  │                      │  │
│  │  - Redis caching │  │ - Duplicate   │  │                      │  │
│  │  - Rate limiting │  │   requests    │  │                      │  │
│  └────────┬─────────┘  └───────────────┘  └──────────────────────┘  │
└───────────┼──────────────────────────────────────────────────────────┘
            │
┌───────────┼──────────────────────────────────────────────────────────┐
│  ┌────────▼─────────┐  ┌────────────────┐  ┌─────────────────────┐  │
│  │   Redis Cache    │  │  Event Bus     │  │  PostgreSQL         │  │
│  │  (Semantic Cache)│  │  (Pub/Sub)     │  │  (Event Store)      │  │
│  └──────────────────┘  └────────────────┘  └─────────────────────┘  │
│                      DATA & MESSAGING LAYER                          │
└──────────────────────────────────────────────────────────────────────┘
            │
┌───────────┼──────────────────────────────────────────────────────────┐
│  ┌────────▼─────────┐  ┌────────────────┐  ┌─────────────────────┐  │
│  │   Prometheus     │  │   Grafana      │  │   CloudWatch        │  │
│  │  (Metrics Store) │  │  (Dashboards)  │  │  (AWS Native)       │  │
│  └──────────────────┘  └────────────────┘  └─────────────────────┘  │
│                     MONITORING & OBSERVABILITY LAYER                 │
└──────────────────────────────────────────────────────────────────────┘
```

### Component Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│  EVENT-DRIVEN BACKEND (FastAPI)                                      │
│                                                                      │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────────┐ │
│  │  REST API  │  │  WebSocket │  │ Event Bus  │  │  Event Store  │ │
│  │  /api/*    │  │  /ws       │  │ (Pub/Sub)  │  │  (PostgreSQL) │ │
│  └────────────┘  └────────────┘  └────────────┘  └───────────────┘ │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Services: Users, Tasks, Events, Notifications                │   │
│  └──────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

### Optimization Simulation Flow

```
PHASE 1: UNOPTIMIZED
┌─────────┐     ┌──────────────────┐     ┌──────────┐
│ Load    │────▶│ AI Gateway       │────▶│ GPT-4    │
│ Gen     │     │ (No Cache)       │     │ (100%)   │
│         │     │                  │     │ $0.09/1K │
│ 60 req/ │     │ Over-provisioned │     │ tokens   │
│ min     │     │ K8s pods         │     │          │
└─────────┘     └──────────────────┘     └──────────┘
                    Cost: HIGH

PHASE 2: OPTIMIZED
┌─────────┐     ┌──────────────────┐     ┌──────────────┐
│ Load    │────▶│ AI Gateway       │────▶│ GPT-4    30% │
│ Gen     │     │ (Redis Cache     │     │ GPT-3.5  50% │
│         │     │  70% hit rate)   │     │ Haiku    20% │
│ 60 req/ │     │                  │     │              │
│ min     │     │ Rightsized pods  │     │ $0.001-0.09  │
└─────────┘     └──────────────────┘     └──────────────┘
                    Cost: ~50% REDUCTION
```

### Data Flow

```
Training Workflow:
  S3 (Data) ──▶ EFS (Shared) ──▶ ECS/EKS (Training) ──▶ S3 (Model Artifacts)
                                    │
                              CloudWatch (Metrics) ──▶ Cost Tracking

Inference Workflow:
  API Gateway ──▶ ALB ──▶ ECS/EKS (Inference Pods) ──▶ Response
                            │
                     CloudWatch Logs ──▶ Cost Attribution

Cost Monitoring Pipeline:
  CloudWatch ──▶ Cost & Usage Reports ──▶ S3 ──▶ Athena ──▶ QuickSight
      │
  Custom Metrics ◀── Container Insights ◀── ECS/EKS
```

---

## Design Considerations & Tradeoffs

### 1. Mock AI Gateway vs Real API Integration

| Approach | Pros | Cons |
|---|---|---|
| **Mock Gateway (chosen)** | Zero cost to run, deterministic metrics, safe for CI/CD, reproducible demos | Simulated latency/tokens, no real model behavior |
| **Real API Integration** | Accurate cost data, real model behavior | Expensive at scale, rate limits, non-deterministic |

**Decision**: Mock gateway with realistic pricing tables. Provides reproducible demonstrations without incurring API costs. Token estimation uses a 4-char-per-token heuristic which approximates real model behavior within ~15% accuracy for English text.

### 2. Redis Caching vs In-Memory Cache

| Approach | Pros | Cons |
|---|---|---|
| **Redis (primary)** | Persistent, distributed, TTL support, shared across replicas | Added infrastructure dependency, ~30MB memory overhead |
| **In-Memory (fallback)** | Zero dependencies, fast, simpler deployment | Lost on restart, no sharing between instances, memory-limited |

**Decision**: Redis primary with in-memory fallback. If Redis is unavailable, the gateway degrades gracefully to in-memory caching. This ensures the demo always works while demonstrating production-grade caching infrastructure.

### 3. Two-Phase Simulation Pattern

| Approach | Pros | Cons |
|---|---|---|
| **Before/After phases (chosen)** | Clear comparison, linear narrative, easy to understand | Doesn't demonstrate continuous optimization |
| **Gradual optimization** | More realistic progression | Harder to demo, requires longer runtime |

**Decision**: Distinct unoptimized vs optimized phases. This creates a clear "A/B" comparison for stakeholders. Each phase runs independently and collects separate metrics for direct cost comparison.

### 4. Prometheus + Grafana vs AWS CloudWatch Native

| Approach | Pros | Cons |
|---|---|---|
| **Prometheus + Grafana (chosen)** | Portable (any K8s), rich AI-specific dashboards, OSS | Extra infra to manage, duplicate of CloudWatch for AWS-native metrics |
| **CloudWatch Native** | Zero additional infra, integrated with AWS billing | Limited AI-specific visualization, vendor lock-in, lower dashboard customization |

**Decision**: Prometheus + Grafana for the simulation layer (AI-specific metrics like tokens, cache ratios, model distribution) alongside CloudWatch for infrastructure metrics. This dual approach provides best-in-class AI cost observability while maintaining AWS-native infrastructure monitoring.

### 5. Event-Driven Backend Architecture

| Approach | Pros | Cons |
|---|---|---|
| **Event Bus + WebSocket (chosen)** | Real-time updates, loose coupling, replay capability | Complexity, eventual consistency, debugging overhead |
| **Request-Response (sync)** | Simpler, transactional consistency, easier to debug | Tight coupling, no real-time, higher latency under load |

**Decision**: Hybrid approach — event bus for async workflows (notifications, cost alerts, batch job completion) with synchronous REST endpoints for CRUD operations. WebSocket layer provides real-time cost updates to the dashboard.

### 6. Kubernetes Deployments vs Docker Compose (Local)

| Approach | Pros | Cons |
|---|---|---|
| **Docker Compose (local dev)** | Fast iteration, no cluster needed, simpler debugging | No autoscaling, no spot simulation, single-node |
| **Kubernetes (production)** | Realistic scaling, spot instances, production-grade | Slower iteration, requires cluster, higher resource usage |

**Decision**: Both. Docker Compose (`docker-compose-ai-sim.yml`) for quick local demos and development, Kubernetes manifests (`platform/`) for production-grade simulations. The load generator and gateway are identical across both runtimes.

### 7. Cost Calculation Strategy

- **Token counting**: Uses character-length heuristic (len/4) rather than actual tokenizers, keeping the mock stateless and fast while maintaining realistic cost ratios between models
- **Model pricing**: Mirrors real OpenAI/Anthropic pricing as of 2024, enabling realistic savings projections
- **Cache economics**: 70% cache hit rate assumption is conservative — real semantic caching at query-level often achieves 40-60%, but the demonstration includes high duplicate rates (70%) to clearly show the impact

### 8. Infrastructure as Code Approach

| Approach | Pros | Cons |
|---|---|---|
| **Terraform (chosen)** | Multi-cloud, state management, modular, large ecosystem | Learning curve, state file management complexity |
| **CloudFormation** | Deeper AWS integration, no state management | AWS-only, verbose, less portable |

**Decision**: Terraform for IaC across EKS, ECS, VPC, budgets, and cost anomaly detection. Provides a single toolchain for multi-cloud FinOps scenarios while CloudFormation remains available for AWS-specific resources.

---

## Key Features

- **Real-time event streaming** via WebSockets with pub/sub event bus
- **AI cost simulation** with configurable model pricing, token counting, and caching
- **Before/after comparison** demonstrating measurable cost reduction (~50%)
- **Semantic caching** via Redis with 70% cache hit rate simulation
- **Intelligent model routing** across 3 pricing tiers (GPT-4, GPT-3.5, Claude Haiku)
- **Prometheus + Grafana monitoring** with AI-specific cost dashboards
- **Event sourcing** with persistent event store (PostgreSQL)
- **Kubernetes rightsizing** demonstration (60% resource reduction)

## Quick Start

### Docker Compose (Local Demo)

```bash
# Start AI simulation stack
docker compose -f docker-compose-ai-sim.yml up -d

# Access services
AI Gateway:  ${BASE_URL}:8080
Prometheus:  ${BASE_URL}:9092
Grafana:     ${BASE_URL}:3000  (admin/admin)
```

### Kubernetes (Full Simulation)

```bash
# Run complete optimization simulation
./test-ai-optimization.sh all

# Or step-by-step
./test-ai-optimization.sh build     # Build & push images
./test-ai-optimization.sh phase1    # Unoptimized state + load test
./test-ai-optimization.sh phase2    # Optimized state + load test
./test-ai-optimization.sh monitoring # Setup Grafana dashboards
./test-ai-optimization.sh cleanup   # Remove resources
```

### Event-Driven App

```bash
docker-compose up -d
# Frontend: ${BASE_URL}:3000
# Backend:  ${BASE_URL}:8000
# API Docs: ${BASE_URL}:8000/docs
```

## Expected Results

```
Cost Optimization Results:
├── Kubernetes Compute:  40% reduction (rightsizing + spot)
├── AI Token Costs:      60% reduction (caching + model routing)
└── Total Infrastructure: 50% cost savings
```

## Project Structure

```
├── backend/                # FastAPI event-driven backend
│   ├── core/               # Event bus, WebSocket manager, config
│   └── main.py             # API entrypoint with WebSocket support
├── services/               # AI simulation microservices
│   ├── ai-gateway-mock/    # Mock AI gateway with token costing & caching
│   ├── ai-load-generator/  # Async load generator for both phases
│   ├── batch-worker/       # Simulated batch training worker
│   └── inference-api/      # Simulated model inference API
├── platform/               # Kubernetes manifests
│   ├── ai-gateway/         # AI Gateway + Redis deployment
│   ├── ai-load-generator/  # Load generator jobs
│   ├── grafana/            # Provisioned dashboards & datasources
│   ├── optimization-simulation/  # Before/after K8s configs
│   ├── kubecost/           # Cost allocation manifests
│   ├── spot-provisioning/  # Karpenter spot configuration
│   └── autoscaling/        # HPA/VPA policies
├── infra/terraform/        # IaC for AWS infrastructure
│   ├── eks-or-ecs/         # Cluster provisioning
│   ├── vpc/                # Network topology
│   ├── tagging/            # Cost allocation tagging
│   ├── budgets/            # Budget controls
│   └── cost-anomaly/       # Anomaly detection
├── docs/                   # Architecture, roadmap, strategy docs
├── docker-compose.yml      # Event-driven app stack
├── docker-compose-ai-sim.yml  # AI simulation stack
└── test-ai-optimization.sh # Full simulation orchestration
```

## Model Pricing (Simulated)

| Model | Input Cost / 1K tokens | Output Cost / 1K tokens |
|---|---|---|
| GPT-4 | $0.030 | $0.060 |
| GPT-3.5-Turbo | $0.001 | $0.002 |
| Claude Haiku | $0.00025 | $0.00125 |

## Monitoring & Metrics

### Prometheus Metrics
```
ai_tokens_total{type="input|output", model="gpt-4|gpt-3.5-turbo|claude-haiku"}
ai_cost_total{model="..."}
ai_request_duration_seconds{model="..."}
ai_cache_hits_total
ai_cache_misses_total
ai_active_requests
```

### Grafana Dashboards
- AI Token Cost (Hourly trend)
- AI Cache Hit Ratio
- AI Model Distribution
- Cost Savings (Cache Impact)
- Infrastructure utilization

## Further Reading

- [Architecture Deep Dive](docs/architecture.md)
- [FinOps Strategy](docs/finops-strategy.md)
- [AI Optimization Design](docs/ai-optimization-design.md)
- [Cost KPI Definitions](docs/cost-kpis.md)
- [Implementation Roadmap](docs/roadmap.md)
