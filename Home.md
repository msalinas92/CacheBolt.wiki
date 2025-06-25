# 🧠 Welcome to the CacheBolt Wiki

**CacheBolt** is a blazing-fast reverse proxy with smart caching and multi-backend object storage support (S3, GCS, Azure, Local). This wiki provides detailed documentation for users, operators, and developers.

---

## 📚 Table of Contents

### 🚀 Introduction
- [What is CacheBolt?](#what-is-cachebolt)
- [Common Use Cases](#common-use-cases)

### ⚙️ Usage Guides
- [Installation and Binaries](Installation)
- [YAML Configuration](Configuration)
- [Running with Docker](Docker-Usage)
- [Admin UI (Web Interface)](Admin-Interface)

### 📦 Cache Storage
- [Multi-backend Support (S3, GCS, Azure, Local)](Storage-Backends)
- [Cloud Authentication](Cloud-Authentication)
- [Memory-Based Eviction](Memory-Eviction)
- [Probabilistic Refreshing](Probabilistic-Refreshing)

### 📈 Observability
- [Prometheus Metrics](Prometheus-Metrics)
- [Tracing with OpenTelemetry (WIP)](Tracing-OpenTelemetry)

### 💡 Architecture & Request Flow
- [Request Lifecycle](Request-Flow)
- [Latency-based Failover](Latency-Failover)
- [Concurrency Limiting](Concurrency-Limiting)

### 🔧 Advanced
- [Invalidate Full Cache](Cache-Invalidation)
- [Inspect In-Memory Cache](Memory-Status-Endpoint)
- [Cross Compilation](Cross-Compilation)
- [Bundled UI Integration (Svelte)](Embedded-Admin-UI)

### 🛠️ Development
- [Building Locally](Building)
- [Codebase Structure](Code-Structure)
- [Testing](Testing)

### 📜 Legal
- [License](License)

---

## What is CacheBolt?

CacheBolt is a high-performance reverse proxy that serves responses with minimal latency — even when upstream services are slow or unavailable. It combines fast in-memory caching, persistent backend storage, and latency-based failover logic.

---

## Common Use Cases

- Accelerating public or internal REST APIs
- Serving static files backed by S3/GCS/Azure
- Shielding unstable services with smart failover
- Increasing availability during backend deployments
- Viewing and managing cached responses via Web UI

---

➡️ Ready to get started? Head over to the [Installation Guide](Installation)
