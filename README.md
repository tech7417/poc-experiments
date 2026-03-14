# POC Experiments

> Proof of concept experiments, technical spikes, and architecture explorations

## What's Here

Each folder is a self-contained POC with its own README explaining the problem, approach, and findings.

## Experiments

| POC | Description | Status |
|-----|-------------|--------|
| `websocket-scaling` | WebSocket connection scaling strategies | Planned |
| `rate-limiting` | Rate limiting patterns (Redis, in-memory) | Planned |
| `caching-strategies` | Cache-aside, write-through, read-through | Planned |
| `message-queue` | Bull, RabbitMQ, Kafka comparison | Planned |
| `circuit-breaker` | Circuit breaker pattern implementation | Planned |

## Folder Structure

```
poc-experiments/
├── README.md
├── websocket-scaling/
├── rate-limiting/
├── caching-strategies/
├── message-queue/
└── circuit-breaker/
```

## Branching Strategy

- `main` - completed, documented POCs only
- `poc/experiment-name` - active experiment in progress
