Phase 1 – Engineering Foundations
████████████████████ 100% ✅

Phase 2 – Terraform Foundation
██████░░░░░░░░░░░░░░ 30% 🚧

Current Sprint
──────────────
Terraform Foundation

Current Module
──────────────
Terraform Architecture

Next Technical Task
───────────────────
Fix create-lab-structure.sh

Next Lab
────────
Lab 01 – Installation

Current Repositories
────────────────────
✅ engineering-handbook

✅ engineering-playground

Next Milestone
──────────────
Terraform Foundation Complete

# Atlas Engineering Academy — Programme Dashboard

## 1. Programme Overview

| Attribute | Details |
| --- | --- |
| Programme | Atlas Engineering Academy |
| Learning track | Cloud Infrastructure and Platform Engineering |
| Career objective | Cloud Infrastructure Engineer / Architect |
| Target industry | Financial Markets and Trading Infrastructure |
| Programme duration | Approximately 15 months |
| Weekly learning commitment | 10–15 hours |
| Learning allocation | Cloud Engineering 70% / Programming 30% |
| Current learning phase | Terraform Practical Implementation |
| Primary cloud platform | Google Cloud Platform |
| Programme status | In Progress |
| Last updated | 29 November 2026 |

## 2. Programme Mission

Develop the technical knowledge, practical engineering competency and architectural understanding required to design, implement and operate secure, scalable, resilient and latency-sensitive cloud infrastructure platforms.

The programme combines:

- Structured technical learning.
- Practicnfrastructure engineering.
- Infrastructure automation.
- Software development.
- Cloud architecture.
- Security engineering.
- Operational troubleshooting.
- Engineering documentation.
- Technical interview preparation.
- Portfolio development.

---

## 3. Current Programme Status

| Learning Area | Progress | Status |
| --- | ---: | --- |
| Engineering workstation foundation | 100% | Complete |
| Git and GitHub foundation | Foundation complete | Ongoing practical development |
| Terraform foundation theory | 100% | Complete |
| Terraform Module 8 documentation | 100% | Complete |
| GCP foundation technical setup | 100% | Complete |
| Terraform Capstone 1 | 11% | In Progress |
| Terraform practical competency | Not yet assessed | Pending |
| Advanced cloud architecture | Not assessed | Future phase |
| Infrastructure automation | Not assessed | Future phase |
| Programming and software engineering | Not assessed | Ongoing learning track |
| Trading infrastructure architecture | Not assessed | Future phase |

> Progress percentages represent completed learning activities rather than an assessment of overall engineering competency.

---

## 4. Current Learning Focus

### Terraform Capstone 1 — GCP Infrastructure Platform

| Attribute | Detail|
| --- | --- |
| Status | In Progress |
| Labs completed | 1 of 9 |
| Current progress | 11% |
| Last completed lab | Lab 0 — GCP Foundation and Workstation Setup |
| Next lab | Lab 1 — Repository Structure and Provider Configuration |
| Infrastructure deployed | None |
| Practical competency assessment | Pending |

### Current Objectives

- Establish a structured Terraform infrastructure project.
- Configure the Google provider.
- Verify Terraform authentication.
- Develop reusable infrastructure modules.
- Implement secuemote state management.
- Apply infrastructure testing and validation.
- Deploy and verify GCP infrastructure.
- Demonstrate infrastructure lifecycle management.

---

## 5. Terraform Foundation — Theory

**Status:** Complete

**Completion date:** 4 November 2026

| Module | Topic | Status |
| --- | --- | --- |
| Module 1 | Terraform Architecture | Complete |
| Module 2 | Terraform Workflow and Lifecycle | Complete |
| Module 3 | Terraform Providers | Complete |
| Module 4 | Terraform Resources | Complete |
| Module 5 | Terraform Variables | Complete |
| Module 6 | Terraform Outputs | Complete |
| Module 7 | Terrorm State | Complete |
| Module 8 | Terraform Modules | Complete |

### Completion Summary

- Modules completed: 8 of 8.
- Knowledge checks: Complete.
- Module 8 technical documentation: Complete.
- Module 8 interview preparation: Complete.
- Module 8 architecture diagrams: Complete.
- Module 8 documentation merged: 27 November 2026.
- Practical competency assessment: Pending capstone completion.

---

