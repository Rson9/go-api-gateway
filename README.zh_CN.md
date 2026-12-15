# Go API Gateway

> 使用 Go 实现的轻量级、可扩展 HTTP API 网关，支持反向代理、路径前缀路由、令牌桶限流和 Prometheus 监控。

[![Go](https://img.shields.io/badge/Go-1.24.5-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=flat-square&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Viper](https://img.shields.io/badge/Config-Viper-00ADD8?style=flat-square)](https://github.com/spf13/viper)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/go-api-gateway?style=flat-square&logo=github)](https://github.com/Rson9/go-api-gateway/commits/main)
[![Stars](https://img.shields.io/github/stars/Rson9/go-api-gateway?style=flat-square&logo=github)](https://github.com/Rson9/go-api-gateway/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/go-api-gateway?style=flat-square&logo=github)](https://github.com/Rson9/go-api-gateway/forks)

**简体中文** | [English](README.md)

## 概述

`go-api-gateway` 通过 YAML 配置将请求按路径前缀反向代理到不同后端服务。路由在启动时按路径长度降序排序，更具体的规则优先匹配；内置令牌桶限流中间件和独立的指标管理端口。

## 功能特性

- **反向代理**：基于 `net/http/httputil.ReverseProxy` 转发请求。
- **动态路由**：支持基于路径前缀的路由规则，最长路径优先匹配。
- **请求限流**：基于令牌桶算法的全局限流，可配置速率与突发容量。
- **Prometheus 指标**：暴露请求量、延迟分布和并发请求数。
- **管理端口隔离**：`/metrics` 运行在独立端口，与业务流量分离。
- **配置驱动**：通过 `configs/config.yaml` 管理端口、路由、限流和监控配置。

## 技术栈

- Go 1.24.5
- 标准库 `net/http`、`net/http/httputil`
- [Viper](https://github.com/spf13/viper) 配置加载
- [Prometheus client_golang](https://github.com/prometheus/client_golang)
- `golangci-lint` 静态检查

## 环境要求

- Go 1.24.5 或更高版本
- `golangci-lint`（仅开发检查时需要）

## 快速开始

### 1. 启动模拟后端服务

```bash
go run ./cmd/mock_backend/main.go 9091 service_a
go run ./cmd/mock_backend/main.go 9092 service_b
go run ./cmd/mock_backend/main.go 9093 service_a_users
```

### 2. 启动 API 网关

```bash
go run ./cmd/gateway/main.go
```

网关默认监听 `:8080`，指标管理端口默认监听 `:9099`。

### 3. 发送请求

```bash
# 命中 service_a 路由
curl http://127.0.0.1:8080/service/a/anything

# 命中更具体的 service_a_users 路由
curl http://127.0.0.1:8080/service/a/users/1

# 查看 Prometheus 指标
curl http://127.0.0.1:9099/metrics
```

## 配置

配置文件位于 `configs/config.yaml`（相对于启动目录）：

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
  rate: 10      # 每秒生成的令牌数 (RPS)
  burst: 20     # 令牌桶容量

management:
  port: "9099"
```

| 字段 | 说明 |
| --- | --- |
| `server.port` | 网关业务监听端口 |
| `routes[].name` | 路由名称，用于指标 `route` 标签 |
| `routes[].path` | 匹配的路径前缀 |
| `routes[].target` | 后端服务地址 |
| `rate_limiter.enabled` | 是否启用限流中间件 |
| `rate_limiter.rate` | 每秒生成令牌数 |
| `rate_limiter.burst` | 令牌桶容量，即允许的瞬时并发 |
| `management.port` | Prometheus 指标管理端口 |

## 监控

管理端口暴露以下指标：

| 指标 | 类型 | 标签 | 说明 |
| --- | --- | --- | --- |
| `http_requests_total` | Counter | `route`, `method`, `code` | 请求总量 |
| `http_request_duration_seconds` | Histogram | `route`, `method` | 请求延迟分布 |
| `http_requests_in_flight` | Gauge | — | 当前并发请求数 |

`prometheus.yml` 中可使用如下抓取配置：

```yaml
scrape_configs:
  - job_name: 'api-gateway'
    static_configs:
      - targets: ['localhost:9099']
```

## 项目结构

```text
cmd/
  gateway/          网关入口：加载配置、组装中间件、启动服务
  mock_backend/     模拟后端服务，用于本地验证
internal/
  config/           配置结构定义
  router/           路径前缀路由与匹配
  proxy/            反向代理构建
  middleware/       限流与指标中间件
  limiter/          令牌桶限流器
  metrics/          Prometheus 指标定义
  server/           HTTP 服务启动
configs/            YAML 配置
DESIGN.md           架构设计文档
prometheus.yml      Prometheus 抓取配置示例
```

## 开发

```bash
make lint      # 运行 golangci-lint
go vet ./...   # 静态检查
```

## 说明

> [!NOTE]
> 当前限流器状态保存在单实例内存中，多实例部署时各实例独立计数；路由匹配为线性扫描，适合中小规模路由表。更完整的架构说明见 [DESIGN.md](DESIGN.md)。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
