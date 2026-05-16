# DevOps Toolchain

## Overview

A DevOps toolchain maps tools to each phase of the DevOps lifecycle. No single tool does everything — the goal is a well-integrated set of tools that automate the pipeline end-to-end.

---

## Full Toolchain by Phase

### 📋 Plan
| Tool | Type | Description |
|------|------|-------------|
| **Jira** | Issue tracking | Industry-standard agile project management |
| **GitHub Issues** | Issue tracking | Built into GitHub, great for smaller teams |
| **GitLab Issues** | Issue tracking | Integrated with GitLab CI/CD |
| **Trello** | Kanban board | Simple visual task tracking |
| **Azure DevOps Boards** | Agile planning | Microsoft's integrated planning tool |
| **Confluence** | Documentation | Wiki and knowledge base (pairs with Jira) |
| **Notion** | Documentation | Flexible wiki + project management |

---

### 💻 Code
| Tool | Type | Description |
|------|------|-------------|
| **Git** | Version control | The industry standard DVCS |
| **GitHub** | Code hosting | Largest platform, GitHub Actions CI/CD |
| **GitLab** | Code hosting | Self-hostable, built-in CI/CD |
| **Bitbucket** | Code hosting | Atlassian's platform, integrates with Jira |
| **VS Code** | IDE | Most popular editor with DevOps extensions |
| **SonarQube** | Code quality | Static analysis, code smell detection |
| **pre-commit** | Git hooks | Enforce standards before every commit |

---

### 🔨 Build
| Tool | Type | Description |
|------|------|-------------|
| **Maven** | Build tool | Java ecosystem standard |
| **Gradle** | Build tool | Flexible, used in Java/Android/Kotlin |
| **npm / yarn** | Build tool | Node.js package and build management |
| **Make** | Build tool | Classic Unix build automation |
| **Docker** | Containerization | Package apps with all dependencies |
| **Buildah** | Container build | Rootless Docker alternative |
| **Kaniko** | Container build | Build Docker images inside Kubernetes |
| **Nexus / Artifactory** | Artifact registry | Store and manage build artifacts |
| **Docker Hub / ECR / GCR** | Container registry | Store and distribute Docker images |

---

### 🧪 Test
| Tool | Type | Description |
|------|------|-------------|
| **JUnit** | Unit testing | Java unit testing framework |
| **pytest** | Unit testing | Python testing framework |
| **Jest** | Unit testing | JavaScript/Node.js testing |
| **Selenium** | E2E testing | Browser automation for web apps |
| **Playwright** | E2E testing | Modern browser testing (MS) |
| **Postman / Newman** | API testing | API functional testing |
| **k6 / Locust** | Load testing | Performance and stress testing |
| **OWASP ZAP** | Security testing | Dynamic application security testing (DAST) |
| **Snyk** | Security scanning | Dependency vulnerability scanning |
| **Trivy** | Container scanning | Docker image vulnerability scanning |

---

### 🚀 Release & Deploy
| Tool | Type | Description |
|------|------|-------------|
| **Jenkins** | CI/CD | Open source, highly extensible, self-hosted |
| **GitHub Actions** | CI/CD | Native to GitHub, YAML-based workflows |
| **GitLab CI/CD** | CI/CD | Integrated into GitLab |
| **CircleCI** | CI/CD | Cloud-native, fast pipelines |
| **ArgoCD** | GitOps CD | Kubernetes-native continuous delivery |
| **Flux** | GitOps CD | GitOps for Kubernetes |
| **Spinnaker** | CD | Multi-cloud continuous delivery at scale |
| **Helm** | K8s packaging | Kubernetes application package manager |
| **AWS CodeDeploy** | CD | AWS-native deployment automation |

---

### ⚙️ Infrastructure & Configuration
| Tool | Type | Description |
|------|------|-------------|
| **Terraform** | IaC | Provision cloud infrastructure with code |
| **AWS CloudFormation** | IaC | AWS-native infrastructure templates |
| **Pulumi** | IaC | IaC with real programming languages |
| **Ansible** | Config management | Agentless, YAML playbooks |
| **Chef** | Config management | Ruby-based, powerful policy enforcement |
| **Puppet** | Config management | Declarative, mature enterprise tool |
| **Packer** | Image building | Build machine images (AMIs, VM images) |

---

### 📦 Containers & Orchestration
| Tool | Type | Description |
|------|------|-------------|
| **Docker** | Containerization | Package and run applications in containers |
| **Kubernetes (K8s)** | Orchestration | Industry standard container orchestration |
| **Docker Compose** | Local orchestration | Multi-container local dev environments |
| **Minikube / kind** | Local K8s | Run Kubernetes locally for development |
| **AWS EKS** | Managed K8s | Kubernetes on AWS |
| **GKE** | Managed K8s | Kubernetes on Google Cloud |
| **AKS** | Managed K8s | Kubernetes on Azure |

---

### 📊 Monitor & Observe
| Tool | Type | Description |
|------|------|-------------|
| **Prometheus** | Metrics | Open source time-series metrics collection |
| **Grafana** | Visualization | Dashboards for Prometheus and other sources |
| **Datadog** | APM / Monitoring | Full-stack SaaS observability platform |
| **New Relic** | APM | Application performance monitoring |
| **Elasticsearch (ELK)** | Log management | Centralized log search and analysis |
| **Logstash** | Log pipeline | Collect, parse, transform logs |
| **Kibana** | Log visualization | UI for Elasticsearch |
| **Jaeger / Zipkin** | Distributed tracing | Trace requests across microservices |
| **PagerDuty** | Alerting | On-call management and incident response |
| **OpsGenie** | Alerting | Alerting and on-call scheduling |

---

## Tool Selection Tips

1. **Start small** – One CI/CD tool, one monitoring tool, then expand
2. **Prefer integrated solutions** – Less glue code, fewer integrations to maintain
3. **Open source first** – Lower cost, community support, no vendor lock-in
4. **Match cloud provider** – Use managed services (EKS, RDS) to reduce ops burden
5. **Automate everything** – If you do it twice, script it; if you script it, pipeline it
