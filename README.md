<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Custom Observability Extensions Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome Custom Observability Extensions

## 🚀 Top Custom Observability Extensions Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects for Custom Observability, Telemetry Collectors, Prometheus Exporters, OpenTelemetry Extensions, eBPF Probes & Observability Pipelines**

**Last updated: December 2026**

This repository tracks notable **SaaS observability platforms** and **open-source GitHub projects** for **Custom Observability Extensions**. These tools extend monitoring stacks to ingest proprietary infrastructure metrics, custom application traces, legacy SNMP/JMX/WMI endpoints, zero-code eBPF kernel telemetry, and multi-cloud logs—enabling SREs, DevOps engineers, and platform teams to instrument virtually any workload without vendor lock-in.

> **Keywords:** OpenTelemetry Collector, Prometheus Exporters, eBPF Observability, Custom Telemetry Pipelines, SaaS Monitoring Pricing, Kubernetes Observability, Grafana Plugins, Vector, Fluent Bit, Datadog, Dynatrace, New Relic, Splunk.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global observability platforms and tools market is estimated at **$3.35B–$3.6B in 2026** (with broader software/data observability estimates reaching **$11.7B+**, growing at an **11%–16% CAGR**). Overall, the sector is **moderately fragmented** at the macro level—OpenTelemetry standardization has lowered barriers to entry for specialized open-source tools and niche vendors—while enterprise spend remains **concentrated among a handful of heavyweight unified platforms** (such as Datadog, Splunk/Cisco, Dynatrace, New Relic, and Grafana Labs).

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Integrations & Custom Agent Checks](https://datadoghq.com)** | Cloud observability ecosystem featuring 850+ turnkey integrations alongside a Python-based Agent Check SDK, DogStatsD, and OpenTelemetry Collector distributions. | $15/host/month (Infrastructure Pro, billed annually; $18/mo on-demand) | **Forever Free:** Up to 5 hosts, 1-day metric retention | ~$58B–$66B market cap (~$1.2B/qtr revenue) |
| **[Splunkbase](https://splunk.com)** | Enterprise app and add-on marketplace providing thousands of technology add-ons (TAs), CIM field extractors, and custom modular inputs for Splunk Cloud and Enterprise. | ~$1,800/GB/day/year (Splunk Cloud Ingest Pricing list price) | **14-day Free Trial** (Splunk Cloud); **500 MB/day Forever Free** (Splunk Enterprise self-hosted) | $28B acquisition by Cisco ($3.65B–$4.0B ARR prior to acquisition) |
| **[Dynatrace Extension Framework (Extensions 2.0)](https://dynatrace.com)** | Declarative YAML and Python SDK framework enabling enterprises to ingest custom Prometheus, SNMP, WMI, JMX, and REST telemetry into Dynatrace with unified topology mapping and Davis AI alerts. | $7/host/month ($0.01/host-hr Foundation & Discovery) | **15-day Free Trial** (no permanent free tier; up to 30 days on Azure Native) | ~$13B–$14.2B market cap ($2.02B annual revenue / $2.2B+ ARR) |
| **[New Relic Instant Observability (I/O)](https://newrelic.com)** | Curated ecosystem of 750+ quickstarts, OpenTelemetry integrations, Flex custom HTTP/CLI scrapers, and pre-built alert/dashboard bundles. | $10/user/month (Standard Full Platform) or $49/user/month (Core); $0.40/GB data ingest | **Forever Free:** 100 GB/month data ingest, 1 Full Platform user, unlimited Basic users, 8-day retention | $6.5B acquisition valuation (private) |
| **[Grafana Cloud & Grafana Plugin Catalog](https://grafana.com)** | Hosted observability platform and marketplace offering hundreds of official and community data-source, panel, and application plugins built on the Grafana Plugin SDK. | $19/month base platform fee (Pro tier) + usage | **Forever Free:** 10,000 active metric series, 50 GB logs/month, 14-day retention, up to 3 users | ~$6B valuation ($270M+ ARR) |
| **[Cribl Stream (Cribl Packs)](https://cribl.io)** | Enterprise observability pipeline platform featuring reusable Cribl Packs for routing, reducing, enriching, and transforming telemetry across 70+ sources and destinations. | ~$0.27–$0.32/GB (Cribl Cloud via Cribl Credits, 1 credit = $1) | **Forever Free:** Up to 1 TB/day data processing, 1 worker group, up to 10 worker processes | $3.5B valuation ($200M+ ARR) |
| **[Sumo Logic App Catalog](https://sumologic.com)** | Cloud-native SIEM and observability marketplace delivering pre-packaged collectors, parsers, and security/operations dashboards across AWS, Azure, GCP, and Kubernetes. | ~$2,988/year starting credit pack ($0.15/credit Essentials) | **Forever Free:** 500 MB–1 GB/day logs, 3,000 DPM metrics, 7-day retention, 3 users (or **30-day Trial:** 1 GB/day, 20 users) | $1.7B acquisition valuation (~$230M–$250M annual revenue) |
| **[Coralogix Extensions](https://coralogix.com)** | Streaming observability platform offering one-click extension packages for OpenTelemetry, Fluent Bit, Prometheus, and cloud-native security telemetry. | $1.50/unit (usage-based units for logs, metrics, and traces) | **14-day Free Trial:** 8 units total quota, no credit card required | $1.6B valuation ($100M+ ARR) |
| **[Honeycomb Integrations & Telemetry Pipelines](https://honeycomb.io)** | High-cardinality observability platform offering OpenTelemetry distributions, Refinery tail-based sampling, and turnkey cloud service integrations. | $150/month (Pro plan) | **Forever Free:** 20M events/month, 100M metric data points/month | $480M valuation (~$27M–$45M+ est. ARR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, per-second infrastructure monitoring agent bundling 800+ zero-configuration collector plugins for Linux, containers, databases, and hardware sensors.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, highly available log aggregation system inspired by Prometheus, featuring native Promtail/Alloy ingestion and Grafana plugin integration.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF-graduated end-to-end distributed tracing platform supporting OpenTelemetry native ingestion, adaptive sampling, and root-cause latency analysis.

- **[Vector (Datadog)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, memory-safe observability data pipeline written in Rust featuring Vector Remap Language (VRL) for transforming and routing logs and metrics across 50+ sources/sinks.

- **[cAdvisor (Container Advisor)](https://github.com/google/cadvisor)** [![GitHub_Stars](https://img.shields.io/github/stars/google/cadvisor?style=social&color=white)](https://github.com/google/cadvisor/stargazers)  
  Google's container resource usage and performance analyzer exposing real-time CPU, memory, filesystem, and network metrics for Docker and Kubernetes workloads.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective monitoring solution and time-series database with `vmagent` for ultra-lightweight remote-write scraping, relabeling, and Prometheus compatibility.

- **[Telegraf (InfluxData)](https://github.com/influxdata/telegraf)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  
  Plugin-driven server agent written in Go with 300+ input, processor, aggregator, and output plugins for collecting metrics from databases, IoT sensors, APIs, and hypervisors.

- **[Prometheus Node Exporter](https://github.com/prometheus/node_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/node_exporter?style=social&color=white)](https://github.com/prometheus/node_exporter/stargazers)  
  Foundational Prometheus exporter exposing hardware and OS kernel metrics across Linux and Unix systems.

- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  CNCF-graduated unified logging layer offering 1,000+ community input/filter/output plugins for enterprise log collection and stream routing.

- **[Redpanda Connect (formerly Benthos)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processor written in Go with Bloblang mapping for connecting, enriching, and routing high-volume telemetry across Kafka, S3, HTTP, and SQL.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  Super-fast, lightweight telemetry processor and forwarder written in C for logs, metrics, and traces in cloud-native and edge environments.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  Enterprise open-source monitoring platform featuring an extensive template ecosystem, native SNMP/IPMI/JMX pollers, and custom agent/HTTP script extensions.

- **[kube-state-metrics](https://github.com/kubernetes/kube-state-metrics)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/kube-state-metrics?style=social&color=white)](https://github.com/kubernetes/kube-state-metrics/stargazers)  
  Essential Kubernetes add-on service listening to the Kubernetes API server to generate Prometheus metrics on deployments, pods, nodes, jobs, and custom resources.

- **[Prometheus Blackbox Exporter](https://github.com/prometheus/blackbox_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/blackbox_exporter?style=social&color=white)](https://github.com/prometheus/blackbox_exporter/stargazers)  
  Prometheus exporter enabling active blackbox probing of endpoints over HTTP, HTTPS, DNS, TCP, and ICMP.

- **[Pixie](https://github.com/pixie-io/pixie)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF-incubating Kubernetes observability extension leveraging eBPF and PxL scripts to capture full-body HTTP/SQL traffic, DNS queries, and continuous flamegraphs automatically.

- **[OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  The vendor-neutral telemetry hub featuring 200+ community receivers, processors, exporters, and extensions for collecting and transforming metrics, logs, and traces.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  OpenTelemetry Collector distribution with built-in Prometheus pipelines, native Loki/Tempo/Mimir exporters, and declarative component-based configuration.

- **[Redis Exporter](https://github.com/oliver006/redis_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/oliver006/redis_exporter?style=social&color=white)](https://github.com/oliver006/redis_exporter/stargazers)  
  Prometheus exporter for Redis metrics supporting Redis 2.x through 7.x, cluster mode, and custom Lua script metrics.

- **[Postgres Exporter](https://github.com/prometheus-community/postgres_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus-community/postgres_exporter?style=social&color=white)](https://github.com/prometheus-community/postgres_exporter/stargazers)  
  Prometheus Community exporter for PostgreSQL server metrics with support for custom SQL queries.

- **[JMX Exporter (Prometheus)](https://github.com/prometheus/jmx_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/jmx_exporter?style=social&color=white)](https://github.com/prometheus/jmx_exporter/stargazers)  
  Java agent and HTTP server scraping MBeans from Kafka, Cassandra, Tomcat, Spark, and JVM applications into structured Prometheus metrics.

- **[Checkmk](https://github.com/Checkmk/checkmk)** [![GitHub_Stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers)  
  Extensible IT infrastructure monitoring suite providing 2,000+ vendor-maintained check plugins for network appliances, storage arrays, cloud APIs, and hybrid servers.

- **[MySQL Server Exporter](https://github.com/prometheus/mysqld_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/mysqld_exporter?style=social&color=white)](https://github.com/prometheus/mysqld_exporter/stargazers)  
  Prometheus exporter for MySQL and MariaDB server metrics, replication status, and InnoDB internals.

- **[SNMP Exporter (Prometheus)](https://github.com/prometheus/snmp_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/snmp_exporter?style=social&color=white)](https://github.com/prometheus/snmp_exporter/stargazers)  
  Standard open-source bridge translating MIB definitions into Prometheus metrics for switches, routers, firewalls, UPS units, and industrial hardware.

- **[Grafana Beyla](https://github.com/grafana/beyla)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers)  
  Zero-code eBPF auto-instrumentation extension that captures HTTP/gRPC/SQL RED metrics and distributed traces from Go, Python, Node.js, Java, and Rust binaries without code edits.

- **[OpenTelemetry Operator for Kubernetes](https://github.com/open-telemetry/opentelemetry-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-operator?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-operator/stargazers)  
  Kubernetes Operator managing OpenTelemetry Collectors and automated sidecar injection for zero-code SDK instrumentation across cluster workloads.

- **[Kepler (Kubernetes-based Efficient Power Level Exporter)](https://github.com/sustainable-computing-io/kepler)** [![GitHub_Stars](https://img.shields.io/github/stars/sustainable-computing-io/kepler?style=social&color=white)](https://github.com/sustainable-computing-io/kepler/stargazers)  
  eBPF-based pod and node energy/wattage telemetry exporter for sustainable cloud-native computing.

- **[StatsD Exporter (Prometheus)](https://github.com/prometheus/statsd_exporter)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/statsd_exporter?style=social&color=white)](https://github.com/prometheus/statsd_exporter/stargazers)  
  High-throughput bridge receiving legacy StatsD and DogStatsD UDP/TCP application metrics and translating them into labeled Prometheus time series.

- **[Grafana Plugin Tools (`@grafana/create-plugin`)](https://github.com/grafana/plugin-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/plugin-tools?style=social&color=white)](https://github.com/grafana/plugin-tools/stargazers)  
  Official CLI and React/Go SDK framework for scaffolding, building, signing, and testing custom Grafana data-source and visualization panel plugins.

**Frameworks for building custom systems**: Combine **OpenTelemetry Collector (`ocb`)** (unified ingestion & custom receivers), **Vector** (high-speed telemetry transformation & routing), **Grafana Beyla** (zero-code eBPF instrumentation), **Prometheus Community Exporters** (infrastructure/database metrics), and **Grafana Plugin Tools** (custom UI panels) for a modular, zero-lock-in Observability Extensions stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add your product/project under the appropriate section with a concise description, verified links, and up-to-date metrics.
3. Submit a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Custom-Observability-Extensions&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Custom-Observability-Extensions&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Custom Observability Extensions**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to show your support
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with fellow SREs, DevOps engineers, and observability enthusiasts
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

This list is compiled from publicly available sources as of December 2026 and is not an endorsement. Conduct your own due diligence before using or investing in any listed tools.
