# Awesome-Multi-Cloud-Observability

## Top Multi-Cloud Observability Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Full-Stack Telemetry (Metrics, Logs, Traces, Profiling), Multi-Cloud Infrastructure Monitoring & Cloud Cost / FinOps Observability*

**Last updated: December 2026**

---

<p align="center">
  <img src="assets/banner.svg" alt="Multi-Cloud Observability Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Multi-Cloud-Observability?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Multi-Cloud-Observability?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Multi-Cloud-Observability?style=flat-square&logo=github&color=green" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Multi-Cloud-Observability?style=flat-square&color=orange" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square"/></a>
</p>

---

## 📈 Sector Overview & Market Dynamics

The **multi-cloud observability market** is estimated at **$15–20B+ ARR (2024)** spanning APM, infrastructure monitoring, log management, distributed tracing, and FinOps cost intelligence. The sector is **moderately concentrated** — the top 5 vendors (Datadog, Dynatrace, New Relic, Grafana Labs, Splunk) command ~60%+ market share, but a vibrant open-source ecosystem (OpenTelemetry, Grafana stack, SigNoz, OpenObserve) and specialized FinOps players (Vantage, CloudZero, OpenCost) prevent winner-take-all dynamics. Enterprises increasingly adopt **hybrid stacks**: commercial SaaS for core APM + open-source for cost-sensitive high-volume telemetry (logs/metrics) and FinOps.

---

