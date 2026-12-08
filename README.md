

---

### 🤖 AI Infrastructure & Agentic Systems (Dec 2026)

Production work — not labs, not courses.

- **AI coding agent on live Terraform repo** — agent proposes infrastructure changes; pipeline gates every proposal with `terraform fmt -check`, `terraform validate`, and `trivy config` before merge.
- **Local-model incident-summary pipeline** — pre-inference regex redaction of PII, structured JSON output with required fields, and evidence grounding; identified and documented a prompt-injection attempt in a production log line.
- **Python ops agent in production** — tool definitions, sandboxed execution, human-approval gate, step budget, kill switch, and a JSONL audit log of every action; validated against a 6-case evaluation suite.
- **`stdio` MCP server (`pg-health`)** — connects Claude Code to a live PostgreSQL database with three read-only diagnostic tools (`long_running_queries`, `blocking_locks`, `table_stats`); three layered read-only controls: dedicated `mcp_reader` role + `pg_monitor`, session-level `default_transaction_read_only`, and a 5-second statement timeout.
- **Production RAG pipeline on PostgreSQL + `pgvector`** — `nomic-embed-text` embeddings with task-prefix strategy, 97 chunks across 6 Markdown runbooks, local inference at temperature 0, row-level security on the `chunks` table for permission-aware retrieval; 100% retrieval hit rate on a blind eval set (6/6).

---

### 🛠️ Skills & Tools

**Cloud & Infrastructure**
AWS (EC2, RDS, S3, Lambda, CloudWatch, IAM, VPC) · GCP · OCI · VMware vSphere · Nutanix · Terraform · Ansible · Packer · K8s / K3s / NKP (DKP) · Docker

**Observability & SRE**
Datadog · Grafana · PagerDuty · Prometheus · SLO/SLI design · Incident response

**CI/CD & Automation**
GitLab CI · Jenkins · GitHub Actions · ArgoCD · Helm

**Databases**
Oracle DBA (10g–19c) · PostgreSQL · MySQL · RDS · pgvector

**Languages & Scripting**
Python · Bash · SQL · YAML · HCL

---

### 📌 Featured Projects

**AI-Reviewed Terraform Pipeline**
An AI coding agent proposes Terraform changes; a CI pipeline runs `fmt`, `validate`, and `trivy config` on every proposal; a person approves before merge. The agent never pushes — it opens a PR.

**Serverless Image Processing — AWS**
S3 → Lambda → Rekognition pipeline: event-driven, IAM least-privilege, structured CloudWatch logs, dead-letter queue for failures.

**K3s World Cup 2026 Monitoring Stack**
Lightweight K3s cluster running Prometheus + Grafana + Alertmanager with dashboards and alerts for a live event monitoring use case.

---

### 📜 Certifications & Training

- AWS Certified Solutions Architect – Associate *(in progress, 2026)*
- Oracle Database 11g Administrator Certified Associate
- ITIL v3 Foundation

---

### 📈 Career Timeline

| Period | Role | Company |
|---|---|---|
| 2024 – 2025 | Senior Automation Engineer | Petco |
| 2023 – 2024 | Senior DevOps Engineer | FICO |
| 2022 – 2023 | DevOps / SRE Engineer | BlackLine |
| 2021 – 2022 | Cloud Engineer | SAP |
| 2009 – 2021 | Oracle DBA → Technical Leader | Oracle, Nextiva, HCL, T-Systems, Foxconn, HP |

---

<p align="center">
  <i>Rules set the risk. A person approves the change.</i>
</p>
