# ⚡ Observability Commands Table

> Quick lookup tables. For explanations see `Observability-Master-Cheat-Sheet.md`.
> Format: **Query / Command / Config | What it does | Example**

---

## 📘 1. Docker Compose and shell commands

| Command | What it does | Example |
|---|---|---|
| `docker compose config --quiet` | Validates YAML, prints nothing if OK | `docker compose config --quiet` |
| `docker compose up -d` | Starts all services in the background | `docker compose up -d` |
| `docker compose up -d <svc>` | Starts or recreates one service | `docker compose up -d prometheus` |
| `docker compose up -d --force-recreate <svc>` | Rebuilds a container from scratch | `docker compose up -d --force-recreate cadvisor` |
| `docker compose ps` | Lists services and status | `docker compose ps` |
| `docker compose logs <svc> --tail N` | Shows last N log lines of a service | `docker compose logs grafana --tail 30` |
| `docker compose restart <svc>` | Restarts a service (reloads mounted config) | `docker compose restart prometheus` |
| `docker compose stop <svc>` / `start <svc>` | Stops or starts a service (used to test alerts) | `docker compose stop notes-app` |
| `docker compose down` | Stops and removes containers, keeps volumes | `docker compose down` |
| `docker compose down -v` | Also deletes named volumes (data loss) | `docker compose down -v` |
| `docker compose exec <svc> <cmd>` | Runs a command inside a service | `docker compose exec prometheus wget -qO- http://node-exporter:9100/metrics` |
| `docker logs <container>` | Shows container logs | `docker logs otel-collector 2>&1 \| tail -5` |
| `docker exec <container> du -sh <path>` | Disk used by a path inside a container | `docker exec prometheus du -sh /prometheus` |

---

## 🩺 2. Health and endpoint checks

| Command | What it does | Example |
|---|---|---|
| `curl localhost:9090/-/healthy` | Prometheus health | `curl http://localhost:9090/-/healthy` |
| `curl -X POST .../-/reload` | Reloads Prometheus config (needs `--web.enable-lifecycle`) | `curl -X POST http://localhost:9090/-/reload` |
| `curl localhost:9100/metrics` | Raw Node Exporter metrics | `curl -s http://localhost:9100/metrics \| head -20` |
| `curl localhost:8080/metrics` | Raw cAdvisor metrics | `curl -s localhost:8080/metrics \| grep container_cpu_usage_seconds_total \| head` |
| `curl localhost:3100/ready` | Loki readiness (prints `ready`) | `curl http://localhost:3100/ready` |
| `curl localhost:9080/targets` | Files Promtail is watching | `curl -s http://localhost:9080/targets \| head -30` |
| `curl .../loki/api/v1/labels` | Lists label names in Loki | `curl -s http://localhost:3100/loki/api/v1/labels` |
| `curl .../loki/api/v1/label/<name>/values` | Lists values of a label | `curl -s http://localhost:3100/loki/api/v1/label/service_name/values` |
| Load generator | Creates normal traffic | `for i in $(seq 1 20); do curl -s localhost:8000 > /dev/null; done` |
| Warning generator | Creates 404 WARN logs | `for i in $(seq 1 20); do curl -s localhost:8000/does-not-exist > /dev/null; done` |

---

## 🌐 3. Ports and UIs

| Service | Port | URL / check |
|---|---|---|
| Prometheus | 9090 | `http://localhost:9090` (Graph, Status > Targets, Rules, Alerts) |
| Node Exporter | 9100 | `/metrics` |
| cAdvisor | 8080 | `http://localhost:8080` |
| Grafana | 3000 | `http://localhost:3000` |
| Loki | 3100 | `/ready`, `/loki/api/v1/...` |
| Promtail | 9080 | `/targets` |
| OTEL Collector | 4317 gRPC, 4318 HTTP, 8889 Prometheus exporter, 8888 self-metrics | `docker logs otel-collector` |
| Tempo (reference stack) | 3200 | queried via `/api/traces/<id>` |
| Alertmanager | 9093 | Alert routing |
| Notes app | 8000 | `http://localhost:8000` |

---

## 📊 4. PromQL: basics

