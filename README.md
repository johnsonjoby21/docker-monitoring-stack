# Docker Monitoring Stack: Prometheus, Grafana and Alerts

A small monitoring setup that runs with one command. A demo Flask app exposes metrics, Prometheus collects them, Grafana shows them on a ready-made dashboard, and alert rules warn when something goes wrong.

## Architecture

```mermaid
flowchart LR
    T[Traffic script] --> A[Demo Flask app :5000]
    A -- /metrics --> P[Prometheus :9090]
    N[Node Exporter :9100] -- server metrics --> P
    P --> G[Grafana :3000]
    P --> R[Alert rules]
```

| Component | Role |
|---|---|
| Demo Flask app | Has `/`, `/slow` and `/error` endpoints and exposes request count and latency at `/metrics` |
| Node Exporter | Exposes CPU and memory metrics of the host |
| Prometheus | Scrapes metrics every 5 seconds and evaluates alert rules |
| Grafana | Dashboard and data source are set up automatically at startup |

## Run it

Requires Docker and Docker Compose.

```bash
git clone https://github.com/johnsonjoby21/docker-monitoring-stack.git
cd docker-monitoring-stack
docker compose up -d --build
```

Open:

| Service | URL | Login |
|---|---|---|
| Demo app | http://localhost:5000 | none |
| Prometheus | http://localhost:9090 | none |
| Grafana | http://localhost:3000 | admin / admin |

Generate traffic so the graphs fill up (Ctrl+C to stop):

```bash
bash scripts/generate_traffic.sh
```

In Grafana, open **Dashboards** and then **Demo App and Server Monitoring**.

## Alert rules

Defined in `prometheus/alerts.yml` and visible at http://localhost:9090/alerts.

| Alert | Fires when |
|---|---|
| AppDown | The demo app cannot be scraped for 30 seconds |
| HighErrorRate | More than 5% of requests return 5xx for 1 minute |
| HighLatency | p95 latency is above 1 second for 1 minute |

**Try it:** run `docker compose stop app`, wait about 30 seconds and watch `AppDown` change to firing in Prometheus. Run `docker compose start app` to recover.

## Screenshots

Add your own screenshots to the `screenshots/` folder and link them here:

```
![Grafana dashboard](screenshots/grafana-dashboard.png)
![Prometheus alerts](screenshots/prometheus-alerts.png)
```

## Stop and clean up

```bash
docker compose down
```

## Project structure

```
.
├── docker-compose.yml
├── app/                       # Flask demo app and Dockerfile
├── prometheus/                # prometheus.yml and alerts.yml
├── grafana/
│   ├── provisioning/          # Auto-configured data source and dashboard provider
│   └── dashboards/            # Dashboard JSON
└── scripts/generate_traffic.sh
```

## Notes

- Grafana uses the default `admin / admin` login. This is for local learning only, so change it for any real use.
- On Docker Desktop for Windows or Mac, Node Exporter shows metrics of the Docker virtual machine, not your whole computer.

## Tech stack

Docker, Docker Compose, Prometheus, Grafana, Node Exporter, Python, Flask, PromQL

## Author

Johnson Joby, [LinkedIn](https://linkedin.com/in/johnsonjoby), [Portfolio](https://johnsonjoby21.github.io/)
