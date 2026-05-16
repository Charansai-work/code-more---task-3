# The CALMS Framework

## Overview

**CALMS** is a framework used to assess and guide an organization's adoption of DevOps. It was coined by Jez Humble (co-author of *The DevOps Handbook*) and stands for:

```
C - Culture
A - Automation
L - Lean
M - Measurement
S - Sharing
```

---

## C – Culture

Culture is the **foundation** of DevOps. Without the right culture, tools and processes will fail.

### Key Principles
- **Shared ownership** – Dev and Ops jointly own reliability and deployments
- **Blameless post-mortems** – When things fail, analyze *what* failed, not *who* failed
- **Psychological safety** – Team members can raise issues without fear
- **Cross-functional teams** – Developers, QA, Security, and Ops in one team
- **Empathy** – Developers understand Ops pain; Ops understands Dev needs

### In Practice
```
Traditional: "That's not my problem, I already deployed it."
DevOps:      "We all own this service. Let's fix it together."
```

---

## A – Automation

Automation eliminates **toil** — repetitive manual work that doesn't add long-term value.

### What to Automate
- **Build** – Compile, package, create artifacts (Maven, Gradle, Make)
- **Test** – Unit, integration, security, performance tests
- **Deploy** – Push to staging/production (CI/CD pipelines)
- **Infrastructure** – Provision servers with code (Terraform, Ansible)
- **Configuration** – Apply configs automatically (Ansible, Puppet, Chef)
- **Monitoring** – Auto-alerting on anomalies

### The Automation Pyramid
```
        Manual (minimize)
       /                 \
      Automated Deployment
     /                     \
    Automated Testing
   /                         \
  Automated Build
 /                             \
Version Control (always)
```

---

## L – Lean

Lean principles come from the Toyota Production System and focus on **eliminating waste**.

### Types of Waste in Software
| Waste Type | Example |
|------------|---------|
| Overproduction | Building features nobody uses |
| Waiting | PRs sitting unreviewed for days |
| Defects | Bugs discovered in production |
| Over-processing | Unnecessary approval chains |
| Inventory | Features built but not deployed |
| Motion | Context-switching between too many projects |

### Lean Practices in DevOps
- **Small batch sizes** – Deploy small changes frequently
- **Work in progress (WIP) limits** – Don't start what you can't finish
- **Continuous flow** – Keep work moving through the pipeline
- **Fast feedback** – Catch issues early and cheaply

---

## M – Measurement

"You can't improve what you don't measure."

### DORA Four Key Metrics
| Metric | Description | Elite Performance |
|--------|-------------|-------------------|
| **Deployment Frequency** | How often code is deployed | Multiple times/day |
| **Lead Time for Changes** | Time from commit to production | < 1 hour |
| **Change Failure Rate** | % of deploys causing issues | 0–5% |
| **Mean Time to Restore (MTTR)** | Time to recover from failure | < 1 hour |

### What Else to Measure
- **Application metrics** – Response time, error rate, throughput
- **Infrastructure metrics** – CPU, memory, disk, network
- **Business metrics** – User engagement, conversion, revenue
- **Team metrics** – Cycle time, PR review time, on-call burden

---

## S – Sharing

Knowledge hoarding creates single points of failure and slows teams down.

### Sharing Practices
- **Documentation as Code** – Store docs in Git alongside code
- **Post-mortems made public** – Share learnings across teams
- **Internal tech talks** – Regular knowledge-sharing sessions
- **Runbooks** – Documented operational procedures
- **Open source contributions** – Give back to the community
- **ChatOps** – Use Slack/Teams for transparent operations

### Tools for Sharing
- Confluence / Notion (wikis)
- GitHub Wikis and READMEs
- Internal blogs and newsletters
- Recorded demos and walkthroughs
