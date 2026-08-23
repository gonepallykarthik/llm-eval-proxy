# LLM Evaluation Gateway & Proxy

[![CI & Evaluation Gate](https://github.com/org/llm-eval-proxy/actions/workflows/eval-gate.yml/badge.svg)](https://github.com/org/llm-eval-proxy/actions)
[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com)
[![Redis Stack](https://img.shields.io/badge/Redis-Vector_Search-DC382D.svg)](https://redis.io)
[![DeepEval](https://img.shields.io/badge/DeepEval-CI_Gate-orange.svg)](https://deepeval.confident-ai.com)

A production-grade, high-throughput LLM Gateway & Evaluation Proxy built with **Python 3.12+**, **FastAPI**, **Redis Vector Search (RediSearch HNSW)**, and **DeepEval**. Provides intelligent semantic caching, zero-retention PII sanitization, intent-based dynamic routing, circuit-breaker failover, and automated CI/CD evaluation gates.

---

## Architecture Overview

```mermaid
flowchart TD
    Client["Client Application"] -->|HTTP / SSE Request| AuthMW["API Key Authentication Middleware"]
    AuthMW --> Sanitizer["PII Sanitizer (Zero-Retention Masking)"]
    Sanitizer --> CacheCheck{"Semantic Cache Lookup (Redis HNSW)"}
    
    CacheCheck -->|Cache Hit (Cosine Distance <= 0.08)| CacheReturn["Return Cached Response / SSE Stream"]
    CacheReturn --> Client
    
    CacheCheck -->|Cache Miss| IntentRouter["Intent Heuristics Router"]
    IntentRouter --> CircuitBreaker["Circuit Breaker & Resilience Manager"]
    
    CircuitBreaker --> FallbackCascade{"Provider Fallback Chain"}
    FallbackCascade -->|Primary (e.g. Gemini / Claude / GPT-4o)| LLM1["Active Provider Adapter"]
    FallbackCascade -->|On 429 RateLimit or Failure| LLM2["Secondary Provider Adapter"]
    FallbackCascade -->|Local / Testing Safe Net| MockLLM["MockProvider (Deterministic)"]
    
    LLM1 --> ResponseGen["Response Aggregator & SSE Formatter"]
    LLM2 --> ResponseGen
    MockLLM --> ResponseGen
    
    ResponseGen --> AsyncStore["Async Semantic Cache Store"]
    AsyncStore -.-> RedisStore[("Redis Vector DB")]
    ResponseGen --> Metrics["Prometheus Telemetry & OpenTelemetry Tracing"]
    ResponseGen --> Client
```

---

## Key Features

- **Semantic Vector Caching**: Sub-millisecond similarity cache powered by Redis Stack vector search with HNSW indexing and local `sentence-transformers/all-MiniLM-L6-v2` embeddings (384 dims).
- **PII Detection & Redaction**: Fast regex-based sanitization that masks Social Security Numbers (`[REDACTED_SSN]`), credit card numbers, email addresses, phone numbers, and API tokens before persistent storage or upstream dispatch.
- **Intent-Based Dynamic Routing**: Automatically selects the optimal LLM provider and model based on prompt heuristics (code syntax, SQL queries, complex reasoning keywords, context length) and custom routing headers (`X-Routing-Strategy: quality-first | cost-optimized`).
- **Circuit Breaker Resilience**: Per-provider sliding window failure tracking, state transitions (`CLOSED` -> `OPEN` -> `HALF_OPEN`), probe traffic throttling, and automated fallback chains across providers.
- **OpenAI-Compatible Chat API**: Fully compliant with OpenAI specification for `/v1/chat/completions`, supporting both batch responses and Server-Sent Events (SSE) streaming.
- **Automated DeepEval CI Gate**: Golden dataset evaluation runner validating faithfulness (threshold >= 0.85) and hallucination (threshold <= 0.15) to prevent quality regressions in CI/CD.
- **Observability**: Real-time Prometheus metrics (`/metrics`) tracking Time-to-First-Token (TTFT), token throughput, latency percentiles, cache hit ratios, and PII detection counters.

---

## Quick Start with Docker Compose

Ensure [Docker](https://docs.docker.com/get-docker/) and Docker Compose are installed.

```bash
# 1. Clone repository
git clone https://github.com/org/llm-eval-proxy.git
cd llm-eval-proxy

# 2. Launch Gateway and Redis Vector Stack
docker compose up -d

# 3. Verify services are healthy
curl http://localhost:8000/health
```

Access **RedisInsight GUI** at [http://localhost:8001](http://localhost:8001) to inspect vector embeddings and cache keys.

---

## API Reference

### 1. Health Check

```bash
curl -X GET http://localhost:8000/health
```

**Response:**
```json
{
  "status": "healthy",
  "redis": "connected",
  "version": "0.1.0"
}
```

---

### 2. Chat Completions (Non-Streaming)

```bash
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-API-Key: dev-key-001" \
  -d '{
    "model": "mock-gpt-4o",
    "messages": [
      {"role": "user", "content": "How do I reset my password?"}
    ],
    "temperature": 0.7,
    "max_tokens": 256
  }'
```

**Response:**
```json
{
  "id": "chatcmpl-mock-3f7a81c2e401",
  "object": "chat.completion",
  "created": 1724419200,
  "model": "mock-gpt-4o",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "To reset your account password, please follow these steps:\n1. Navigate to the login portal and click 'Forgot Password'..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 7,
    "completion_tokens": 64,
    "total_tokens": 71
  },
  "cached": false
}
```

---

### 3. Chat Completions (Server-Sent Events Streaming)

```bash
curl -N -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-API-Key: dev-key-001" \
  -d '{
    "messages": [
      {"role": "user", "content": "Explain python async coroutines"}
    ],
    "stream": true
  }'
```

**Response Stream:**
```text
data: {"id":"chatcmpl-mock-8a9b1c","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant","content":"Here "},"finish_reason":null}],"model":"mock-gpt-4o"}

data: {"id":"chatcmpl-mock-8a9b1c","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":null,"content":"is an overview... "},"finish_reason":null}],"model":"mock-gpt-4o"}

data: {"id":"chatcmpl-mock-8a9b1c","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":null,"content":null},"finish_reason":"stop"}],"model":"mock-gpt-4o"}

data: [DONE]
```

---

### 4. Prometheus Metrics

```bash
curl http://localhost:8000/metrics
```

Key exported metrics:
- `llm_proxy_requests_total{provider, model, status, cache_hit}`
- `llm_proxy_request_duration_seconds{provider, model}`
- `llm_proxy_ttft_seconds{provider, model}`
- `llm_proxy_tokens_total{provider, model, type}`
- `llm_proxy_cache_operations_total{operation, status}`
- `llm_proxy_pii_detected_total{pii_type}`
- `llm_proxy_circuit_breaker_state{provider}`

---

## Configuration Reference

All settings can be configured via environment variables or a `.env` file:

| Variable | Type | Default | Description |
|---|---|---|---|
| `APP_NAME` | string | `llm-eval-proxy` | Service identifier name |
| `LOG_LEVEL` | string | `INFO` | Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |
| `AUTH_ENABLED` | bool | `true` | Enforce `X-API-Key` authentication header |
| `GATEWAY_API_KEYS` | JSON / string | `{"dev-key-001":"dev_service"}` | Map of valid API keys to tenant identifiers |
| `REDIS_URL` | string | `redis://localhost:6379` | Redis Stack connection URL |
| `CACHE_TTL_SECONDS` | int | `86400` | Semantic cache entry time-to-live in seconds (24h) |
| `CACHE_SIMILARITY_THRESHOLD` | float | `0.08` | Max cosine distance for semantic cache hits |
| `EMBEDDING_PROVIDER` | string | `local` | Embedding backend (`local`, `openai`, `gemini`) |
| `EMBEDDING_MODEL_NAME` | string | `all-MiniLM-L6-v2` | Embedding model identifier |
| `DEFAULT_PROVIDER` | string | `mock` | Default LLM provider adapter |
| `FALLBACK_CHAIN` | list[str] | `["gemini", "anthropic", "openai"]` | Ordered provider fallback cascade |
| `CB_FAILURE_THRESHOLD` | int | `5` | Consecutive failures before opening circuit breaker |
| `CB_FAILURE_WINDOW_SECONDS` | int | `30` | Sliding window in seconds for tracking failures |
| `CB_COOLDOWN_SECONDS` | int | `60` | Cooldown duration before transitioning to `HALF_OPEN` |
| `CB_HALF_OPEN_PROBE_RATIO` | float | `0.10` | Percentage of probe traffic permitted in `HALF_OPEN` |
| `CB_REQUEST_TIMEOUT_MS` | int | `8000` | Upstream provider timeout in milliseconds |

---

## Local Development & Testing

### 1. Install Dependencies

```bash
# Setup Python 3.12 virtual environment
python3.12 -m venv .venv
source .venv/bin/activate

# Install in editable mode with development dependencies
pip install -e .[dev]
```

### 2. Run Test Suite

```bash
# Run all unit and integration tests
pytest -v

# Run with test coverage report
pytest --cov=app --cov-report=term-missing
```

### 3. Run Evaluation Gate

```bash
# Run standalone evaluation against golden dataset
python scripts/run_evals.py --threshold 0.85 --dataset tests/eval_golden_dataset.json --output eval_report.json
```

---

## Project Structure

```
llm-eval-proxy/
├── .github/
│   └── workflows/
│       └── eval-gate.yml          # GitHub Actions CI/CD eval pipeline
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── chat.py            # POST /v1/chat/completions handler
│   │       ├── health.py          # GET /health & /ready endpoints
│   │       └── schemas.py         # OpenAI-compatible Pydantic v2 schemas
│   ├── core/
│   │   ├── config.py              # Centralized Settings & environment parsing
│   │   ├── dependencies.py        # FastAPI dependency injection providers
│   │   ├── exceptions.py          # Unified Gateway exception hierarchy
│   │   └── logging.py             # Structured JSON logging via structlog
│   ├── middleware/
│   │   └── auth.py                # X-API-Key tenant auth middleware
│   ├── services/
│   │   ├── cache/
│   │   │   ├── redis_vector.py    # Redis RediSearch vector store wrapper
│   │   │   └── semantic_cache.py  # Cosine similarity semantic caching
│   │   ├── circuit_breaker/
│   │   │   └── breaker.py         # Provider circuit breakers & registry
│   │   ├── embeddings/
│   │   │   ├── base.py            # Abstract BaseEmbeddingService
│   │   │   ├── factory.py         # Embedding service factory
│   │   │   └── local.py           # Sentence-transformers local embeddings
│   │   ├── providers/
│   │   │   ├── base.py            # Abstract BaseLLMProvider contract
│   │   │   ├── factory.py         # Provider adapter factory
│   │   │   ├── mock.py            # MockProvider for testing & development
│   │   │   ├── openai.py          # OpenAI adapter skeleton
│   │   │   ├── anthropic.py       # Anthropic adapter skeleton
│   │   │   └── gemini.py          # Google Gemini adapter skeleton
│   │   ├── router/
│   │   │   └── intent_router.py   # Dynamic heuristic intent router
│   │   └── sanitizer/
│   │       └── pii.py             # Regex PII detector & sanitizer
│   ├── telemetry/
│   │   ├── metrics.py             # Prometheus metrics registry & helper functions
│   │   └── tracing.py             # OpenTelemetry distributed tracing setup
│   └── main.py                    # FastAPI application factory & lifespan
├── scripts/
│   └── run_evals.py               # Standalone evaluation runner script
├── tests/
│   ├── conftest.py                # Shared pytest fixtures & test client
│   ├── eval_golden_dataset.json   # 25+ golden test cases for eval
│   ├── test_auth.py               # Authentication middleware tests
│   ├── test_chat_endpoint.py      # /v1/chat/completions endpoint tests
│   ├── test_circuit_breaker.py    # Circuit breaker state transition tests
│   ├── test_evaluators.py         # DeepEval & golden dataset tests
│   ├── test_intent_router.py      # Intent heuristics routing tests
│   ├── test_pii_sanitizer.py      # Regex PII detection & redaction tests
│   └── test_providers.py          # MockProvider & ProviderFactory tests
├── Dockerfile                     # Multi-stage production container
├── docker-compose.yml             # Local Docker Compose setup (App + Redis Stack)
├── pyproject.toml                 # Packaging & tool configurations
└── README.md                      # Project documentation
```

---

## License

MIT License. Designed for high-throughput LLM gateway production workloads.
