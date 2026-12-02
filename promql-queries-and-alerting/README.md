# Prometheus & Grafana Observability with PromQL and Alert Rules

## Objectives
- Deploy Prometheus, Node Exporter, and Grafana on a Linux host for system telemetry collection and visualization.
- Write and test PromQL expressions covering CPU, memory, disk, network rate, load average, aggregations, label matchers, and time-range functions (`rate`, `increase`, `offset`, `topk`).
- Build a multi-panel Grafana dashboard displaying real-time host performance metrics.
- Define and validate Prometheus alerting rules for high CPU, memory, and disk utilization.

## Tools Used
- Prometheus (`v2.45.0`) and `promtool`
- Prometheus Node Exporter (`v1.6.1`)
- Grafana OSS (`grafana-server`)
- PromQL
- Linux `systemd`, `curl`, `gpg`, `ss`, `systemctl`, `journalctl`

## Key Skills Demonstrated
- Time-series metric querying, rate/increase calculations, and multi-series aggregation with PromQL.
- End-to-end metrics pipeline setup from host exporters through Prometheus scraping and alerting to Grafana dashboards.
- Configuration and rule validation using `promtool check config` and `promtool check rules`.
- Linux service administration and production troubleshooting.

## Troubleshooting Log
- **Fixed YAML indentation in `prometheus.yml` and `alert_rules.yml`:** Corrected indentation under `scrape_configs`, `static_configs`, `rule_files`, and alert rule blocks, then verified syntax using `promtool check config` and `promtool check rules`.
- **Replaced deprecated `apt-key add` and `tee -a` in Grafana repo setup:** Converted Grafana's GPG key into `/etc/apt/keyrings/grafana.gpg` via `gpg --dearmor` and configured `/etc/apt/sources.list.d/grafana.list` with an explicit `signed-by` keyring path.
- **Replaced `netstat` with `ss`:** Swapped `netstat -tlnp` for `ss -tlnp` to inspect listening ports reliably on minimal Linux images without `net-tools`.
- **Handled existing `prometheus` user creation safely:** Added `|| true` and used `/usr/sbin/nologin` for idempotent service account setup.
- **Standardized archive downloads with `curl -fsSL -O`:** Replaced plain `wget` calls with `curl -fsSL -O` for consistent HTTP error handling and archive retrieval.
