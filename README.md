<!-- PROFILE README - Getsuga01 -->

<div align="center">
  <a href="https://github.com/Getsuga01">
    <img src="https://raw.githubusercontent.com/Getsuga01/Getsuga01/main/assets/banner.gif" width="100%" alt="GETSUGA01 - Senior Backend Engineer">
  </a>
</div>

<div align="center">
  <img alt="Typing SVG" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=3000&pause=1000&color=4FC08D&center=true&vCenter=true&width=1000&height=50&lines=Senior+Backend+Engineer;Distributed+Systems+%7C+Platform+Engineering;AI%2FML+Production+Systems;Building+Production-Grade+Software" />
</div>

<br>

<div align="center">
  <a href="https://github.com/Getsuga01?tab=repositories">
    <img alt="GitHub Repos" src="https://img.shields.io/badge/GITHUB-GETSUGA01-1B1C21?style=for-the-badge&logo=github&labelColor=0D1117">
  </a>
  <a href="https://www.linkedin.com/in/getsuga01/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&labelColor=0D1117">
  </a>
  <img alt="Profile Views" src="https://komarev.com/ghpvc/?username=Getsuga01&label=VIEWS&color=4FC08D&style=for-the-badge&labelColor=0D1117">
</div>

---

## 🚀 **Top Projects (15 Production-Grade Systems)**