## 6. Terraform Capstone 1 — Progress Tracker

| Lab | Description | Status |
| --- | --- | --- |
| Lab 0 | GCP Foundation and Workstation Setup | Complete — technical setup |
| Lab 1 | Repository Structure and Provider Configuration | Next |
| 2 | Reusable Networking Module | Pending |
| Lab 3 | Reusable Compute Module | Pending |
| Lab 4 | Module Composition and Dependencies | Pending |
| Lab 5 | Remote State and State Locking | Pending |
| Lab 6 | Module Testing and Validation | Pending |
| Lab 7 | Infrastructure Deployment and Verification | Pending |
| Lab 8 | Infrastructure Teardown and Retrospective | Pending |

### Capstone Learning Roadmap

```mermaid
flowchart TD
    L0["Lab 0 — GCP Foundation"]
    L1["Lab 1 — Repository and Provider"]
    L2["Lab 2 — Networking Module"]
    L3["Lab 3 — Compute Module"]
    L4["Lab 4 — Module Composition"]
    L5["Lab 5 — Remote State"]
    L6["Lab 6 Validation"]
    L7["Lab 7 — Infrastructure Deployment"]
    L8["Lab 8 — Teardown and Retrospective"]
    COMPLETE["Capstone Completion"]

    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L5 --> L6
    L6 --> L7
    L7 --> L8
    L8 --> COMPLETE

    classDef completed fill:#15803d,color:#fff,stroke:#15803d
    classDef next fill:#1d4ed8,color:#fff,stroke:#1d4ed8
    classDef pending fill:#475569,color:#fff,stroke:#475569
    classDef milestone fill:#7e22ce,color:#fff,stroke:#7e22ce

    class L0 completed
    class L1 next
    class L2,L3,L4,L5,L6,L7,L8 pending
    class COMPLETE milestone
```

### Diagram Legend

| Colour | Meaning |
| --- | --- |
| Green | Completed Blue | Next activity |
| Grey | Pending |
| Purple | Programme milestone |

---

## 7. Target Capstone Architecture

The first Terraform capstone will establish a reusable Google Cloud infrastructure platform consisting of environment-specific configuration, reusable infrastructure modules and secure remote state management.

```mermaid
flowchart TD
    WS["Engineering Workstation"]
    ROOT["Terraform Root Module — Dev"]
    NETWORK["Reusable Networking Module"]
    COMPUTE["Reusable Compute Module"]
    STATE["GCS Remote State Backend"]

    subgraph GCP["Google Cloud Platform"]
        VPC["Custom VPC"]
        SUBNET["Regional Subnet"]
        VM["Compute Engine VM"]

        VPC --> SUBNET
        SUBNET --> VM
    end

     --> ROOT
    ROOT --> NETWORK
    ROOT --> COMPUTE
    ROOT <-->|"State and locking"| STATE

    NETWORK --> VPC
    NETWORK --> SUBNET
    NETWORK -->|"Subnet output"| COMPUTE
    COMPUTE --> VM

    classDef workstation fill:#334155,color:#fff,stroke:#334155
    classDef networking fill:#0f766e,color:#fff,stroke:#0f766e
    classDef compute fill:#1d4ed8,color:#fff,stroke:#1d4ed8
    classDef state fill:#475569,color:#fff,stroke:#475569

    class WS,ROOT workstation
    class NETWORK,VPC,SUBNET networking
    class COMPUTE,VM compute
    class STATE state
```

> This diagram represents the target architecture. Infrastructure deployment has not yet started.

---

## 8. Engineering Environment

### Local Workstation

| Component | Configuration | Status |
| --- | --- | --- |
| Workstation | Apple MacBook Pro M2 | Ready |
| Memory | 32 GB | Ready |
| Storage | 1 TB SSD | Ready |
| Architecture | ARM64 | Ready |
| Package manager | Homebrew | Ready |
| IDE | Cursor | Ready |
| Version control | Git | Ready |
| GitHub CLI | Installed | Ready |
| Google Cloud CLI | v593.0.0 at verification | Ready |
| Terraform | v1.17.2 at verification | Ready |
| Application Default Credentials | Configured | Verified |

### Google Cloud Environment

