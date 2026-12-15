### Hi there 👋

**Senior Platform / DevOps & SRE Engineer · Multi-Cloud (Azure, AWS) & Kubernetes**

I design and operate resilient, multi-tenant Kubernetes platforms and critical database fleets in regulated corporate environments.
My focus is GitOps delivery, edge and supply-chain security, zero-downtime migrations, and AI-driven reliability tooling.
I reduce attack surface and operational risk without slowing down product engineering teams.

---

## Core Stack & Architecture

- **Cloud & Infrastructure:** Azure (AKS, App Gateway WAF v2, Firewall, Key Vault, Landing Zones), AWS (EKS, EC2/Auto Scaling, IAM, S3, CloudFormation, CodeBuild)
- **Kubernetes & GitOps:** AKS, EKS, ArgoCD, FluxCD, Helm, CNI Overlay, Workload Identity, PDB/HPA, GitHub Actions, Buildah
- **IaC & Governance:** Terraform, Bicep, CloudFormation, signed commits, immutable images, branch protection
- **Security & Identity:** Azure Key Vault + External Secrets Operator, OIDC/SSO (Dex, Keycloak), WAF path-based policies, Wiz, Snyk, runtime protection
- **Data & Messaging:** Oracle 19c (Data Guard, AWR/ASH, SQL tuning), Azure SQL Server, PostgreSQL, Cosmos DB, Valkey/Redis (Sentinel), Kafka, RabbitMQ, Elasticsearch, Snowflake
- **Observability & SRE:** Datadog (Operator, APM, logs, SLO alerting), Azure Log Analytics (KQL), CloudWatch, deep root-cause analysis (RCA)
- **Languages & Scripting:** Python, Bash, PL/SQL, YAML/Helm/Jinja, Node.js, Go, Rust

---

## Technical Highlights

- **AI Agents & Secure Tooling for Database Reliability:** Built a producer/worker architecture (Redis queue on Kubernetes via GitOps) using LLM agents to analyze PL/SQL execution plans and detect performance anomalies across an Oracle fleet. Designed an MCP-based read-only gateway for production support with rate limiting, query guardrails, and full audit trails.
- **Zero-Downtime Migrations & Restricted Landing Zones:** Re-architected Kubernetes clusters for constrained network topologies (non-contiguous IP blocks, forced central firewall egress) using CNI Overlay. Led wave-based production database migrations, reconciling declarative GitOps configs and secrets across clusters.
- **Edge Standardization & Secret Management:** Replaced exposed Ingress sprawl with a centralized WAF v2 edge pattern using path-based policies and versioned allowlists. Eliminated manual secrets by enforcing declarative Key Vault + External Secrets Operator with Workload Identity.
- **Deep Root-Cause Analysis & Production Resilience:** Resolved complex production incidents including path-MTU TLS black holes, Redis Sentinel quorum failures, PDB rollout blocks, subnet IP exhaustion, and Kafka per-partition consumer bottlenecks.

---

## Contact

- **LinkedIn:** [https://www.linkedin.com/in/vinuscorrea/](https://www.linkedin.com/in/vinuscorrea/)
- **Email:** contact@viniciuscorrea.cloud