| Query | What it does | Example |
|---|---|---|
| Metric name | Instant vector: current value | `up` |
| `metric[5m]` | Range vector: last 5 minutes | `prometheus_http_requests_total[5m]` |
| `{label="v"}` | Exact label match | `prometheus_http_requests_total{code="200"}` |
| `{label!="v"}` | Label not equal | `prometheus_http_requests_total{code!="200"}` |
| `{label=~"re"}` | Regex match | `container_memory_usage_bytes{id=~".*docker.*scope"}` |
| `{label!~"re"}` | Regex does not match | `node_cpu_seconds_total{mode!~"idle\|iowait"}` |
| `rate(c[5m])` | Per-second rate of a counter | `rate(prometheus_http_requests_total[5m])` |
| `sum(x)` | Total of all series | `sum(rate(prometheus_http_requests_total[5m]))` |
| `sum by (l) (x)` | Total per label value | `sum by (handler) (rate(prometheus_http_requests_total[5m]))` |
| `avg(x)` | Average across series | `avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))` |
| `count(x)` | Number of series | `count(up)` |
| `topk(n, x)` | Top n series | `topk(5, prometheus_http_requests_total)` |
| `absent(x)` | 1 if series missing | `absent(container_last_seen{name="notes-app"})` |
| Arithmetic | Convert units | `process_resident_memory_bytes / 1024 / 1024` |
| `count({__name__=~".+"})` | Count all metric series | `count({__name__=~".+"})` |
| `up == 0` | Targets that are down | `up == 0` |
| `sum(up) / count(up)` | Share of healthy targets (1 = 100%) | `sum(up) / count(up)` |

---

## 🖥️ 5. PromQL: host and container metrics

| Query | What it does | Example |
|---|---|---|
| CPU % | Busy percentage of the host | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Idle CPU per core | Raw idle counter | `node_cpu_seconds_total{mode="idle"}` |
| Memory % | Used RAM percentage | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100` |
| Memory total / available | Raw gauges | `node_memory_MemTotal_bytes` |
| Disk % | Used space on `/` | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100` |
| Network in | Bytes received per second | `rate(node_network_receive_bytes_total[5m])` |
| Container CPU % | CPU per container | `rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100` |
| Container CPU (if no `name` label) | Same, filtering by `id` | `rate(container_cpu_usage_seconds_total{id=~".*docker.*scope"}[5m]) * 100` |
| Container memory MB | Memory per container | `container_memory_usage_bytes{name!=""} / 1024 / 1024` |
| Top 3 memory | Heaviest containers | `topk(3, container_memory_usage_bytes{id=~".*docker.*scope"})` |
| Container network in | Receive rate per container | `rate(container_network_receive_bytes_total{name!=""}[5m])` |
| Container count | How many containers | `count(container_last_seen{id=~".*docker.*scope"})` |
| Process memory | Prometheus' own memory | `process_resident_memory_bytes` |
| Scrape interval check | Real interval length | `prometheus_target_interval_length_seconds{quantile="0.99"}` |
| OTEL points accepted | Collector self-metric | `otelcol_receiver_accepted_metric_points_total` |

---

## 📜 6. LogQL

| Query | What it does | Example |
|---|---|---|
| `{label="v"}` | Stream selector (fast, indexed) | `{job="docker"}` |
| `{label=~".+"}` | Everything with that label | `{service_name=~".+"}` |
| `\|= "text"` | Line contains | `{job="docker"} \|= "error"` |
| `!= "text"` | Line does not contain | `{job="docker"} != "health"` |
| `\|~ "regex"` | Line matches regex | `{job="docker"} \|~ "status=[45]\\d{2}"` |
| `!~ "regex"` | Line does not match regex | `{job="docker"} !~ "debug\|trace"` |
| `\|~ "(?i)..."` | Case-insensitive match | `{job="docker"} \|~ "(?i)error"` |
| `count_over_time(...[5m])` | Lines per window | `count_over_time({job="docker"}[5m])` |
| `rate(...[5m])` | Lines per second | `rate({job="docker"}[5m])` |
| `sum by (l) (rate(...))` | Rate per label | `sum by (service_name) (rate({service_name=~".+"}[5m]))` |
| `topk(n, ...)` | Chattiest streams | `topk(5, sum by (container_name) (rate({job="docker"}[5m])))` |
| Errors per minute | Count error lines | `count_over_time({container_name="notes-app"} \|~ "(?i)error" [1m])` |

---

## 🧾 7. Config keys: Prometheus