## 🏢 SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|-------------------|----------------------------------|-------------|
| **[Datadog](https://datadoghq.com)** | $15/host/mo (Infrastructure) • $31/host/mo (APM) • $0.10/GB logs • $50/mo/user (RUM) | **14-day free trial** (full platform); **Free tier**: 5 hosts, 1M custom metrics, 1GB logs/mo forever | **$1.8B ARR (FY24)** • ~$45B market cap | Unified cloud-scale monitoring & security platform combining infrastructure metrics, APM traces, log management, RUM, and cloud cost management across 800+ integrations. |
| **[Dynatrace](https://dynatrace.com)** | $0.08/host/hr (~$58/host/mo) Full-Stack • $0.04/host/hr Infrastructure-only • Custom for enterprise | **15-day free trial** (full platform); **Free tier**: Up to 8 hosts, 100GB logs/mo, 100k traces/mo forever | **$1.4B ARR (FY24)** • ~$18B market cap | AI-powered full-stack observability with Davis causal AI root-cause analysis, automated discovery, and telemetry across AWS, Azure, GCP, and Kubernetes. |
| **[New Relic](https://newrelic.com)** | $0.25/GB data ingest (pay-as-you-go) • $49/user/mo (Pro) • $99/user/mo (Enterprise) | **Free tier forever**: 100 GB/mo data ingest, 1 FTE user, unlimited queries, 13-month retention | **$1.0B ARR (FY24)** • ~$8B market cap | All-in-one observability unifying APM, infrastructure, browser/mobile RUM, logs, and AI/LLM telemetry across multi-cloud environments. |
| **[Grafana Cloud](https://grafana.com)** | **Free**: 10k series, 50 GB logs, 50 GB traces • **Pro**: $49/user/mo + $0.10/GB logs, $0.50/GB traces • **Advanced**: $199/user/mo | **Generous free tier forever**: 10k Prometheus series, 50 GB logs, 50 GB traces, 500VUh k6, 10k profiles | **~$300M ARR (est. 2024)** • ~$6B valuation (2024) | Composable managed observability stack powered by Grafana, Prometheus/Mimir, Loki, Tempo, Pyroscope with native multi-cloud dashboards. |
| **[Splunk Observability Cloud](https://splunk.com)** | $60/host/mo (Infrastructure) • $55/host/mo (APM) • $2.50/GB logs (Cloud) | **14-day free trial**; **Free tier**: 500 MB/day logs, 1 host Infrastructure, limited APM | **~$4B ARR (Observability + Security)** • Part of Cisco ($150B+) | Enterprise real-time telemetry, log analytics, and OpenTelemetry-native APM built for high-cardinality multi-cloud environments. |
| **[Sumo Logic](https://sumologic.com)** | $108/GB/mo (Logs) • $2.50/host/day (Metrics) • Custom enterprise | **30-day free trial**; **Free tier**: 500 MB/day logs, 1.5M metrics/day, 3-day retention | **~$350M ARR (FY24)** • Acquired by Francisco Partners ($1.7B) | Cloud-native log analytics, infrastructure monitoring, and cloud SIEM delivering real-time operational & security intelligence across clouds. |
| **[LogicMonitor](https://logicmonitor.com)** | ~$15–25/device/mo (custom quote) • LM Envision platform pricing | **14-day free trial**; No permanent free tier | **~$300M ARR (est.)** • ~$1.3B valuation (2021) | Hybrid & multi-cloud infrastructure observability with automated topology mapping, AIOps alerting, and cloud/on-prem visibility. |
| **[VMware Tanzu CloudHealth](https://vmware.com)** | Custom enterprise pricing (typically 1–2% of cloud spend) | **30-day free trial**; No permanent free tier | Part of **VMware/Broadcom** ($40B+ revenue) | Enterprise multi-cloud FinOps, governance, and cost visibility optimizing spend, utilization, and compliance across AWS, Azure, GCP. |
| **[Vantage](https://vantage.sh)** | **Free**: Up to $100k/mo cloud spend • **Pro**: $500/mo + 0.5% of spend >$100k • **Enterprise**: Custom | **Free tier forever**: Up to $100k/mo cloud spend, unlimited users, 13-month retention | **~$20M ARR (est.)** • ~$200M valuation (2023) | Modern cloud cost observability & FinOps platform unifying spend analytics, unit costs, and automated savings across cloud & SaaS. |
| **[CloudZero](https://cloudzero.com)** | Custom (typically $2–5k/mo starting) • ~1% of cloud spend | **14-day free trial**; No permanent free tier | **~$50M ARR (est.)** • ~$500M valuation (2022) | Cloud cost intelligence correlating engineering telemetry with multi-cloud billing to surface cost per customer, feature, and team. |

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Grafana](https://github.com/grafana/grafana)** | [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=social)](https://github.com/grafana/grafana/stargazers) | Industry-standard open-source visualization & alerting platform querying Prometheus, Loki, Tempo, CloudWatch, Azure Monitor, Cloud Monitoring in one pane. |
| **[Prometheus](https://github.com/prometheus/prometheus)** | [![Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social)](https://github.com/prometheus/prometheus/stargazers) | CNCF graduated time-series monitoring system and PromQL query engine powering cloud-native infrastructure & Kubernetes metrics collection. |
| **[SigNoz](https://github.com/SigNoz/signoz)** | [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social)](https://github.com/SigNoz/signoz/stargazers) | OpenTelemetry-native full-stack APM & observability suite powered by ClickHouse unifying traces, metrics, logs, and exceptions in a single UI. |
| **[Loki](https://github.com/grafana/loki)** | [![Stars](https://img.shields.io/github/stars/grafana/loki?style=social)](https://github.com/grafana/loki/stargazers) | Horizontally scalable, multi-tenant log aggregation system indexing only metadata labels, storing compressed chunks in cloud object storage. |
| **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** | [![Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers) | Fast, resource-efficient open-source time-series database & monitoring solution engineered for high-cardinality multi-cloud metrics ingestion. |
| **[Jaeger](https://github.com/jaegertracing/jaeger)** | [![Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social)](https://github.com/jaegertracing/jaeger/stargazers) | CNCF graduated end-to-end distributed tracing platform for monitoring microservices latency, root-cause bottlenecks, and service dependencies. |
| **[Vector](https://github.com/vectordotdev/vector)** | [![Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social)](https://github.com/vectordotdev/vector/stargazers) | High-performance, memory-safe Rust observability data pipeline for collecting, transforming, and routing logs/metrics across multi-cloud sinks. |
| **[OpenObserve](https://github.com/openobserve/openobserve)** | [![Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social)](https://github.com/openobserve/openobserve/stargazers) | High-performance open-source observability platform for logs, metrics, traces, RUM, SLOs, and LLM telemetry backed by Parquet & S3-native storage. |
| **[Thanos](https://github.com/thanos-io/thanos)** | [![Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social)](https://github.com/thanos-io/thanos/stargazers) | CNCF project extending Prometheus with global multi-cluster query federation, unlimited object-storage retention (S3/GCS/Azure), and downsampling. |
| **[HyperDX](https://github.com/hyperdxio/hyperdx)** | [![Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social)](https://github.com/hyperdxio/hyperdx/stargazers) | ClickHouse-backed OpenTelemetry APM with session replay, log correlation, and error tracking — open-source Datadog alternative. |
| **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | CNCF vendor-neutral collector framework unifying metrics, logs, traces, and profiling collection across multi-cloud apps & infrastructure. |
| **[Tempo](https://github.com/grafana/tempo)** | [![Stars](https://img.shields.io/github/stars/grafana/tempo?style=social)](https://github.com/grafana/tempo/stargazers) | High-scale distributed tracing backend requiring only object storage (S3, GCS, Azure Blob) integrating natively with OpenTelemetry & Jaeger. |
| **[Steampipe](https://github.com/turbot/steampipe)** | [![Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social)](https://github.com/turbot/steampipe/stargazers) | Zero-ETL SQL engine enabling real-time multi-cloud asset inventory, configuration drift, and security posture queries across AWS, GCP, Azure, K8s. |
| **[Mimir](https://github.com/grafana/mimir)** | [![Stars](https://img.shields.io/github/stars/grafana/mimir?style=social)](https://github.com/grafana/mimir/stargazers) | Horizontally scalable, multi-tenant, long-term time-series DB providing global PromQL views across multi-cloud Prometheus deployments. |
| **[OneUptime](https://github.com/oneuptime/oneuptime)** | [![Stars](https://img.shields.io/github/stars/oneuptime/oneuptime?style=social)](https://github.com/oneuptime/oneuptime/stargazers) | Complete open-source observability, synthetic uptime monitoring, status page, and on-call incident response platform with MCP server support. |
| **[CloudQuery](https://github.com/cloudquery/cloudquery)** | [![Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social)](https://github.com/cloudquery/cloudquery/stargazers) | High-performance ELT framework syncing multi-cloud infrastructure config & billing metadata into PostgreSQL, ClickHouse, or DuckDB. |
| **[Uptrace](https://github.com/uptrace/uptrace)** | [![Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social)](https://github.com/uptrace/uptrace/stargazers) | ClickHouse-backed OpenTelemetry APM with distributed tracing, metrics, logs, and session replay — open-source DataDog alternative. |
| **[OpenCost](https://github.com/opencost/opencost)** | [![Stars](https://img.shields.io/github/stars/opencost/opencost?style=social)](https://github.com/opencost/opencost/stargazers) | CNCF open-source FinOps cost monitoring engine providing real-time Kubernetes & multi-cloud cost allocation metrics exported to Prometheus. |
| **[Kubeshark](https://github.com/kubeshark/kubeshark)** | [![Stars](https://img.shields.io/github/stars/kubeshark/kubeshark?style=social)](https://github.com/kubeshark/kubeshark/stargazers) | eBPF-powered Kubernetes L4/L7 network observability, TLS decryption, and MCP AI querying for deep packet inspection. |
| **[Komiser](https://github.com/mlabouardy/komiser)** | [![Stars](https://img.shields.io/github/stars/mlabouardy/komiser?style=social)](https://github.com/mlabouardy/komiser/stargazers) | Unified multi-cloud resource inventory, governance views, and cost tracking across AWS, Azure, GCP, and DigitalOcean. |
| **[Hystax OptScale](https://github.com/hystax/optscale)** | [![Stars](https://img.shields.io/github/stars/hystax/optscale?style=social)](https://github.com/hystax/optscale/stargazers) | Apache 2.0 open-source FinOps & multi-cloud cost optimization platform supporting AWS, Azure, GCP, Alibaba Cloud, and Kubernetes. |
| **[Kepler](https://github.com/sustainable-computing-io/kepler)** | [![Stars](https://img.shields.io/github/stars/sustainable-computing-io/kepler?style=social)](https://github.com/sustainable-computing-io/kepler/stargazers) | eBPF-based Kubernetes & multi-cloud workload energy and carbon footprint observability for sustainable computing. |
| **[CostScope](https://github.com/costscope/costscope)** | [![Stars](https://img.shields.io/github/stars/costscope/costscope?style=social)](https://github.com/costscope/costscope/stargazers) | Open-source FinOps data plane normalizing AWS, Azure, GCP billing into FOCUS 1.2 schema with Prometheus/OpenTelemetry metrics & GPU energy tracking. |
| **[Project Koku](https://github.com/project-koku/koku)** | [![Stars](https://img.shields.io/github/stars/project-koku/koku?style=social)](https://github.com/project-koku/koku/stargazers) | Sovereign & hybrid-cloud FinOps metering across AWS, Azure, GCP, and OpenShift/Kubernetes with detailed cost allocation. |

### 📦 Additional Strong Open-Source Options

- **[OpenTelemetry](https://github.com/open-telemetry)** — CNCF vendor-neutral standard for instrumentation, collection, and export of telemetry data.
- **[Grafana Pyroscope](https://github.com/grafana/pyroscope)** — Continuous profiling platform for CPU, memory, GPU, and custom profiles.
- **[Grafana Phlare](https://github.com/grafana/phlare)** — Horizontally scalable, multi-tenant profile storage backend for continuous profiling.
- **[Quickwit](https://github.com/quickwit-oss/quickwit)** — Cloud-native search engine for log management & analytics on object storage.
- **[Parca](https://github.com/parca-dev/parca)** — Continuous profiling for infrastructure & applications with eBPF and native Go/Rust/Python profilers.
- **[Odigos](https://github.com/odigos-io/odigos)** — OpenTelemetry-based auto-instrumentation for distributed tracing without code changes.
- **[Grafana Beyla](https://github.com/grafana/beyla)** — eBPF-based auto-instrumentation for Go, Python, Java, Node.js, and more.

---

## 🛠️ Frameworks for Building Custom Systems

Combine **OpenTelemetry Collector** and **Vector** with **Grafana + Mimir + Loki + Tempo** (or **OpenObserve / SigNoz**), **OpenCost / OptScale**, and **Steampipe** for a complete, unified multi-cloud technical and FinOps observability stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚖️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-cloud observability pipelines ingesting production logs, traces, and billing exports must scrub PII/credentials and comply with GDPR, HIPAA, SOC 2, and regional data residency rules.
- Self-hosted open-source observability clusters require proper retention policies, object-storage lifecycle rules, cardinality limits, and RBAC authentication.

---

<p align="center">
  Made for <strong>site reliability engineers (SREs), platform architects, FinOps practitioners, and open-source builders.</strong><br/>
  Let's make multi-cloud observability and cost intelligence more open, unified, and transparent. 🚀
</p>

---

## 💖 Support

Thank you for using **Awesome-Multi-Cloud-Observability**! If this curated list helps you discover tools, make decisions, or build better observability stacks, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list fresh, comprehensive, and useful for the community!

---

## 📊 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Multi-Cloud-Observability&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Multi-Cloud-Observability&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multi-Cloud-Observability&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multi-Cloud-Observability&type=date&legend=top-left)
