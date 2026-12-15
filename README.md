# Go API Gateway

> A lightweight, extensible HTTP API gateway in Go with reverse proxy, path-prefix routing, token-bucket rate limiting and Prometheus metrics.

[![Go](https://img.shields.io/badge/Go-1.24.5-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=flat-square&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Viper](https://img.shields.io/badge/Config-Viper-00ADD8?style=flat-square)](https://github.com/spf13/viper)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/go-api-gateway?style=flat-square&logo=github)](https://github.com/Rson9/go-api-gateway/commits/main)
[![Stars](https://img.shields.io/github/stars/Rson9/go-api-gateway?style=flat-square&logo=github)](https://github.com/Rson9/go-api-gateway/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/go-api-gateway?style=flat-square&logo=github)](https://github.com/Rson9/go-api-gateway/forks)

**English** | [简体中文](README.zh_CN.md)

## Overview

`go-api-gateway` reverse-proxies requests to different backend services by path prefix using YAML configuration. Routes are sorted by path length at startup so more specific rules match first. It includes a global token-bucket rate limiter and a separate management port for metrics.

## Features

- **Reverse proxy**: forwards requests with `net/http/httputil.ReverseProxy`.
- **Dynamic routing**: path-prefix rules with longest-prefix priority.
- **Rate limiting**: global token-bucket limiter with configurable rate and burst.
- **Prometheus metrics**: request count, latency distribution and in-flight requests.
- **Isolated management port**: `/metrics` runs separately from business traffic.
- **Configuration-driven**: ports, routes, rate limiting and metrics are managed in `configs/config.yaml`.

## Tech Stack

- Go 1.24.5
- Standard library `net/http`, `net/http/httputil`
- [Viper](https://github.com/spf13/viper) for configuration
- [Prometheus client_golang](https://github.com/prometheus/client_golang)
- `golangci-lint` for static checks

## Requirements

- Go 1.24.5 or later
- `golangci-lint` (only for development linting)

## Quick Start

### 1. Start mock backends

```bash
go run ./cmd/mock_backend/main.go 9091 service_a
go run ./cmd/mock_backend/main.go 9092 service_b
go run ./cmd/mock_backend/main.go 9093 service_a_users
```

### 2. Start the gateway

```bash
go run ./cmd/gateway/main.go
```

The gateway listens on `:8080` by default, and the metrics port on `:9099`.

### 3. Send requests

```bash
# Matches service_a
curl http://127.0.0.1:8080/service/a/anything

# Matches the more specific service_a_users route
curl http://127.0.0.1:8080/service/a/users/1

# Inspect Prometheus metrics
curl http://127.0.0.1:9099/metrics
```

## Configuration

The configuration file is `configs/config.yaml` (relative to the working directory):

```yaml
server:
  port: "8080"

routes:
  - name: "service_a"
    path: "/service/a"
    target: "http://127.0.0.1:9091"

  - name: "service_b"
    path: "/service/b"
    target: "http://127.0.0.1:9092"

  - name: "service_a_users"
    path: "/service/a/users"
    target: "http://127.0.0.1:9093"

rate_limiter:
  enabled: true
  rate: 10      # tokens generated per second (RPS)
  burst: 20     # token bucket capacity

management:
  port: "9099"
```

| Field | Description |
| --- | --- |
| `server.port` | Gateway business port |
| `routes[].name` | Route name used for the metrics `route` label |
| `routes[].path` | Path prefix to match |
| `routes[].target` | Backend service URL |
| `rate_limiter.enabled` | Enable the rate-limit middleware |
| `rate_limiter.rate` | Tokens generated per second |
| `rate_limiter.burst` | Token bucket capacity (allowed burst) |
| `management.port` | Prometheus management port |

## Monitoring

The management port exposes:

| Metric | Type | Labels | Description |
| --- | --- | --- | --- |
| `http_requests_total` | Counter | `route`, `method`, `code` | Total requests |
| `http_request_duration_seconds` | Histogram | `route`, `method` | Request latency distribution |
| `http_requests_in_flight` | Gauge | — | Current in-flight requests |

Example `prometheus.yml` scrape config:

```yaml
scrape_configs:
  - job_name: 'api-gateway'
    static_configs:
      - targets: ['localhost:9099']
```

## Project Structure

```text
cmd/
  gateway/          Gateway entry: load config, wire middleware, start servers
  mock_backend/     Mock backend for local verification
internal/
  config/           Configuration structs
  router/           Path-prefix route matching
  proxy/            Reverse proxy builder
  middleware/       Rate-limit and metrics middleware
  limiter/          Token-bucket limiter
  metrics/          Prometheus metric definitions
  server/           HTTP server startup
configs/            YAML configuration
DESIGN.md           Architecture design document
prometheus.yml      Example Prometheus scrape config
```

## Development

```bash
make lint      # run golangci-lint
go vet ./...   # static checks
```

## Notes

> [!NOTE]
> The rate limiter keeps state in memory per instance, so multiple gateway instances count independently. Route matching is a linear scan and suits small to medium route tables. See [DESIGN.md](DESIGN.md) for the full architecture notes.

## License

Licensed under the [MIT License](LICENSE).
