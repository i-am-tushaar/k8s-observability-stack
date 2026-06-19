# Kubernetes Observability Stack

A complete logging and monitoring platform built on Kubernetes — combining **Loki** (logs), **Prometheus** (metrics), **Grafana** (visualization), and a custom **Python metrics exporter** that converts application logs into Prometheus metrics in real time.

This project demonstrates a production-style observability pipeline running entirely on a local Kubernetes cluster (Docker Desktop), provisioned with Helm and Kubernetes manifests.

---

## Architecture

```
                     ┌─────────────────┐
                     │   Log Generator   │
                     │   (flog, JSON)     │
                     └────────┬─────────┘
                              │ writes to
                              ▼
                     ┌─────────────────┐
                     │  Shared Volume    │
                     │  (PVC)            │
                     └───┬─────────┬────┘
                         │         │
              tails logs │         │ tails logs
                         ▼         ▼
              ┌──────────────┐  ┌─────────────────────┐
              │   Promtail    │  │  Metrics Exporter     │
              │  (ships logs) │  │  (prometheus_client)  │
              └──────┬───────┘  └──────────┬───────────┘
                     │                      │
                     ▼                      ▼ /metrics
              ┌─────────────┐      ┌──────────────────┐
              │     Loki     │      │    Prometheus      │
              │ (log store)  │      │  (metrics store)   │
              └──────┬──────┘      └─────────┬──────────┘
                     │                        │
                     └───────────┬────────────┘
                                 ▼
                          ┌─────────────┐
                          │   Grafana    │
                          │ (dashboards) │
                          └─────────────┘
```

**Flow:** A log generator continuously writes synthetic HTTP access logs to a shared volume. Promtail tails the file and ships logs to Loki. In parallel, a custom Python exporter tails the same file, parses each line, and exposes Prometheus-compatible metrics (`http_requests_total`, `http_request_duration_seconds`, etc.) on port `8082`. Prometheus scrapes these metrics via a `ServiceMonitor`, and Grafana visualizes both logs (via Loki) and metrics (via Prometheus) in unified dashboards.

---

## Stack

| Component | Role | Version |
|---|---|---|
| **Loki** | Log aggregation & storage | 6.29.0 |
| **Promtail** | Log shipping agent | 3.4.3 |
| **kube-prometheus-stack** | Prometheus + Alertmanager + Operator | 70.7.0 |
| **Grafana** | Dashboards & visualization | bundled |
| **Custom Metrics Exporter** | Python app exposing Prometheus metrics from logs | — |
| **flog** | Synthetic log generator | 0.4.3 |

---

## Prerequisites

- Kubernetes cluster (tested on Docker Desktop, Windows)
- `kubectl` configured against the cluster
- `helm` v3+
- `helm repo add grafana https://grafana.github.io/helm-charts`
- `helm repo add prometheus-community https://prometheus-community.github.io/helm-charts`

---

## Installation

### 1. Install Loki

```bash
helm install loki grafana/loki --namespace monitoring --create-namespace --version 6.29.0 --values loki/loki-values.yaml
```

### 2. Install kube-prometheus-stack (Prometheus + Grafana)

```bash
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace --version 70.7.0 --values prometheus/prometheus-values.yaml
```

### 3. Deploy the logging & metrics pipeline

```bash
kubectl apply -f manifests/monitoring-stack.yaml
```

This deploys:
- A `PersistentVolumeClaim` for shared log storage
- The `log-generator` deployment (flog)
- The `promtail` deployment + ConfigMap
- The `metrics-exporter` deployment, service, and `ServiceMonitor`

---

## Verifying the Stack

**Check all pods are running:**
```bash
kubectl get pods -n monitoring
```

**Loki — confirm it's receiving logs:**
```bash
kubectl port-forward -n monitoring svc/loki-gateway 3100:80
curl http://localhost:3100/loki/api/v1/labels
```

**Prometheus — confirm targets are healthy:**
```bash
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
```
Visit `http://localhost:9090/targets` and confirm `metrics-exporter` is `UP`.

**Grafana — view dashboards:**
```bash
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
```
Visit `http://localhost:3000`

Get the admin password:
```bash
kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

---

## Custom Metrics Exporter

The `metrics-exporter` is a small Python service (`log_to_metrics.py`) that:

1. Tails a shared JSON log file written by the log generator
2. Parses each line for `method`, `status`, and `bytes`
3. Updates Prometheus metrics using the `prometheus_client` library:
   - `http_requests_total{method, status, path}`
   - `http_request_duration_seconds{method, path}`
   - `http_response_size_bytes{method, path}`
   - `http_status_codes{status}`
4. Exposes them on `:8082/metrics` for Prometheus to scrape

This pattern — **deriving metrics from unstructured logs** — mirrors real-world scenarios where teams need numeric observability from systems that only emit text logs.

---

## Key Engineering Challenges Solved

- **CRD version conflicts** during `kube-prometheus-stack` upgrades, resolved via clean reinstall and version pinning
- **ServiceMonitor scrape timeouts**, tuned `interval`/`scrapeTimeout` to match exporter response behavior
- **Windows/Docker Desktop port-forwarding quirks**, including stale `kubectl exec` sessions and API server timeouts, resolved via Docker Desktop restarts and direct pod-level forwarding
- **kubectl context conflicts** between local Docker Desktop and AWS EKS clusters

---

## Repository Structure

```
.
├── loki/
│   └── loki-values.yaml
├── prometheus/
│   └── prometheus-values.yaml
├── manifests/
│   └── monitoring-stack.yaml
└── README.md
```

---

## Author

**Tushar** ([@i-am-tushaar](https://github.com/i-am-tushaar))
