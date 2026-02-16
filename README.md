# Linux Monitoring Stack (Prometheus + Grafana + Netdata)

This bundle launches a complete, dockerized monitoring stack:
- **Netdata** for rich, real-time host observability (port **19999**)
- **Prometheus** for metric collection & storage (port **9090**)
- **Node Exporter** for OS metrics and **cAdvisor** for container metrics
- **Grafana** for dashboards (port **3000**, default admin/admin)

## Quickstart

1. Install Docker & Docker Compose.
2. Extract this archive and `cd` into the folder:
   ```bash
   unzip linux-monitoring-stack.zip -d ~/
   cd ~/linux-monitoring-stack
   ```
3. Launch the stack:
   ```bash
   docker compose up -d
   ```
4. Open the UIs:
   - Grafana: http://localhost:3000  (login: admin / admin — change immediately)
   - Prometheus: http://localhost:9090
   - Netdata: http://localhost:19999

### Useful PromQL Queries

- **CPU usage % (per instance)**:
  ```promql
  100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```

- **Memory usage %**:
  ```promql
  (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
  ```

- **Filesystem used % (root)**:
  ```promql
  (1 - (node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"}
      / node_filesystem_size_bytes{mountpoint="/",fstype!~"tmpfs|overlay"})) * 100
  ```

## Multi-Host Setup

For extra nodes, run **Netdata** and **Node Exporter** on each host, and add their IPs to `prometheus.yml` under the relevant `static_configs` targets.

## Security Notes

- Change the default Grafana admin password in `docker-compose.yml` or via UI.
- Restrict ports (3000, 9090, 19999, 8080) with firewall rules or put them behind a reverse proxy with auth/HTTPS.
- Consider separate Prometheus + Alertmanager for production alert routing.