| Component | Configuration | Status |
| --- | --- | --- |
| GCP project | `atlas-engineering-labs` | Active |
| Region | `europe-west2` | Configured |
| Zone | `europe-west2-a` | Configured |
| Billing | Enabled | Verified |
| Monthly budget target | £10 | Confirmed |
 Compute Engine API | Enabled | Verified |
| Cloud Storage API | Enabled | Verified |
| Existing VPC | Default auto-mode VPC | Verified |
| Existing VM instances | None at Lab 0 verification | Verified |
| Terraform provider authentication | Pending | Lab 1 |
| Terraform-managed infrastructure | None | Pending |

---

## 9. Engineering Repositories

| Repository | Purpose |
| --- | --- |
| [engineering-handbook](https://github.com/AtlasEngineeringLabs/engineering-handbook) | Technical documentation, engineering standards, architecture diagrams, programme tracking and interview preparation |
| [engineering-playground](https://github.com/AtlasEngineeringLabs/engineering-playground) | Practical labs, Terraform configurations, infrastructure automation and engineering experiments |

### Repository Engineering Standards

- Use feature branches for engineering changes.
- Maintain descriptive commit messages.
- Review changes through pull requests.
- Use squash merging to maintain a clear main branch history.
- Verify repository health following changes.
- Remove redundant feature branches after successful verification.
- Protect credentials and sensitive information.
- Maintain consistent documentation standards.

---

## 10. Current Priorities

| Priority | Activity | Status |
| --- | --- | --- |
| P1 | Complete Lab 0 documentation updates | In Progress |
| P1 | Update engineering workstation guide | In Progress |
| P1 | Update academy dashboard | In Progress |
| P1 | Review and merge Lab 0 documentation PR | Pending |
| P1 | Verify final Git repository health | Pending |
| P1 | Begin Terraform Capstone 1 — Lab 1 | Next |
| P1 | Verify rraform Google provider authentication | Lab 1 |
| P2 | Develop reusable networking module | Lab 2 |
| P2 | Develop reusable compute module | Lab 3 |
| P2 | Implement remote state management | Lab 5 |

---

## 11. Current Sprint

### Sprint Objective

Close the Terraform foundation and GCP environment preparation phase and establish the starting point for practical Terraform infrastructure development.

### Completed Activities

- [x] Complete Terraform Modules 1–8.
- [x] Complete Terraform knowledge checks.
- [x] Complete Module 8 technical documentation.
- [x] Complete Module 8 interview notes.
- [x] Complete Module 8 architecture diagrams.
- [x] Merge Module 8 documentation into GitHub.
- [x] Complete Git repository troubleshooting.
- [x] Complete feature branch cleanup.
-x] Establish the dedicated GCP lab project.
- [x] Verify GCP billing.
- [x] Configure Google Cloud CLI.
- [x] Configure Application Default Credentials.
- [x] Install and verify Terraform.
- [x] Complete GCP Lab 0 technical readiness checks.

### Outstanding Activities

- [ ] Complete Lab 0 documentation updates.
- [ ] Update engineering workstation guide.
- [ ] Update `progress-log.md`.
- [ ] Update `milestones.md`.
- [ ] Update `academy-dashboard.md`.
- [ ] Commit and push documentation changes.
- [ ] Create and review documentation pull request.
- [ ] Squash-merge documentation pull request.
- [ ] Synchronise local main branch.
- [ ] Verify final repository health.
- [ ] Begin Terraform Capstone 1 — Lab 1.

---

## 12. Milestone Summary

| Milestone | Status | Completion Date |
| --- | --- | --- |
| Engineering workstation foundation | Complete | Previously completed |
| Giand GitHub foundation | Complete | Previously completed |
| Terraform foundation theory | Complete | 4 November 2026 |
| Terraform Module 8 documentation | Complete | 27 November 2026 |
| Git troubleshooting and recovery | Complete | 27 November 2026 |
| GCP foundation technical setup | Complete | 27 November 2026 |
| Terraform Capstone 1 | In Progress | Pending |
| Terraform practical competency | Pending | Pending |

Detailed milestone completion criteria are maintained in [milestones.md](milestones.md).

---

## 13. Risks, Blockers and Dependencies

| ID | Description | Impact | Status | Mitigation |
| --- | --- | --- | --- | --- |
| R001 | Terraform provider authentication not yet verified | Infrastructure deployment readiness | Open | Perform read-only provider verification during Lab 1 |
| R002 | Unexpected GCP resource costs | Financial | Ongoing | Budget alerts, resource monitoring and infrastructure teardown |
| R003 | Exposure of cloud credentials | Security | Ongoing | Protect credentials and avoid committing sensitive information |
| R004 | Apparent browser IAM permissions issue | Administrative access | Workaround established | Verify effective identity if the issue recurs |
| R005 | Outstanding Lab 0 documentation updates | Programme governance | Open | Complete and merge documentation before progressing |

### Current Blockers

No known technical blockers prevent starting Lab 1.

Documentation completion and final repository verification remain outstanding programme governance activities.

Terraform provider authentication must be verified before deploying infrastructure.

---

## 14. Engineering Competency Development

| Competency | Theory | Practical Evidence |
| --- | --- | --- |
| Git and GitHub | Foundation complete | Demonstrated through repository workflows |
| Terraform architecture | Complete | Pending capstone |
| Terraform providers | Complete | Pending Lab 1 |
| Terraform resources | Complete | Pending capstone |
| Terraform variables and outputs | Complete | Pending capstone |
| Terraform state management | Complete | Pending Lab 5 |
| Terraform modules | Complete | Pending Labs 2–4 |
| Terraform testing | Complete | Pending Lab 6 |
| GCP environment configuration | Foundation covered | Demonstrated during Lab 0 |
| Cloud authentication | Foundation covered | CLI and ADC verified |
| Infrastructure troubleshooting | Foundation covered | Demonstrated during Lab 0 |
| Infrastructure deployment | Foundation covered | Pending Lab 7 |
| Infrastructure lifecycle management | Foundation covered | Pending Lab 8 |
| Cloud architecture | Developing | Ongoing |
| Infrastructure automation | Developing | Ongoing |
| Trading infrastructure architecture | Future focus | Pending |

---

 15. Engineering Principles

The following principles guide the Atlas Engineering Academy programme:

1. Understand before implementing.
2. Diagnose before modifying.
3. Design before deploying.
4. Maintain least privilege.
5. Automate repeatable engineering activities.
6. Validate infrastructure changes.
7. Consider operational impact.
8. Protect credentials and sensitive information.
9. Design for resilience and maintainability.
10. Document engineering decisions and trade-offs.
11. Verify corrective actions.
12. Maintain a clean and traceable engineering change history.
13. Understand the cost implications of infrastructure.
14. Distinguish theoretical knowledge from practical competency.
15. Continuously improve engineering standards.

---

## 16. Programme Navigation

| Document | Purpose |
| --- | --- |
| [Academy Dashboard](academy-dashboard.md) | Current programme status and priorities |
| [Academy Master Plan](academy-master-plan.md) | Programme strategy and objectives |
| [Roadmap](roadmap.md) | Learning sequence and planned activities |
| [Milestones](milestones.md) | Major achievements and completion criteria |
| [Progress Log](progress-log.md) | Chronological record of learning activities |
| [Sprints](sprints.md) | Short-term engineering activities |
| [Backlog](backlog.md) | Outstanding tasks and future improvements |
| [Decisions](decisions.md) | Engineering and architectural decisions |
| [Glossary](glossary.md) | Technical terminology and definitions |

---

## 17. Next Programme Checkpoint

### Terraform Capstone 1 — Lab 1

The next practical lab will focus on:

- Establishing the Terraform repository structure.
- Creating the environment-specific root module.
- Configuring Terraform version constraints.
- Configuring Google provider version constraints.
- Configuring explicit project, region and zone settings.
- Initialising the Terraform working directory.
- Inspecting the provider dependency lock file.
- Validating Terraform configuration.
- Verifying Goog provider authentication.
- Preparing for reusable infrastructure module development.

### Expected Outcome

A validated Terraform project capable of authenticating with Google Cloud and performing an authorised read-only operation, without deploying chargeable infrastructure.

---

## Document Information

| Attribute | Details |
| --- | --- |
| Programme | Atlas Engineering Academy |
| Document | Programme Dashboard |
| Document type | Programme Governance |
| Version | Living Document |
| Review frequency | Weekly or following significant milestones |
| Last updated | 29 November 2026 |
| Next checkpoint | Terraform Capstone 1 — Lab 1 |

---

*Atlas Engineering Academy — Cloud Infrastructure and Platform Engineering Programme*