| # | Project | Stack | Description |
|---|---------|-------|-------------|
| **1** | [**order-orchestration**](https://github.com/Getsuga01/order-orchestration) | Java 21, Spring Boot 3, Kafka, PostgreSQL | Distributed saga, outbox pattern, idempotency, circuit breaker, distributed tracing |
| **2** | [**api-gateway-platform**](https://github.com/Getsuga01/api-gateway-platform) | .NET 9, Minimal APIs, MediatR, Polly | JWT/API Key auth, rate limiting, OpenAPI v1/v2, resilience, observability |
| **3** | [**rag-assistant**](https://github.com/Getsuga01/rag-assistant) | Python 3.11, FastAPI, pgvector, Ollama | RAG with guardrails, golden-set eval, cost tracking, quotas, human-in-the-loop |
| **4** | [**telemetry-pipeline**](https://github.com/Getsuga01/telemetry-pipeline) | Go 1.26, Redis Streams, Prometheus | High-throughput ingestion, backpressure, tumbling windows, Z-score/EWMA anomaly detection, k6 |
| **5** | [**delivery-platform**](https://github.com/Getsuga01/delivery-platform) | OpenTofu, Helm, ArgoCD, OPA | Kind clusters, GitOps, observability stack (OTel/Prom/Grafana/Loki/Tempo), policy-as-code |
| **6** | [**radar-cnpj-alfa**](https://github.com/Getsuga01/radar-cnpj-alfa) | Python 3.11, FastAPI, ClickHouse | CNPJ detection in code/CSV/SQL, multi-detector, metrics, CLI |
| **7** | [**previsao-atraso**](https://github.com/Getsuga01/previsao-atraso) | Python 3.11, LightGBM, Prefect, SQLite | ML pipeline with temporal split, feature store, MLflow, serving API |
| **8** | [**tira-duvidas**](https://github.com/Getsuga01/tira-duvidas) | Python 3.11, FastAPI, LangGraph | QA agent with RAG, evaluation, MCP tools |
| **9** | [**notacerta**](https://github.com/Getsuga01/notacerta) | Python 3.11, FastAPI | NF-e validation service, rule engine |
| **10** | [**ponte**](https://github.com/Getsuga01/ponte) | Python 3.11, FastAPI | ERP/CRM sync service, event-driven |
| **11** | [**assistente-contas-pagar**](https://github.com/Getsuga01/assistente-contas-pagar) | Python 3.11, LangGraph, MCP | NF-e/boleto processing, human approval, Langfuse, RAGAS |
| **12** | [**erp-data-platform**](https://github.com/Getsuga01/erp-data-platform) | TypeScript, ETL, SQLite, MCP | Star schema, text-to-SQL copilot, LGPD/DSAR, data quality gates |
| **13** | [**erp-campo**](https://github.com/Getsuga01/erp-campo) | Python, Oracle, Dead-letter queue | Campo→ERP integration, reconciliation dashboard, simulator ⭐ |
| **14** | [**techfix-erp**](https://github.com/Getsuga01/techfix-erp) | TypeScript, React, FSM, RBAC | Electronics repair ERP, PDF reports, service management |
| **15** | [**agent-skills-catalog**](https://github.com/Getsuga01/agent-skills-catalog) | JavaScript, MCP, OpenCode | 341 skills, 13 AI agents, skill catalog for developers |

---

## 🏗️ **Architecture Highlights**

### Cross-Cutting Concerns (All Projects)
- **Observability**: OpenTelemetry (traces + metrics), W3C TraceContext, structured JSON logging
- **Security**: No secrets in code, dependency scanning (Dependabot + pip-audit/govulncheck), input validation
- **Testing**: Unit, integration, contract tests; CI gates on every PR
- **Documentation**: ADRs for every significant decision, OpenAPI specs, runbooks
- **CI/CD**: GitHub Actions with lint, test, build, security scan, deploy preview

### Technology Matrix

| Concern | Order Orch. | API Gateway | RAG Assistant | Telemetry | Delivery | Radar CNPJ | Previsão | Tira Dúvidas | NotaCerta | Ponte | Contas Pagar |
|---------|-------------|-------------|---------------|-----------|----------|------------|----------|--------------|-----------|-------|--------------|
| **Language** | Java 21 | .NET 9 | Python 3.11 | Go 1.26 | HCL/Terraform | Python 3.11 | Python 3.11 | Python 3.11 | Python 3.11 | Python 3.11 | Python 3.11 |
| **Framework** | Spring Boot 3 | ASP.NET Core | FastAPI | Go stdlib | OpenTofu/Helm | FastAPI | LightGBM/Prefect | LangGraph | FastAPI | FastAPI | LangGraph |
| **Messaging** | Kafka | MediatR | In-process | Redis Streams | GitOps/ArgoCD | N/A | Prefect | In-process | HTTP | HTTP | In-process |
| **Database** | PostgreSQL | EF Core ready | PostgreSQL + pgvector | TimescaleDB | N/A | ClickHouse | SQLite | PostgreSQL | PostgreSQL | PostgreSQL | PostgreSQL |
| **Tracing** | OTel Java | OTel .NET | OTel Python | OTel Go | OTel Collector | OTel Python | OTel Python | OTel Python | OTel Python | OTel Python | OTel Python |
| **Testing** | JUnit 5, ArchUnit | xUnit, Testcontainers | pytest, pytest-asyncio | testify, k6 | conftest, helm unittest | pytest | pytest | pytest | pytest | pytest | pytest |

---

## 📊 **GitHub Stats**

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Getsuga01&show_icons=true&hide_border=true&rank_icon=github&bg_color=0D1117&title_color=4FC08D&text_color=C9D1D9&icon_color=4FC08D&include_all_commits=true&count_private=true" />
    <img height="180" src="https://github-readme-stats.vercel.app/api?username=Getsuga01&show_icons=true&hide_border=true&rank_icon=github&bg_color=FFFFFF&title_color=0D1117&text_color=24292E&icon_color=4FC08D&include_all_commits=true&count_private=true" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Getsuga01&hide_border=true&background=0D1117&stroke=21262D&ring=4FC08D&fire=4FC08D&currStreakNum=4FC08D&currStreakLabel=4FC08D&sideNums=C9D1D9&sideLabels=8B949E" />
    <img height="180" src="https://streak-stats.demolab.com?user=Getsuga01&hide_border=true&background=FFFFFF&stroke=E1E4E8&ring=4FC08D&fire=4FC08D&currStreakNum=4FC08D&currStreakLabel=4FC08D&sideNums=24292E&sideLabels=6A737D" />
  </picture>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Getsuga01&layout=compact&hide_border=true&bg_color=0D1117&title_color=4FC08D&text_color=C9D1D9" />
    <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Getsuga01&layout=compact&hide_border=true&bg_color=FFFFFF&title_color=0D1117&text_color=24292E" />
  </picture>
</div>

---

## 🛠️ **Toolkit**

<div align="center">

**Languages & Runtimes**
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">

**Frameworks & Libraries**
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot">
<img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=asp.net&logoColor=white" alt="ASP.NET Core">
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph">
<img src="https://img.shields.io/badge/LightGBM-FF6F00?style=for-the-badge&logo=lightgbm&logoColor=white" alt="LightGBM">

**Infrastructure & Platform**
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/OpenTofu-844FBA?style=for-the-badge&logo=opentofu&logoColor=white" alt="OpenTofu">
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argocd&logoColor=white" alt="ArgoCD">
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">

**Observability & Data**
<img src="https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry">
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/ClickHouse-FFCC00?style=for-the-badge&logo=clickhouse&logoColor=black" alt="ClickHouse">
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white" alt="Kafka">

**AI/ML & Tools**
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow">
<img src="https://img.shields.io/badge/Prefect-141B41?style=for-the-badge&logo=prefect&logoColor=white" alt="Prefect">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/Langfuse-FF6B6B?style=for-the-badge&logo=langfuse&logoColor=white" alt="Langfuse">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" alt="GitHub Actions">

</div>

---

## 📈 **Contribution Graph**

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghchart.rshah.org/4FC08D/Getsuga01" />
    <img alt="Contribution graph" width="100%" src="https://ghchart.rshah.org/2F80ED/Getsuga01" />
  </picture>
</div>

---

## 📫 **Connect**

<div align="center">
  <a href="https://github.com/Getsuga01">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="https://www.linkedin.com/in/getsuga01/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:getsuga01@example.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</div>

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/Getsuga01">Getsuga01</a> — Senior Backend Engineer</sub>
  <br>
  <sub>Portfolio: <a href="https://github.com/Getsuga01/portfolio-senior-2026">github.com/Getsuga01/portfolio-senior-2026</a></sub>
</div>