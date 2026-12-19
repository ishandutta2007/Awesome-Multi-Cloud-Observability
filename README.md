# Awesome-Multi-Cloud-Observability

# Top Multi-Cloud Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Full-Stack Telemetry (Metrics, Logs, Traces, Profiling), Multi-Cloud Infrastructure Monitoring & Cloud Cost / FinOps Observability*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-Cloud Observability**. These tools unify application performance monitoring (APM), distributed tracing, centralized logging, eBPF network telemetry, cloud asset inventory, and FinOps cost visibility across AWS, Google Cloud, Microsoft Azure, and hybrid/on-premises Kubernetes clusters.

**Examples** include Dynatrace Multi-Cloud Monitoring, Datadog, New Relic, Grafana Cloud, LogicMonitor, Splunk, Sumo Logic, CloudHealth, Vantage, and CloudZero (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for OpenTelemetry instrumentation, unified LGTM/OpenObserve stacks, globally federated Prometheus storage (Thanos, VictoriaMetrics, Mimir), SQL-based multi-cloud asset querying (Steampipe, CloudQuery), and open FinOps cost observability (OpenCost, OptScale, CostScope) — ideal for SREs, platform engineers, and FinOps architects building vendor-independent observability stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Multi-Cloud Monitoring](https://dynatrace.com)**  
  AI-powered full-stack observability platform offering Davis causal AI root-cause analysis, automated discovery, and telemetry across AWS, Azure, GCP, and Kubernetes.

- **[Datadog](https://datadoghq.com)**  
  Unified cloud-scale monitoring and security platform combining infrastructure metrics, APM traces, log management, RUM, and cloud cost management across 800+ integrations.

- **[New Relic](https://newrelic.com)**  
  All-in-one observability platform unifying APM, infrastructure monitoring, browser/mobile RUM, logs, and AI/LLM telemetry across multi-cloud environments.

- **[Grafana Cloud](https://grafana.com)**  
  Composable managed observability stack powered by Grafana, Prometheus/Mimir, Loki, Tempo, and Pyroscope with native multi-cloud dashboards.

- **[LogicMonitor](https://logicmonitor.com)**  
  Hybrid and multi-cloud infrastructure observability platform delivering automated topology mapping, AIOps alerting, and cloud/on-prem visibility.

- **[Splunk Observability Cloud](https://splunk.com)**  
  Enterprise real-time telemetry, log analytics, and OpenTelemetry-native APM suite built for high-cardinality multi-cloud environments.

- **[Sumo Logic](https://sumologic.com)**  
  Cloud-native log analytics, infrastructure monitoring, and cloud SIEM platform delivering real-time operational and security intelligence across clouds.

- **[VMware Tanzu CloudHealth](https://vmware.com)**  
  Enterprise multi-cloud FinOps, governance, and cost visibility platform optimizing spend, utilization, and compliance across AWS, Azure, and GCP.

- **[Vantage](https://vantage.sh)**  
  Modern cloud cost observability and FinOps platform unifying spend analytics, unit costs, and automated savings recommendations across cloud and SaaS providers.

- **[CloudZero](https://cloudzero.com)**  
  Cloud cost intelligence platform correlating engineering telemetry with multi-cloud billing data to surface cost per customer, feature, and team.

## Open-Source GitHub Projects

- **[OpenTelemetry](https://github.com/open-telemetry)**  
  CNCF vendor-neutral standard and collector framework unifying metrics, logs, traces, and profiling collection across multi-cloud applications and infrastructure.

- **[OpenObserve](https://github.com/openobserve/openobserve)**  
  High-performance open-source observability platform for logs, metrics, traces, RUM, SLOs, and LLM telemetry backed by Parquet and S3-native storage.

- **[SigNoz](https://github.com)**  
  OpenTelemetry-native full-stack APM and observability suite powered by ClickHouse unifying traces, metrics, logs, and exceptions in a single UI.

- **[Grafana](https://github.com)**  
  Industry-standard open-source visualization and alerting platform querying Prometheus, Loki, Tempo, CloudWatch, Azure Monitor, and Cloud Monitoring in one pane.

- **[Prometheus](https://github.com)**  
  CNCF graduated time-series monitoring system and PromQL query engine powering cloud-native infrastructure and Kubernetes metrics collection.

- **[Thanos](https://github.com/thanos-io/thanos)**  
  CNCF project extending Prometheus with global multi-cluster query federation, unlimited object-storage retention (S3/GCS/Azure), and downsampling.

- **[Grafana Mimir](https://github.com)**  
  Horizontally scalable, multi-tenant, long-term time-series database providing global PromQL views across multi-cloud Prometheus deployments.

- **[VictoriaMetrics](https://github.com)**  
  Fast, resource-efficient open-source time-series database and monitoring solution engineered for high-cardinality multi-cloud metrics ingestion.

- **[Grafana Loki](https://github.com)**  
  Horizontally scalable, multi-tenant log aggregation system indexing only metadata labels and storing compressed log chunks in cloud object storage.

- **[Grafana Tempo](https://github.com)**  
  High-scale distributed tracing backend requiring only object storage (S3, GCS, Azure Blob) and integrating natively with OpenTelemetry and Jaeger.

- **[Jaeger](https://github.com/jaegertracing/jaeger)**  
  CNCF graduated end-to-end distributed tracing platform for monitoring microservices latency, root-cause bottlenecks, and service dependencies.

- **[Vector](https://github.com)**  
  High-performance, memory-safe Rust observability data pipeline for collecting, transforming, and routing logs and metrics across multi-cloud sinks.

- **[OpenCost](https://github.com)**  
  CNCF open-source FinOps cost monitoring engine providing real-time Kubernetes and multi-cloud cost allocation metrics exported to Prometheus.

- **[Hystax OptScale](https://github.com/hystax/optscale)**  
  Apache 2.0 open-source FinOps and multi-cloud cost optimization platform supporting AWS, Azure, GCP, Alibaba Cloud, and Kubernetes.

- **[CostScope](https://github.com/costscope/costscope)**  
  Open-source FinOps data plane normalizing AWS, Azure, and GCP billing into the FOCUS 1.2 schema with Prometheus/OpenTelemetry metrics and GPU energy tracking.

- **[Steampipe](https://github.com)**  
  Open-source zero-ETL SQL engine enabling real-time multi-cloud asset inventory, configuration drift, and security posture queries across AWS, GCP, Azure, and Kubernetes.

- **[CloudQuery](https://github.com)**  
  High-performance open-source ELT framework syncing multi-cloud infrastructure configuration and billing metadata into PostgreSQL, ClickHouse, or DuckDB.

- **[OneUptime](https://github.com/oneuptime/oneuptime)**  
  Complete open-source observability, synthetic uptime monitoring, status page, and on-call incident response platform with MCP server support.

### Additional Strong Open-Source Options

- **[Komiser](https://github.com)** for unified multi-cloud resource inventory, governance views, and cost tracking across AWS, Azure, GCP, and DigitalOcean.
- **[Kubeshark](https://github.com)** for eBPF-powered Kubernetes L4/L7 network observability, TLS decryption, and MCP AI querying.
- **[Kepler](https://github.com)** for eBPF-based Kubernetes and multi-cloud workload energy and carbon footprint observability.
- **[Project Koku](https://github.com)** for sovereign and hybrid-cloud FinOps metering across AWS, Azure, GCP, and OpenShift/Kubernetes.
- **[Uptrace](https://github.com)** and **[HyperDX](https://github.com)** for ClickHouse-backed OpenTelemetry APM, session replay, and log correlation.

**Frameworks for building custom systems**: Combine **OpenTelemetry Collector** and **Vector** with **Grafana + Mimir + Loki + Tempo** (or **OpenObserve / SigNoz**), **OpenCost / OptScale**, and **Steampipe** for a complete, unified multi-cloud technical and FinOps observability stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-cloud observability pipelines ingesting production logs, traces, and billing exports must scrub PII/credentials and comply with GDPR, HIPAA, SOC 2, and regional data residency rules.
- Self-hosted open-source observability clusters require proper retention policies, object-storage lifecycle rules, cardinality limits, and RBAC authentication.

---

**Made for site reliability engineers (SREs), platform architects, FinOps practitioners, and open-source builders.**  
Let's make multi-cloud observability and cost intelligence more open, unified, and transparent.
