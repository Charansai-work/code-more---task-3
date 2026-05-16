# The DevOps Lifecycle

## The Infinity Loop (∞)

The DevOps lifecycle is represented as an infinity loop showing that development and operations are a **continuous, connected cycle** — not a one-time handoff.

```
        DEVELOPMENT SIDE              OPERATIONS SIDE
    ┌─────────────────────┐       ┌─────────────────────┐
    │                     │       │                     │
  PLAN → CODE → BUILD → TEST → RELEASE → DEPLOY → OPERATE → MONITOR
    │                                                         │
    └─────────────────── Feedback ────────────────────────────┘
```

---

## Each Phase Explained

### 1. 📋 PLAN
Define what needs to be built based on business requirements and user feedback.

- **Tools:** Jira, GitHub Issues, Trello, Azure DevOps Boards
- **Activities:** Sprint planning, backlog grooming, roadmapping
- **Output:** User stories, tasks, acceptance criteria

---

### 2. 💻 CODE
Developers write code following agreed standards, using version control.

- **Tools:** Git, GitHub, GitLab, VS Code, IntelliJ
- **Activities:** Feature development, code review, pair programming
- **Best Practices:** Feature branches, conventional commits, small PRs
- **Output:** Source code committed to version control

---

### 3. 🔨 BUILD
Source code is compiled, packaged, and turned into deployable artifacts.

- **Tools:** Maven, Gradle, npm, Make, Docker
- **Activities:** Compiling, packaging, creating Docker images
- **Triggered by:** Code push / merge to main branch
- **Output:** Build artifact (JAR, Docker image, binary)

---

### 4. 🧪 TEST
Automated tests validate the build for correctness, security, and performance.

- **Tools:** JUnit, pytest, Selenium, SonarQube, OWASP ZAP, k6
- **Types of Tests:**
  - Unit tests – individual functions
  - Integration tests – component interactions
  - End-to-end tests – full user flows
  - Security scans – SAST/DAST
  - Performance tests – load and stress
- **Output:** Test reports, pass/fail status

---

### 5. 🚀 RELEASE
The tested artifact is approved and prepared for deployment.

- **Continuous Delivery** – Artifact is deployable at any time (human approves deploy)
- **Continuous Deployment** – Every passing build is deployed automatically
- **Tools:** Spinnaker, Argo CD, GitHub Actions, Jenkins
- **Output:** Release candidate tagged and stored in artifact registry

---

### 6. 📦 DEPLOY
The artifact is deployed to the target environment (staging or production).

- **Tools:** Kubernetes, Helm, Ansible, Terraform, AWS CodeDeploy
- **Strategies:**
  - **Blue/Green** – Two identical environments, switch traffic
  - **Canary** – Release to small % of users first
  - **Rolling** – Gradually replace old instances
  - **Feature Flags** – Deploy code, toggle features independently
- **Output:** Running application in target environment

---

### 7. ⚙️ OPERATE
The application runs in production and is managed for reliability.

- **Tools:** Kubernetes, systemd, AWS ECS, Nginx, HAProxy
- **Activities:** Scaling, patching, incident response, on-call rotation
- **Key Concepts:** SLAs, SLOs, SLIs, error budgets (SRE)
- **Output:** Stable, running production service

---

### 8. 📊 MONITOR
Continuously observe the system for performance, errors, and user behavior.

- **Tools:** Prometheus, Grafana, Datadog, New Relic, ELK Stack, PagerDuty
- **What to Monitor:**
  - **Infrastructure** – CPU, memory, disk, network
  - **Application** – Latency, error rate, throughput (RED metrics)
  - **Business** – Active users, transactions, revenue
  - **Logs** – Centralized log aggregation
- **Output:** Alerts, dashboards, insights fed back into PLAN phase

---

## CI/CD Pipeline Explained

```
Developer pushes code
        |
        v
[CI: Continuous Integration]
  git push → Build → Unit Tests → Integration Tests → Security Scan
        |
        v (if all pass)
[CD: Continuous Delivery]
  Deploy to Staging → Smoke Tests → Manual Approval Gate
        |
        v (approved)
[CD: Continuous Deployment]
  Deploy to Production → Health Check → Monitor
```

### CI vs CD

| Term | Meaning | Goal |
|------|---------|------|
| **CI** (Continuous Integration) | Merge code frequently, test automatically | Catch bugs early |
| **CD** (Continuous Delivery) | Always have a deployable build | Reduce release risk |
| **CD** (Continuous Deployment) | Auto-deploy every passing build | Maximum velocity |
