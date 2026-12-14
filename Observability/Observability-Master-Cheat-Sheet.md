# 🔭 Observability Master Cheat Sheet

> Beginner-friendly notes covering metrics, logs and traces, with Prometheus, Grafana, Loki, Promtail, OpenTelemetry and alerting, all run with Docker Compose.
> Companion file: `Observability-Commands-Table.md` (quick lookup tables).

---

## 📑 Table of Contents

1. [Observability basics](#-1-observability-basics)
2. [The big picture (architecture)](#-2-the-big-picture-architecture)
3. [Prometheus (metrics)](#-3-prometheus-metrics)
4. [PromQL word by word](#-4-promql-word-by-word)
5. [Node Exporter and cAdvisor](#-5-node-exporter-and-cadvisor)
6. [Grafana (dashboards)](#-6-grafana-dashboards)
7. [Loki and Promtail (logs)](#-7-loki-and-promtail-logs)
8. [LogQL word by word](#-8-logql-word-by-word)
9. [OpenTelemetry (traces and more)](#-9-opentelemetry-traces-and-more)
10. [Alerting](#-10-alerting)
11. [Full stack with Docker Compose](#-11-full-stack-with-docker-compose)
12. [Troubleshooting playbook](#-12-troubleshooting-playbook)
13. [Production checklist](#-13-production-checklist)
14. [Key takeaways](#-14-key-takeaways)

---

## 📘 1. Observability basics

### Monitoring vs observability

| Term | Question it answers | Typical tool | Example |
|---|---|---|---|
| Monitoring | "Is something wrong **right now**?" | Alerts, thresholds | "CPU is above 80%" |
| Observability | "**Why** is it wrong, and where?" | Explore, query, correlate data | "CPU spiked because one endpoint started a slow database query" |

Think of monitoring as the **smoke alarm** and observability as the **security camera footage** you review to find out what happened.

### The three pillars

| Pillar | What it is | Answers | Tools in this course | Other tools |
|---|---|---|---|---|
| 📊 Metrics | Numbers measured over time | **What** is broken? | Prometheus | Datadog, CloudWatch |
| 📜 Logs | Timestamped text events | **Why** did it break? | Loki + Promtail | ELK, Fluentd |
| 🧵 Traces | The journey of one request across services | **Where** did it break? | OpenTelemetry (+ Tempo/Jaeger) | Zipkin |

**Worked example of all three together:**

1. Metric: error rate on `/api/users` jumps to 20% (**what**).
2. Trace: the payment service call takes 12 seconds (**where**).
3. Log: a stack trace says "database connection timeout" (**why**).

One pillar alone gives only part of the story. Together they let you go from alert to root cause quickly.

### Vocabulary starter pack

| Word | Plain meaning |
|---|---|
| Telemetry | All data a system emits about itself (metrics, logs, traces) |
| Scrape | Prometheus visiting an endpoint to collect its metrics |
| Target | An endpoint that gets scraped |
| Exporter | A helper program that translates a system's stats into Prometheus format |
| Time series | One metric name plus one set of labels, recorded over time |
| Label | A key=value tag on a metric or log stream |
| Datasource | A backend that Grafana reads from (Prometheus, Loki...) |
| Span | One step inside a trace |
| Cardinality | How many unique label combinations exist (too many hurts performance) |

---

## 🏗️ 2. The big picture (architecture)

```
METRICS
[Your App] ---------> [Prometheus] ---------> [Grafana dashboards]
[Host] -> [Node Exporter] -> [Prometheus]
[Docker] -> [cAdvisor] ----> [Prometheus]
                              [Prometheus] --> [Alert rules] --> notifications

LOGS
[Docker containers] -> [Promtail] -> [Loki] -> [Grafana Explore]

TRACES
[App / curl (OTLP)] -> [OTEL Collector] -> [debug output | Tempo/Jaeger] -> [Grafana]
```

### Services and ports

| Service | Port | Job in one line |
|---|---|---|
| Prometheus | 9090 | Stores and queries metrics |
| Node Exporter | 9100 | Exposes host (server) metrics |
| cAdvisor | 8080 | Exposes per-container metrics |
| Grafana | 3000 | Dashboards, Explore, alerting |
| Loki | 3100 | Stores logs |
| Promtail | 9080 | Ships container logs to Loki |
| OTEL Collector | 4317 (gRPC), 4318 (HTTP), 8889 (Prometheus exporter) | Receives and forwards telemetry |
| Notes app | 8000 | Sample application |

> 💡 Containers on the same Docker network talk to each other by **service/container name** (for example `http://prometheus:9090`), **not** `localhost`. Inside a container, `localhost` means the container itself.

---

## 📊 3. Prometheus (metrics)

### How it works

- **Pull model**: Prometheus goes out and *pulls* (scrapes) metrics from targets on a schedule, usually every 15 seconds. Targets do not push.
- It stores data in a local **TSDB** (time-series database).
- The `up` metric is created automatically for every target: `1` = scrape worked, `0` = target unreachable.

### Metric types

| Type | Behavior | Real-world example | Typical example metric |
|---|---|---|---|
| Counter | Only goes **up** (resets on restart) | Odometer of a car, total requests served | `prometheus_http_requests_total` |
| Gauge | Goes **up and down** | Speedometer, current memory use | `process_resident_memory_bytes` |
| Histogram | Counts values into buckets | "How many requests took under 100ms, 500ms, 1s?" | `*_bucket` series |
| Summary | Like histogram, percentiles computed by the app | Pre-calculated 99th percentile | `quantile="0.99"` series |

**Counter vs gauge, one sentence:** a counter is a running total you read as a *rate*; a gauge is a *current reading* you read as is.

### Labels and time series

```
http_requests_total{method="GET", status="200"}
^ metric name        ^ labels (key="value")
```

Each unique combination of name + labels is its own **time series**. `{method="GET"}` and `{method="POST"}` are two different series.

### `prometheus.yml` explained

```yaml
global:
  scrape_interval: 15s        # how often to scrape every target
  evaluation_interval: 15s    # how often to evaluate alert/recording rules

rule_files:
  - /etc/prometheus/alert-rules.yml   # file with alert rules (path INSIDE the container)

scrape_configs:
  - job_name: "prometheus"            # label job="prometheus" added to all its series
    static_configs:
      - targets: ["localhost:9090"]   # Prometheus scraping itself

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]   # service name + port

  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]

  - job_name: "otel-collector"
    static_configs:
      - targets: ["otel-collector:8889"]
```

| Key | Meaning |
|---|---|
| `global` | Defaults for every job |
| `scrape_interval` | Time between scrapes |
| `evaluation_interval` | Time between rule evaluations |
| `rule_files` | List of rule file paths to load |
| `scrape_configs` | List of jobs (groups of targets) |
| `job_name` | Name stored in the `job` label |
| `static_configs.targets` | Fixed list of `host:port` to scrape |

### Prometheus in Docker

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"                                     # host:container
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml # config from host
      - prometheus_data:/prometheus                     # named volume keeps data
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped

volumes:
  prometheus_data:
```

| Line | Meaning |
|---|---|
| `image` | Which image to run |
| `ports "9090:9090"` | Open host port 9090 and send it to container port 9090 |
| `volumes` (bind mount) | Share a host file into the container |
| `prometheus_data:/prometheus` | Named volume: data survives container re-creation |
| `command` | Arguments passed to the Prometheus program |
| `restart: unless-stopped` | Come back after a crash or Docker restart |

### Retention and storage

```yaml
command:
  - '--config.file=/etc/prometheus/prometheus.yml'
  - '--storage.tsdb.retention.time=30d'   # keep 30 days (default is 15d)
  - '--storage.tsdb.retention.size=1GB'   # or cap disk usage
```

- When retention is exceeded, the **oldest data is deleted** first.
- A **volume** matters because without it all history disappears when the container is removed.
- Check size: `docker exec prometheus du -sh /prometheus`. See the UI page **Status > TSDB Status**.

### Reloading config

- Restart: `docker compose restart prometheus`
- Or, if started with `--web.enable-lifecycle`: `curl -X POST http://localhost:9090/-/reload`

### Useful UI pages

| Page | Shows |
|---|---|
| `/graph` | Run PromQL queries |
| Status > Targets | Which targets are UP or DOWN |
| Status > Rules | Loaded alert rules |
| Alerts | Alert states (inactive, pending, firing) |
| Status > TSDB Status | Storage statistics |

---

## 🧮 4. PromQL word by word

PromQL (Prometheus Query Language) is how you ask questions about metrics.

### 4.1 Selectors and vectors

| Word | Meaning |
|---|---|
| Instant vector | Current value of each matching series |
| Range vector | Values over a window, written with `[5m]` |
| Scalar | A single plain number |

```promql
up                                   # instant vector: 1 or 0 per target
prometheus_http_requests_total[5m]   # range vector: last 5 minutes of samples
```

### 4.2 Label matchers

| Operator | Meaning | Example |
|---|---|---|
| `=` | equals | `{code="200"}` |
| `!=` | not equals | `{code!="200"}` |
| `=~` | matches regex | `{id=~".*docker.*scope"}` |
| `!~` | does not match regex | `{mode!~"idle\|iowait"}` |

### 4.3 Functions and operators

| Piece | Meaning |
|---|---|
| `rate(x[5m])` | Per-second average increase of a **counter** over 5 minutes |
| `sum(x)` | Add all series together |
| `sum by (label) (x)` | Add, but keep one result per label value |
| `avg(x)` | Average across series |
| `count(x)` | How many series |
| `topk(5, x)` | The 5 biggest series |
| `absent(x)` | Returns 1 if the series does not exist at all |
| `/ 1024 / 1024` | Convert bytes to megabytes |

### 4.4 Walk-through of common queries

**Rate of requests**

```promql
rate(prometheus_http_requests_total[5m])
```

- `prometheus_http_requests_total`: a counter of requests.
- `[5m]`: use the last 5 minutes of samples.
- `rate(...)`: convert the ever-growing total into requests per second.

**Total rate across everything**

```promql
sum(rate(prometheus_http_requests_total[5m]))
```

Order matters: **rate first, then sum**. Never `rate(sum(...))`.

**Non-200 requests per second (practice exercise answer)**

```promql
sum(rate(prometheus_http_requests_total{code!="200"}[5m]))
```

**Memory in MB**

```promql
process_resident_memory_bytes / 1024 / 1024
```

**Count all metrics Prometheus knows**

```promql
count({__name__=~".+"})
```

`__name__` is the hidden label that holds the metric name; `=~".+"` matches any non-empty name.

### 4.5 Host (Node Exporter) queries

```promql
# CPU usage % (100 minus idle percentage)
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage %
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Disk usage % for root filesystem
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# Network received bytes per second
rate(node_network_receive_bytes_total[5m])
```

Reading the CPU query from the inside out: take the idle-time rate per core, average the cores, multiply by 100 to get "% idle", then subtract from 100 to get "% busy".

### 4.6 Container (cAdvisor) queries

```promql
# CPU per container, as a percentage of one core
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100

# Memory per container
container_memory_usage_bytes{name!=""}

# Top 3 memory users
topk(3, container_memory_usage_bytes{name!=""})
```

> ⚠️ On some newer Docker/cAdvisor setups the `name` label **does not exist**, so these return "Empty query result". Fix: remove the filter, look at the real labels, then filter on what exists, usually `id`:
>
> ```promql
> rate(container_cpu_usage_seconds_total{id=~".*docker.*scope"}[5m]) * 100
> topk(3, container_memory_usage_bytes{id=~".*docker.*scope"})
> ```

### 4.7 Golden rules

- `rate()` only makes sense on **counters** (names usually end in `_total`). On a gauge the result is meaningless.
- `rate()` before `sum()`.
- Empty result? Remove filters and read the raw labels.
- Test every Grafana panel query in the Prometheus UI first.

---

## 🖥️ 5. Node Exporter and cAdvisor

| | Node Exporter | cAdvisor |
|---|---|---|
| Monitors | The **host machine** (CPU, RAM, disk, network) | **Docker containers** (per-container usage) |
| Metric prefix | `node_` | `container_` |
| Port | 9100 | 8080 |
| Use it when | "Is my server healthy?" | "Which container is eating resources?" |

You usually run **both**: the host view and the container view complement each other.

### Node Exporter service

```yaml
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro     # kernel and process info
      - /sys:/host/sys:ro       # hardware and driver info
      - /:/rootfs:ro            # filesystem usage
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped
```

- `:ro` = read-only. The exporter only reads.
- `$$` in Compose is a literal `$` (single `$` is variable syntax).
- Check it: `curl http://localhost:9100/metrics | head -20`

### cAdvisor service

```yaml
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro   # discover containers
      - /sys:/sys:ro                                   # cgroup stats
      - /var/lib/docker/:/var/lib/docker:ro            # container filesystem info
    restart: unless-stopped
```

### Useful `node_` metrics

| Metric | Type | Meaning |
|---|---|---|
| `node_cpu_seconds_total{mode="idle"}` | counter | Seconds each core spent idle |
| `node_memory_MemTotal_bytes` | gauge | Total RAM |
| `node_memory_MemAvailable_bytes` | gauge | RAM available to programs |
| `node_filesystem_size_bytes` | gauge | Disk size |
| `node_filesystem_avail_bytes` | gauge | Disk space free |
| `node_network_receive_bytes_total` | counter | Bytes received |

---

## 📈 6. Grafana (dashboards)

Grafana is the **visualization layer**. It does not store metrics; it reads them from datasources.

### Service

```yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123   # learning only! use secrets in real life
    restart: unless-stopped
```

### Adding a datasource by hand

1. Connections > Data sources > Add data source > Prometheus
2. URL: `http://prometheus:9090` (container name, **not** localhost)
3. Save & test: you should see "Successfully queried the Prometheus API".

### Provisioning datasources with YAML

File: `grafana/provisioning/datasources/datasources.yml`

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy          # Grafana server makes the requests
    url: http://prometheus:9090
    isDefault: true
    editable: false        # cannot be changed in the UI

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    editable: false
```

**Why provisioning beats clicking:** it is repeatable, version-controlled in Git, and a fresh Grafana comes up fully configured without manual steps.

### Panel recipes

| Panel | Visualization | Query |
|---|---|---|
| CPU % | Gauge | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Memory % | Gauge | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100` |
| Disk % | Stat | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100` |
| Container CPU | Time series | `rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100` |
| Container memory MB | Bar chart | `container_memory_usage_bytes{name!=""} / 1024 / 1024` |
| Targets up | Stat | `sum(up) / count(up)` |

Tips:

- Legend `{{name}}` prints the label value for each line.
- Thresholds example: green below 60, yellow below 80, red from 80.
- Set the unit (Percent 0-100, Bytes, Seconds) so numbers display nicely.
- A log query in a panel needs the panel's data source set to **Loki**; a LogQL query sent to Prometheus gives a parse error.

### Community dashboards

Dashboards > New > Import > enter ID.

| ID | Dashboard |
|---|---|
| 1860 | Node Exporter Full (host metrics) |
| 193 | Docker monitoring via cAdvisor |

Community dashboards can be outdated: check the last update date and which datasource they expect.

### Dashboard as code

Export JSON from Share > Export and store it in Git.

---

## 📜 7. Loki and Promtail (logs)

### Pipeline

```
[Docker containers] -> JSON log files in /var/lib/docker/containers/
        -> [Promtail] reads files, adds labels, pushes
        -> [Loki] stores logs, indexes ONLY labels
        -> [Grafana] queries with LogQL
```

### Why Loki indexes only labels

| | Loki | ELK (Elasticsearch) |
|---|---|---|
| Indexes | Labels only | Full text of every log line |
| Cost and complexity | Low | Higher (more RAM, disk, tuning) |
| Search power | Filter by label, then scan text (slower on huge ranges) | Very fast full-text search and analytics |
| Best for | Container logs next to Prometheus and Grafana | Heavy text search and analytics |

**Trade-off:** cheap and simple storage, but text searches scan the matching streams instead of using an index. Think "Prometheus, but for logs".

### Label discipline

- Good labels (low cardinality): `job`, `container_name`, `service_name`.
- Bad labels (huge cardinality): user ID, request ID. They create millions of streams and ruin performance.

### `loki-config.yml` explained

```yaml
auth_enabled: false            # single tenant, no auth

server:
  http_listen_port: 3100

common:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory          # no external key-value store needed
  replication_factor: 1        # one copy only (fine for learning)
  path_prefix: /loki           # base data directory

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb              # index type
      object_store: filesystem # chunks stored on local disk
      schema: v13
      index:
        prefix: index_
        period: 24h            # one index per day

storage_config:
  filesystem:
    directory: /loki/chunks
```

Loki service:

```yaml
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/loki-config.yml
      - loki_data:/loki
    command: -config.file=/etc/loki/loki-config.yml
    restart: unless-stopped
```

Health check: `curl http://localhost:3100/ready` should print `ready`. Right after start you may see "Ingester not ready"; wait about 15 seconds.

Retention note: deleting old logs usually also needs the **compactor** enabled, so verify retention really works before relying on it.

### `promtail-config.yml` explained

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml        # bookmark: how far each file was read

clients:
  - url: http://loki:3100/loki/api/v1/push   # where to send logs

scrape_configs:
  - job_name: docker
    static_configs:
      - targets:
          - localhost
        labels:
          job: docker                                  # label added to every line
          __path__: /var/lib/docker/containers/*/*-json.log   # files to read
    pipeline_stages:
      - docker: {}                                     # parse Docker JSON format
```

| Key | Meaning |
|---|---|
| `positions` | Prevents re-sending logs after restart (delete it and everything is re-read) |
| `clients.url` | Loki push endpoint |
| `__path__` | Glob pattern of files to tail |
| `pipeline_stages: docker` | Extracts timestamp, stream (stdout/stderr) and message |

Promtail service:

```yaml
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./promtail/promtail-config.yml:/etc/promtail/promtail-config.yml
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock
    command: -config.file=/etc/promtail/promtail-config.yml
    restart: unless-stopped
```

> ℹ️ This basic config only adds `job` and `filename` labels, so a `container_name` label needs Docker service discovery (`docker_sd_configs`) or you can filter by `filename=~".*<container-id>.*"`. Also note that Promtail is being superseded by Grafana Alloy in newer Grafana releases; the concepts (collect, label, push to Loki) stay the same.

Debug: `curl http://localhost:9080/targets` shows watched files; `docker logs promtail --tail 20`.

### Two ways logs reach Loki

| | Promtail route (Day 75) | OTEL route (reference stack) |
|---|---|---|
| How | Reads Docker log files on the host | App pushes logs via OTLP through the Collector |
| Loki endpoint | `/loki/api/v1/push` | `/otlp` |
| Labels | `job="docker"`, `filename` | `service_name`, `service_instance_id` |
| Covers | Every container | Only apps instrumented with OpenTelemetry |

So the **labels you query depend on how logs got in**. Always check what labels exist (see commands table).

---

## 🔎 8. LogQL word by word

LogQL = "PromQL for logs". Two parts: a **stream selector** `{...}` (fast, uses the index) and optional **filters** (scan the text).

### 8.1 Stream selector

```logql
{job="docker"}                 # all Docker logs
{container_name="prometheus"}  # one container (if that label exists)
{service_name=~".+"}           # any non-empty service_name
```

`{}` on its own is not allowed: Loki needs at least one matcher. Use `=~".+"` for "everything".

### 8.2 Line filters

| Operator | Meaning | Example |
|---|---|---|
| `\|=` | line contains | `{job="docker"} \|= "error"` |
| `!=` | line does not contain | `{job="docker"} != "health"` |
| `\|~` | line matches regex | `{job="docker"} \|~ "status=[45]\\d{2}"` |
| `!~` | line does not match regex | `{job="docker"} !~ "debug\|trace"` |

- Filters are **case sensitive**. For case-insensitive use `|~ "(?i)error"`.
- Chain them: `{job="docker"} |= "error" != "timeout"`.
- Filters search the **message text**, not metadata.

### 8.3 Turning logs into numbers (metric queries)

| Query | Meaning |
|---|---|
| `count_over_time({job="docker"}[5m])` | Number of lines in each 5-minute window |
| `rate({job="docker"}[5m])` | Lines per second |
| `sum by (container_name) (rate({job="docker"}[5m]))` | Lines per second, split by container |
| `topk(5, sum by (container_name) (rate({job="docker"}[5m])))` | The 5 chattiest containers |

### 8.4 Exercise answers

```logql
# Error logs of notes-app (set time range to last 1 hour)
{container_name="notes-app"} |~ "(?i)error"

# Error lines per minute
count_over_time({container_name="notes-app"} |~ "(?i)error" [1m])
```

### 8.5 Gotchas

- Empty result for `|= "error"` can simply mean the app logged no errors.
- Django does not log normal successful requests, so `|= "GET"` can be empty. Generate WARN logs on purpose: `curl localhost:8000/does-not-exist`.
- In Explore, graph vs lines: if you get lines instead of a graph, turn **Live** mode off and run again (Shift+Enter).
- Time range too short = "No data". Use Last 1 hour.

### 8.6 Correlating metrics and logs

In Grafana **Explore**, click the split button:

- Left: Prometheus `rate(container_cpu_usage_seconds_total{name="notes-app"}[5m])`
- Right: Loki `{container_name="notes-app"}`

Click a spike on the graph and both sides jump to the same time. This is the core of fast incident debugging: see the symptom, instantly read the logs from that exact moment.

---

## 🧵 9. OpenTelemetry (traces and more)

### What it is

- **OpenTelemetry (OTEL)**: a vendor-neutral, open standard for generating, collecting and exporting metrics, logs and traces.
- It is **not a backend**. It ships data to backends (Prometheus, Loki, Tempo, Jaeger, Datadog...).
- **OTLP** = OpenTelemetry Protocol, the wire format. gRPC on port **4317**, HTTP on port **4318**.

### Traces and spans

| Term | Meaning |
|---|---|
| Trace | The whole journey of one request (shares one trace ID) |
| Span | One step in that journey |
| Span fields | trace ID, span ID, parent span ID, name, start time, duration, attributes |
| Parent/child | A child span's `parentSpanId` points to the span that called it |

```
User request
 └─ API Gateway (span 1)
     └─ Auth Service (span 2)
         └─ Database query (span 3)
```

### The Collector: receivers, processors, exporters, pipelines

| Part | Role | Analogy |
|---|---|---|
| Receivers | Accept data in | Front door |
| Processors | Change data (batch, filter, sample) | Sorting room |
| Exporters | Send data out | Delivery trucks |
| Pipelines | Wire receivers to processors to exporters per signal | Routes |

### `otel-collector-config.yml` explained

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:                       # group data to reduce overhead

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"   # Prometheus scrapes this
  debug:
    verbosity: detailed        # print to the collector's console

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]       # production: Tempo or Jaeger
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]       # production: Loki
```

Defining a component under `receivers:` is not enough; it only runs if a pipeline under `service:` uses it.

Collector service:

```yaml
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest   # contrib has more components
    container_name: otel-collector
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
      - "8889:8889"   # Prometheus exporter
    volumes:
      - ./otel-collector/otel-collector-config.yml:/etc/otelcol-contrib/config.yaml
    restart: unless-stopped
```

### Send a test trace

```bash
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": { "attributes": [
        { "key": "service.name", "value": { "stringValue": "my-test-service" } } ] },
      "scopeSpans": [{ "spans": [{
        "traceId": "5b8efff798038103d269b633813fc60c",
        "spanId": "eee19b7ec3c1b174",
        "name": "test-span",
        "kind": 1,
        "startTimeUnixNano": "1544712660000000000",
        "endTimeUnixNano": "1544712661000000000"
      }]}]
    }]
  }'

docker logs otel-collector 2>&1 | grep -A 10 "test-span"
```

| Part | Meaning |
|---|---|
| `POST /v1/traces` | OTLP HTTP path for traces (`/v1/metrics`, `/v1/logs` for others) |
| `traceId` | 32 hex characters, identifies the whole trace |
| `spanId` | 16 hex characters, identifies this step |
| `parentSpanId` | Set on child spans |
| `kind` | 1 internal, 2 server, 3 client |
| `*UnixNano` | Timestamps in nanoseconds; duration = end minus start |

### Send a test metric and see it in Prometheus

```bash
curl -X POST http://localhost:4318/v1/metrics -H "Content-Type: application/json" -d '{
  "resourceMetrics": [{ "scopeMetrics": [{ "metrics": [{
    "name": "test_requests_total",
    "sum": { "dataPoints": [{ "asInt": "42",
      "startTimeUnixNano": "1544712660000000000",
      "timeUnixNano": "1544712661000000000" }],
      "aggregationTemporality": 2, "isMonotonic": true }
  }]}]}]
}'
```

Then in Prometheus: `test_requests_total` (wait 15 to 30 seconds for a scrape). Path taken: curl, OTLP receiver, Prometheus exporter, scraped by Prometheus.

### Reference stack difference

The full stack from the reference repo replaces `debug` with real storage: traces go to **Tempo** (`otlp_grpc/tempo`), logs go to **Loki** (`otlp_http/loki` at `/otlp`), and the collector exposes its own health metrics on port 8888. Tempo prints IDs in base64, which is the same ID in another form.

Collector self-metrics: counters like `otelcol_receiver_accepted_metric_points_total` (note the `_total`).

In real apps you use OTEL **SDKs** (Python, Go, Java) that build and send this data for you; the raw JSON is only for learning.

---

## 🚨 10. Alerting

### Prometheus alert rules

File `alert-rules.yml`:

```yaml
groups:
  - name: system-alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
          description: "CPU above 80% for 2 minutes. Current value: {{ $value }}%"

      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Scrape target is down"
          description: "{{ $labels.job }} target {{ $labels.instance }} is unreachable"
```

| Key | Meaning |
|---|---|
| `groups` / `name` | Rules are organized in named groups |
| `alert` | Name of the alert |
| `expr` | PromQL condition; when it returns results, the alert is active |
| `for` | The condition must hold this long before firing (avoids flapping on short spikes) |
| `labels` | Metadata for routing, such as `severity` |
| `annotations` | Human-readable text; `{{ $value }}` and `{{ $labels.x }}` are templates |

### The five example alerts

| Alert | Fires when | `for` | Severity |
|---|---|---|---|
| HighCPUUsage | CPU above 80% | 2m | warning |
| HighMemoryUsage | Memory above 85% | 2m | warning |
| ContainerDown | `absent(container_last_seen{name="notes-app"})` | 1m | critical |
| TargetDown | `up == 0` | 1m | critical |
| HighDiskUsage | Root disk above 90% | 5m | critical |

### Alert life cycle

```
inactive  -->  pending  -->  firing
(condition     (true, but     (true for the whole
 false)         waiting `for`)  `for` period)
```

### Load the rules

1. Add `rule_files:` to `prometheus.yml` (see section 3).
2. Mount the file: `- ./alert-rules.yml:/etc/prometheus/alert-rules.yml`
3. `docker compose up -d prometheus`
4. Check Status > Rules and Alerts.
5. Test: `docker compose stop notes-app`, wait 1 to 2 minutes, watch `TargetDown`; then `docker compose start notes-app`.

> Note: if the sample app has no `/metrics` endpoint, its target will be DOWN in this lab; that is expected.

### Prometheus alerts need Alertmanager to notify

Prometheus only **evaluates and displays** alerts. To deliver them to Slack, email or PagerDuty you add **Alertmanager** and an `alerting:` block in `prometheus.yml`:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
```

Without it, alerts show in the UI but nothing is sent.

### Grafana alerting

| Piece | Meaning |
|---|---|
| Contact point | Where notifications go (email, Slack webhook, PagerDuty...) |
| Alert rule | Query + condition + evaluation interval + pending period + labels |
| Notification policy | Routing tree: labels decide which contact point is used |

Steps used: create contact point "DevOps Team" (Alerting > Contact points); create rule "High Container Memory" with query `container_memory_usage_bytes{name="notes-app"} / 1024 / 1024`, condition IS ABOVE 100, evaluate every 1m with pending 2m, label `severity=warning`; set default policy to "DevOps Team" and add a nested policy matching `severity=critical`.

Email needs SMTP configured; if not, use Slack or a webhook.

### Prometheus alerts vs Grafana alerts

| | Prometheus rules | Grafana alerts |
|---|---|---|
| Defined in | YAML files in Git | UI (or provisioning) |
| Data sources | Prometheus only | Many (Prometheus, Loki, SQL...) |
| Notifications | Needs Alertmanager | Built in contact points |
| Good for | Infrastructure rules as code | Quick setup, mixed datasources, log-based alerts |

---

## 🐳 11. Full stack with Docker Compose

### Folder layout

```
observability-stack/
├── docker-compose.yml
├── prometheus.yml
├── alert-rules.yml
├── grafana/provisioning/
│   ├── datasources/datasources.yml
│   └── dashboards/dashboards.yml
├── loki/loki-config.yml
├── promtail/promtail-config.yml
└── otel-collector/otel-collector-config.yml
```

### Skeleton `docker-compose.yml`

```yaml
services:
  prometheus:     { image: prom/prometheus:latest }
  node-exporter:  { image: prom/node-exporter:latest }
  cadvisor:       { image: gcr.io/cadvisor/cadvisor:latest }
  grafana:        { image: grafana/grafana-enterprise:latest }
  loki:           { image: grafana/loki:latest }
  promtail:       { image: grafana/promtail:latest }
  otel-collector: { image: otel/opentelemetry-collector-contrib:latest }
  notes-app:      { image: trainwithshubham/notes-app:latest }

volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

(Shortened for reading; each service uses the full definition shown in earlier sections.)

### Daily commands

```bash
docker compose config --quiet   # validate YAML
docker compose up -d            # start everything
docker compose ps               # status
docker compose logs <service> --tail 50
docker compose restart grafana
docker compose down             # stop, keep data
docker compose down -v          # stop AND delete volumes (data loss!)
```

### Health checks

```bash
curl http://localhost:9090/-/healthy            # Prometheus
curl http://localhost:9100/metrics | head -5    # Node Exporter
curl http://localhost:3100/ready                # Loki
docker logs otel-collector 2>&1 | tail -5       # Collector
```

If a port is not published, test from inside the network:
`docker compose exec prometheus wget -qO- http://node-exporter:9100/metrics`

### The reference repo vs the hand-built stack

| Topic | Hand-built (days 73-76) | Reference repo |
|---|---|---|
| Scrape jobs | 5 | 8 (also scrapes Grafana, Loki, Tempo, collector internals) |
| Logs | Promtail | OTEL Collector pushes to Loki |
| Traces | debug output | Tempo storage |
| Datasources | 1 or 2 | 4 |
| Alertmanager | No | Yes |

Lesson: reference solutions can differ from the task text, so read the real config with `cat`.

### Unified dashboard idea ("Production Overview")

| Row | Panels |
|---|---|
| 1 System health | CPU gauge, memory gauge, disk gauge, targets up |
| 2 Containers | CPU time series, memory bar chart, container count |
| 3 Logs | Logs panel, error rate, log volume |
| 4 Services | Scrape duration, OTEL metrics received |

Set time range to Last 30 minutes and auto-refresh to 10s. A good dashboard answers "is everything OK?" at a glance.

---

## 🛠️ 12. Troubleshooting playbook

**General method when something is empty:**
exporter has data? -> target UP in Prometheus? -> does the label I filter on really exist? -> is the time range right?

| Problem | Likely cause | Fix |
|---|---|---|
| Target DOWN | Wrong name/port, container stopped, different network | `docker compose ps`; check `targets:`; restart Prometheus |
| New job not visible | Config not reloaded | `docker compose restart prometheus` |
| Grafana "Save & test" fails | Used `localhost:9090` | Use `http://prometheus:9090` |
| Container query empty | `name` label missing | Remove filter, inspect labels, use `id=~".*docker.*scope"` |
| Panel "No data" | Wrong datasource, bad query, short time range | Test the query in Prometheus/Explore, widen the range |
| `unexpected character '\|'` in panel | LogQL sent to Prometheus | Set panel datasource to Loki |
| Loki "Ingester not ready" | Still starting | Wait about 15 seconds |
| Loki label browser empty | Grafana UI quirk | `curl localhost:3100/loki/api/v1/labels` |
| `{job="docker"}` returns nothing | Logs came via OTEL, labels differ | Use `service_name` labels |
| Compose error | YAML indentation, tabs | Spaces only; `docker compose config --quiet` |
| Collector restarting | Config error | `docker logs otel-collector` |
| `test_requests_total` empty | Not scraped yet | Wait 15 to 30 seconds |
| Prometheus will not start after rules change | Rules file not mounted or wrong path | Check volume mount and `rule_files` path |
| Browser cannot reach port on cloud VM | Security group blocked, or IP changed after restart | Open port for **your IP only**; recheck public IP |
| `pull access denied for notes-app` | Image is built locally | Harmless warning |
| Imported dashboard "No data" | Outdated dashboard or wrong datasource | Pick correct datasource or newer dashboard |

---

## ✅ 13. Production checklist

- Alertmanager to route alerts to Slack or PagerDuty
- Tempo (or Jaeger) for trace storage instead of the debug exporter
- HTTPS/TLS everywhere
- Authentication on Grafana and Prometheus; no default passwords
- Log retention and storage limits (check Loki compactor)
- High availability (multiple Prometheus/Loki replicas) and object storage (S3/GCS)
- Pin image versions instead of `latest`
- Mount configs read-only, publish only necessary ports
- Dashboards and rules stored in Git

Managed alternatives (Datadog, New Relic, CloudWatch) trade your time and operations for a bill; this self-hosted stack trades money for effort and full control.

---

## 🎯 14. Key takeaways

1. Metrics say **what**, logs say **why**, traces say **where**.
2. Prometheus **pulls**; `rate()` turns counters into speeds; rate before sum.
3. Exporters (Node Exporter, cAdvisor, OTEL Collector) translate other systems into Prometheus format.
4. Loki indexes labels only: cheap, simple, label cardinality must stay low.
5. The OTEL Collector is one front door for metrics, logs and traces: receivers, processors, exporters, pipelines.
6. Alerts use `expr`, `for`, `labels`, `annotations`; Prometheus needs Alertmanager to notify.
7. Containers use service names, not `localhost`.
8. "Up" does not mean "working": always test the real response.
9. Empty query? Remove filters and look at real labels.
10. "No data" on an error panel can be good news.
