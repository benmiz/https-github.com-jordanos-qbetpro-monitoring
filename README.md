# Qbetpro Monitoring Stack

A Prometheus-based monitoring setup for Qbetpro, tracking system metrics, Django application performance, Celery tasks, and containerized services.

## Features

- Prometheus: Core metrics collection
- Node Exporter: Host system metrics
- cAdvisor: Container performance monitoring
- Celery Flower: Background task queue monitoring
- Django Metrics: Monitors multiple API instances
- StatsD Exporter: Custom application metrics
- Nginx Exporter: Web server metrics

## Setup

### Prerequisites
- Docker & Docker Compose

### Running the Stack

```bash
git clone <repository-url>
cd monitoring
docker compose up -d
```
| Service            | URL / Port                                               |
| ------------------ | -------------------------------------------------------- |
| Prometheus         | [http://localhost:9090](http://localhost:9090)           |
| Django API Metrics | [http://localhost:8001-8008](http://localhost:8001-8008) |
| Node Exporter      | [http://localhost:9100](http://localhost:9100)           |
| cAdvisor           | [http://localhost:8098](http://localhost:8098)           |
| Celery Flower      | [http://localhost:5555](http://localhost:5555)           |
| StatsD Exporter    | [http://localhost:9102](http://localhost:9102)           |
| Nginx Exporter     | [http://localhost:9113](http://localhost:9113)           |


## Scrape Configuration
### Prometheus scrapes metrics from:
- Prometheus itself
- Node Exporter
- cAdvisor
- Celery Flower
- Django API instances (8 replicas)
- StatsD Exporter
- Nginx Prometheus Exporter

Scrape interval: 15 seconds

## License
MIT License
