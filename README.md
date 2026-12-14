# Awesome-Custom-Observability-Extensions

## Top Custom Observability Extensions Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Custom Telemetry Collectors, Prometheus Exporters, OpenTelemetry Extensions, eBPF Probes, Observability Pipelines & Plugin SDKs*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Custom Observability Extensions**. These tools extend monitoring stacks to ingest proprietary infrastructure metrics, custom application traces, legacy SNMP/JMX/WMI endpoints, eBPF kernel telemetry, and multi-cloud logs—enabling SREs and platform engineers to instrument virtually any workload without vendor lock-in.



**Examples** include Dynatrace Extension Framework, Grafana Plugins, Datadog Integrations, New Relic Instant Observability, Splunkbase, Prometheus Exporters, OpenTelemetry Collector, Vector, Fluentd, and Cribl (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for vendor-neutral telemetry collection (`OpenTelemetry Collector Contrib`, `Prometheus Exporters`), high-throughput observability pipelines (`Vector`, `Fluent Bit`, `Grafana Alloy`, `Benthos`), zero-code eBPF instrumentation (`Beyla`, `Pixie`, `Kepler`), and custom dashboard/agent plugin ecosystems (`Grafana Plugins`, `Telegraf`, `Netdata`) — ideal for SREs, observability engineers, and DevOps teams building extensible monitoring architectures.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[OpenTelemetry Collector & Collector Contrib](https://github.com)**  

  The vendor-neutral telemetry hub featuring 200+ community receivers, processors, exporters, and extensions for collecting and transforming metrics, logs, and traces.



- **[Grafana Alloy](https://github.com)**  

  OpenTelemetry Collector distribution with built-in Prometheus pipelines, native Loki/Tempo/Mimir exporters, and declarative component-based configuration.



- **[Vector (Datadog)](https://github.com)**  

  High-performance, memory-safe observability data pipeline written in Rust featuring Vector Remap Language (VRL) for transforming and routing logs and metrics across 50+ sources/sinks.



- **[Telegraf (InfluxData)](https://github.com)**  

  Plugin-driven server agent written in Go with 300+ input, processor, aggregator, and output plugins for collecting metrics from databases, IoT sensors, APIs, and hypervisors.



- **[Prometheus Node Exporter](https://github.com)** & **[Blackbox Exporter](https://github.com)**  

  Foundational Prometheus exporters exposing hardware/OS kernel metrics and active HTTP, HTTPS, DNS, TCP, and ICMP endpoint probes.



- **[kube-state-metrics](https://github.com)**  

  Essential Kubernetes add-on service listening to the Kubernetes API server to generate Prometheus metrics on deployments, pods, nodes, jobs, and custom resources.



- **[Fluent Bit](https://github.com)** & **[Fluentd](https://github.com)**  

  CNCF-graduated telemetry processors offering 1,000+ community input/filter/output plugins for lightweight edge log/metric collection and enterprise stream routing.



- **[Grafana Beyla](https://github.com)**  

  Zero-code eBPF auto-instrumentation extension that captures HTTP/gRPC/SQL RED metrics and distributed traces from Go, Python, Node.js, Java, and Rust binaries without code edits.



- **[Grafana Plugin Tools (`@grafana/create-plugin`)](https://github.com)**  

  Official CLI and React/Go SDK framework for scaffolding, building, signing, and testing custom Grafana data-source and visualization panel plugins.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  Declarative, stateless stream processor written in Go with Bloblang mapping for connecting, enriching, and routing high-volume telemetry across Kafka, S3, HTTP, and SQL.



- **[Netdata](https://github.com)**  

  Real-time, per-second infrastructure monitoring agent bundling 800+ zero-configuration collector plugins for Linux, containers, databases, and hardware sensors.



- **[Zabbix](https://github.com)**  

  Enterprise open-source monitoring platform featuring an extensive template ecosystem, native SNMP/IPMI/JMX pollers, and custom agent/HTTP script extensions.



- **[Checkmk](https://github.com)**  

  Extensible IT infrastructure monitoring suite providing 2,000+ vendor-maintained check plugins for network appliances, storage arrays, cloud APIs, and hybrid servers.



- **[cAdvisor (Container Advisor)](https://github.com)**  

  Google's container resource usage and performance analyzer exposing real-time CPU, memory, filesystem, and network metrics for Docker and Kubernetes workloads.



- **[SNMP Exporter (Prometheus)](https://github.com)**  

  Standard open-source bridge translating MIB definitions into Prometheus metrics for switches, routers, firewalls, UPS units, and industrial hardware.



- **[JMX Exporter (Prometheus)](https://github.com)**  

  Java agent and HTTP server scraping MBeans from Kafka, Cassandra, Tomcat, Spark, and JVM applications into structured Prometheus metrics.



- **[StatsD Exporter (Prometheus)](https://github.com)**  

  High-throughput bridge receiving legacy StatsD and DogStatsD UDP/TCP application metrics and translating them into labeled Prometheus time series.



- **[Pixie](https://github.com)**  

  CNCF-incubating Kubernetes observability extension leveraging eBPF and PxL scripts to capture full-body HTTP/SQL traffic, DNS queries, and continuous flamegraphs automatically.



### Additional Strong Open-Source Options



- **[Kepler (Kubernetes-based Efficient Power Level Exporter)](https://github.com)** for eBPF-based pod and node energy/wattage telemetry extensions.

- **[OpenTelemetry Operator for Kubernetes](https://github.com)** for automated sidecar injection and zero-code SDK instrumentation across cluster workloads.

- **[Promtail / Grafana Loki Plugins](https://github.com)** and **[VictoriaMetrics `vmagent`](https://github.com)** for ultra-lightweight remote-write scraping and relabeling.

- **[Postgres Exporter](https://github.com)**, **[MySQL Server Exporter](https://github.com)**, and **[Redis Exporter](https://github.com)** from the Prometheus Community catalog.

- Many community **OpenTelemetry Collector Builder (`ocb`)** manifests for compiling custom, stripped-down collector binaries with only required receivers and exporters.



**Frameworks for building custom systems**: Combine **OpenTelemetry Collector (`ocb`)** (unified ingestion & custom receivers), **Vector** (high-speed telemetry transformation & routing), **Grafana Beyla** (zero-code eBPF instrumentation), **Prometheus Community Exporters** (infrastructure/database metrics), and **Grafana Plugin Tools** (custom UI panels) for a modular, zero-lock-in Observability Extensions stack.



## How to Contribute



1. Fork the repo.
