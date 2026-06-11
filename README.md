# Solace Cloud Observability Stack

Local Prometheus + Grafana stack that receives metrics from **Solace Cloud Insights** via OpenTelemetry.

## Architecture

```
Solace Cloud Insights
      │  OTLP/HTTP
      ▼
   ngrok tunnel
      │
      ▼
OTel Collector :4318   ──scrape──▶  Prometheus :9090  ──query──▶  Grafana :3000
```

## Prerequisites

- Docker + Docker Compose
- A way to expose the local OTel Collector to the public internet (required for Solace Cloud to reach it). [ngrok](https://ngrok.com/download) is the easiest option — alternatives include Cloudflare Tunnel or any reverse proxy with a public IP.

### Install ngrok (optional)

**macOS (Homebrew)**
```bash
brew install ngrok/ngrok/ngrok
```

**Linux**
```bash
# Download and install (x86_64)
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc \
  | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null \
  && echo "deb https://ngrok-agent.s3.amazonaws.com buster main" \
  | sudo tee /etc/apt/sources.list.d/ngrok.list \
  && sudo apt update \
  && sudo apt install ngrok

# Or via snap
sudo snap install ngrok
```

**Authenticate** (required once, free account):
```bash
ngrok config add-authtoken <YOUR_AUTHTOKEN>
```

Get your authtoken at [dashboard.ngrok.com/get-started/your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken).

## Quick Start

### 1. Start the stack

```bash
docker compose up -d
```

Verify all three containers are healthy:

```bash
docker compose ps
```

### 2. Expose the OTel Collector via ngrok

```bash
ngrok http 4318
```

Copy the `Forwarding` HTTPS URL, e.g.:
```
https://abc123.ngrok-free.app
```

### 3. Configure Solace Cloud Insights Forwarding

1. Log into **Solace Cloud Console** → your service → **Insights**
2. Go to **Metrics Forwarding** (or **Telemetry Profiles** depending on your plan)
3. Add a new forwarding rule:
   - **Protocol**: OpenTelemetry / OTLP HTTP
   - **Endpoint URL**: `https://abc123.ngrok-free.app/v1/metrics`
   - **Headers**: none required (add `Authorization: Bearer <token>` if you harden the collector later)
4. Enable and save

### 4. Open Grafana

```
http://localhost:3000
```

Login: `admin` / `admin`

The **Solace Cloud Overview** dashboard is pre-provisioned under the **Solace** folder.

## Verify Data is Flowing

Check the OTel Collector received data:

```bash
docker compose logs -f otelcol
```

Check Prometheus scraped the metrics:

```
http://localhost:9090/targets
```

Query a metric directly:

```
http://localhost:9090/graph?g0.expr=solace_client_rx_msgs_total
```


## Ports

| Port | Service |
|---|---|
| 3000 | Grafana UI |
| 9090 | Prometheus UI |
| 4317 | OTel Collector — OTLP gRPC |
| 4318 | OTel Collector — OTLP HTTP (expose this via ngrok) |
| 8888 | OTel Collector self-metrics |
| 8889 | OTel Collector Prometheus exporter (scraped by Prometheus) |

## Stop

```bash
docker compose down
# add -v to also remove stored data volumes
```