| Config | What it does | Example |
|---|---|---|
| `global.scrape_interval` | Default scrape frequency | `scrape_interval: 15s` |
| `global.evaluation_interval` | How often rules run | `evaluation_interval: 15s` |
| `scrape_configs[].job_name` | Names a group of targets | `job_name: "node-exporter"` |
| `static_configs.targets` | Fixed `host:port` list | `targets: ["node-exporter:9100"]` |
| `rule_files` | Loads alert rule files | `rule_files: ["/etc/prometheus/alert-rules.yml"]` |
| `alerting.alertmanagers` | Where to send fired alerts | `targets: ["alertmanager:9093"]` |
| `--config.file` | Config path flag | `--config.file=/etc/prometheus/prometheus.yml` |
| `--storage.tsdb.retention.time` | Keep data this long (default 15d) | `--storage.tsdb.retention.time=30d` |
| `--storage.tsdb.retention.size` | Cap storage size | `--storage.tsdb.retention.size=1GB` |
| `--web.enable-lifecycle` | Enables `/-/reload` | add to `command:` |

---

## 🐳 8. Config keys: Docker Compose (observability)

| Config | What it does | Example |
|---|---|---|
| `image` | Image to run | `image: prom/prometheus:latest` |
| `container_name` | Fixed container and DNS name | `container_name: loki` |
| `ports` | Host:container port map | `- "3000:3000"` |
| `volumes` (bind) | Host file/dir into container | `- ./prometheus.yml:/etc/prometheus/prometheus.yml` |
| `volumes` (named) | Persistent data | `- prometheus_data:/prometheus` |
| `:ro` suffix | Read-only mount | `- /proc:/host/proc:ro` |
| `command` | Arguments to the program | `command: -config.file=/etc/loki/loki-config.yml` |
| `environment` | Env vars | `- GF_SECURITY_ADMIN_USER=admin` |
| `restart: unless-stopped` | Auto-restart policy | `restart: unless-stopped` |
| `$$` | Literal `$` in Compose | `($$\|/)` |
| Docker socket mount | Lets tool discover containers | `- /var/run/docker.sock:/var/run/docker.sock:ro` |

Volume mounts by tool:

| Tool | Mounts | Why |
|---|---|---|
| Node Exporter | `/proc`, `/sys`, `/` read-only | Host CPU, hardware, disk info |
| cAdvisor | docker.sock, `/sys`, `/var/lib/docker` | Discover containers, cgroup stats |
| Promtail | `/var/lib/docker/containers`, docker.sock | Read log files, container metadata |

---

## 📈 9. Config keys: Grafana, Loki, Promtail, OTEL

| Config | What it does | Example |
|---|---|---|
| `datasources.yml: type/url/access` | Provisions a datasource | `type: prometheus`, `url: http://prometheus:9090`, `access: proxy` |
| `isDefault` / `editable` | Default source; lock editing | `isDefault: true`, `editable: false` |
| Provisioning mount | Loads provisioning at start | `./grafana/provisioning:/etc/grafana/provisioning` |
| `GF_SECURITY_ADMIN_PASSWORD` | Admin password env var | `GF_SECURITY_ADMIN_PASSWORD=admin123` (learning only) |
| Loki `auth_enabled` | Multi-tenant auth switch | `auth_enabled: false` |
| Loki `schema_config.store/schema` | Index type and version | `store: tsdb`, `schema: v13` |
| Loki `object_store` | Where chunks live | `object_store: filesystem` |
| Loki `replication_factor` | Copies of data | `replication_factor: 1` |
| Promtail `positions.filename` | Read-progress bookmark | `/tmp/positions.yaml` |
| Promtail `clients.url` | Loki push URL | `http://loki:3100/loki/api/v1/push` |
| Promtail `__path__` | Log files to tail | `/var/lib/docker/containers/*/*-json.log` |
| Promtail `pipeline_stages: docker` | Parse Docker JSON logs | `- docker: {}` |
| OTEL `receivers.otlp.protocols` | Accept gRPC and HTTP | `grpc: {endpoint: 0.0.0.0:4317}` |
| OTEL `processors.batch` | Batch data | `batch:` |
| OTEL `exporters.prometheus` | Expose metrics for scraping | `endpoint: "0.0.0.0:8889"` |
| OTEL `exporters.debug` | Print telemetry to stdout | `verbosity: detailed` |
| OTEL `service.pipelines` | Connect receivers to exporters | `traces: {receivers: [otlp], processors: [batch], exporters: [debug]}` |

---

## 🧵 10. OTLP test calls

| Command | What it does | Example |
|---|---|---|
| `POST :4318/v1/traces` | Sends a trace via OTLP HTTP | `curl -X POST http://localhost:4318/v1/traces -H "Content-Type: application/json" -d @trace.json` |
| `POST :4318/v1/metrics` | Sends a metric | `curl -X POST http://localhost:4318/v1/metrics -H "Content-Type: application/json" -d @metric.json` |
| `POST :4318/v1/logs` | Sends logs | same pattern with `/v1/logs` |
| Find span in debug output | Verify trace arrived | `docker logs otel-collector 2>&1 \| grep -A 20 "GET /api/notes"` |
| Query Tempo (reference stack) | Fetch a stored trace | `docker compose exec prometheus wget -qO- http://tempo:3200/api/traces/aaaabbbbccccdddd1111222233334444` |
| Query the pushed metric | See OTLP metric in Prometheus | `test_requests_total` |

Span fields: `traceId` (32 hex), `spanId` (16 hex), `parentSpanId`, `kind` (1 internal, 2 server, 3 client), `startTimeUnixNano`, `endTimeUnixNano`.

---

## 🚨 11. Alerting

| Item | What it does | Example |
|---|---|---|
| `alert:` | Alert name | `alert: HighCPUUsage` |
| `expr:` | PromQL condition | `expr: up == 0` |
| `for:` | Pending time before firing | `for: 2m` |
| `labels:` | Routing metadata | `severity: critical` |
| `annotations:` | Human text with templates | `description: "{{ $labels.job }} is down"` |
| `{{ $value }}` | Current value in text | `Current value: {{ $value }}%` |
| `{{ $labels.x }}` | Label value in text | `{{ $labels.instance }}` |
| States | inactive, pending, firing | Check the Alerts page |

Rules in this course:

| Alert | `expr` | `for` | Severity |
|---|---|---|---|
| HighCPUUsage | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80` | 2m | warning |
| HighMemoryUsage | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 85` | 2m | warning |
| ContainerDown | `absent(container_last_seen{name="notes-app"})` | 1m | critical |
| TargetDown | `up == 0` | 1m | critical |
| HighDiskUsage | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 > 90` | 5m | critical |

Grafana alerting:

| Piece | What it does | Example |
|---|---|---|
| Contact point | Destination of notifications | "DevOps Team" (email or Slack) |
| Alert rule | Query, condition, interval, pending | `container_memory_usage_bytes{name="notes-app"} / 1024 / 1024` IS ABOVE 100 |
| Notification policy | Routes by label | `severity=critical` goes to a different contact point |

---

## 🧰 12. Grafana UI shortcuts

| Task | Where / what | Example |
|---|---|---|
| Add datasource | Connections > Data sources | URL `http://prometheus:9090` |
| Import dashboard | Dashboards > New > Import | ID `1860` (Node Exporter Full), `193` (Docker/cAdvisor) |
| Explore logs | Explore, choose Loki, Code mode | `{job="docker"}` |
| Compare metrics and logs | Explore split view | Prometheus left, Loki right |
| Run query | Shift + Enter | Same as Run query button |
| Legend format | Panel option | `{{name}}` |
| Export dashboard JSON | Share > Export | Save to Git |
| Panel datasource mismatch | Set panel datasource to match query language | LogQL panel needs Loki |

---

## 🛠️ 13. Quick troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Target DOWN | Wrong port/name, stopped container | `docker compose ps`; fix `targets:` |
| Grafana cannot reach Prometheus | Used `localhost` | `http://prometheus:9090` |
| Empty container query | No `name` label | `{id=~".*docker.*scope"}` |
| LogQL `{job="docker"}` empty | Logs arrived via OTEL | Use `{service_name=~".+"}` |
| Logs panel "No data" | Time range too short or no traffic | Last 1 hour; generate traffic |
| Loki "Ingester not ready" | Starting up | Wait ~15 seconds |
| Collector keeps restarting | Config error | `docker logs otel-collector` |
| Rules not loading | Missing mount or wrong `rule_files` path | Mount file; restart Prometheus |
| Alerts never notify | No Alertmanager | Add `alerting:` block or use Grafana contact points |
| `rate()` gives odd numbers | Used on a gauge | Use `rate()` on counters only |
| YAML error | Tabs or bad indent | Spaces only; `docker compose config --quiet` |
