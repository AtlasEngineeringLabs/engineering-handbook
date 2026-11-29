# Milestones

## M1

- [x] Engineering Handbook
- [x] Git Workflow

---

## M2

- [x] Engineering Playground
- [x] Repository Governance

---

## M3 (Current)

- [x] Terraform Installation
- [x] Terraform CLI
- [ ] Terraform Architecture
- [ ] Terraform State
- [ ] Terraform Providers
- [ ] Terraform Modules
- [ ] Terraform Lab 01

## Terraform Foundation — Theory

### Milestone Overview

| Attribute | Details |
| --- | --- |
| Status | Complete |
| Modules completed | 8 of 8 |
| Progress | 100% |
| Completion date | 4 November 2026 |
| Documentation completed | 27 November 2026 |
| Knowledge checks | Complete |
| Practical competency | Pending capstone completion |

### Module Completion

| Module | Topic | Status |
| --- | --- | --- |
| Module 1 | Terraform Architecture | Complete |
| Module 2 | Terraform Workflow and Lifecycle | Complete |
| Module 3 | Terraform Providers | Complete |
| Module 4 | Terraform Resources | Complete |
| Module 5 | Terraform Variables | Complete |
| Module 6 | Terraform Outputs | Complete |
| Module 7 | Terraform State | Complete |
| Module 8 | Terraform Modules | Complete |

### Completion Criteria

- [x] Complete all eight Terraform foundation modules.
- [x] Complete module knowledge checks.
- [x] Understand Terraform architecture and lifecycle.
- [x] Understand provider configuration and resource magement.
- [x] Understand variables, outputs and module interfaces.
- [x] Understand Terraform state and state management.
- [x] Understand reusable module design and composition.
- [x] Understand infrastructure dependencies.
- [x] Understand module versioning and lifecycle management.
- [x] Understand infrastructure change and replacement risks.
- [x] Understand Terraform validation, planning and testing.
- [x] Complete Module 8 technical documentation.
- [x] Complete Module 8 interview preparation notes.
- [x] Complete Module 8 architecture revision diagrams.
- [x] Merge Module 8 documentation into the engineering handbook.
- [ ] Demonstrate practical competency through capstone completion.

### Milestone Outcome

The Terraform foundation theory phase is complete.

The next phase focuses on applying theoretical knowledge through practical infrastructure design, implementation, testing and operational management.

---

## GCP Foundation and Workstation Readiness

### Milestone Overview

| Attribute | Details |
| --- | --- |
| Status | Complete — technical setup |
| Completion date | 27 November 2026 |
| Cloud platform | Google Cloud Platform |
| GCP project | `atlas-engineering-la` |
| Primary region | `europe-west2` |
| Primary zone | `europe-west2-a` |
| Monthly budget target | £10 |
| Infrastructure deployment | Not started |

### Completion Criteria

#### GCP Environment

- [x] Dedicated GCP project created.
- [x] Project billing enabled.
- [x] Monthly budget alert thresholds selected.
- [ ] Confirm budget alerts saved and correctly scoped.
- [x] Compute Engine API enabled.
- [x] Cloud Storage API enabled.
- [x] Default region configured.
- [x] Default zone configured.
- [x] Existing VPC networks inspected.
- [x] Existing Compute Engine instances inspected.
- [x] Infrastructure baseline established.

#### Engineering Workstation

- [x] Google Cloud CLI installed.
- [x] Google Cloud CLI authenticated.
- [x] Dedicaed GCP project selected.
- [x] Terraform installed.
- [x] Terraform version verified.
- [x] Terraform architecture verified.
- [x] Terraform executable location verified.

#### Authentication and Security

- [x] Application Default Credentials (ADC) configured.
- [x] ADC quota project configured.
- [x] ADC access token generation verified.
- [x] Credential security requirements understood.
- [x] Least-privilege principles reviewed.
- [ ] Terraform Google provider authentication verified.

#### Documentation

- [x] GCP foundation and workstation setup documented.
- [x] Troubleshooting incidents documented.
- [x] Environment readiness checks documented.
- [x] Security and cost management considerations documented.
- [ ] Engineering workstation guide updated.
- [ ] Lab 0 documentation merged into GitHub.

### Troubleshooting Experience

| Incident | Status |
| --- | --- |
| Google Cloud CLI not available | Resolved |
| Compute Engine API disabled | Resolved |
| Apparent browser IAM permissions issue | Workaround successful; root cause unconfirmed |
| Terraform not available | Resolved |

### Milestone Outcome

The local engineering workstation and dedicated GCP environment are ready for Terraform provider configuration and initial read-only authentication testing.

Terraform Google provider authentication will be verified during Lab 1 before any infrastructure is deployed.

---

## Terraform Capstone 1 — GCP Infrastructure Platform

### Milestone Overview

| Attribute | Details |
| --- | --- |
| Status | In Prress |
| Labs completed | 1 of 9 |
| Lab completion progress | 11% |
| Current completed lab | Lab 0 |
| Next lab | Lab 1 |
| Practical infrastructure deployment | Pending |
| Practical competency assessment | Pending |
| Completion date | Pending |

### Objective

Design, implement, test and operate a reusable Google Cloud infrastructure platform using Terraform.

Apply the theoretical concepts covered throughout the Terraform foundation modules to a practical infrastructure engineering project.

### Capstone Roadmap

| Lab | Description | Status |
| --- | --- | --- |
| Lab 0 | GCP Foundation and Workstation Setup | Complete |
| Lab 1 | Repository Structure and Provider Configuration | Next |
| Lab 2 | Reusable Networking Module | Pending |
| Lab 3 | Reusable Compute Module | Pending |
| Lab 4 | Module Composition and Dependencies | Pending |
| Lab 5 | Remote State and State Locking | Pending |
| Lab 6 | Module Testing and Validation | Pending |
| Lab 7 | Infrastructure Deployment and Verification | Pending |
| Lab 8 | Infrastructure Teardown and Retrospective | Pending |

### Target Infrastructure Components

- Custom GCP Virtual Private Cloud (VPC).
- Regional subnet.
- Compute Engine virtual machine.
- Reusable Terraform networking module.
- Reusable Terraform compute module.
- Environment-specific root module.
- Explicit module inputs and outputs.
- Google Cloud Storage remote state backend.
- Terraform state locking.
- Provider version constraints.
- Provider dependency lock file.
- Infrastructure validation and testing.

### Technical Completion Criteria

#### Terraform Architecture

- [ ] Establish a structured Terraform project directory.
- [ ] Configure the Terraform root module.
- [ ] Configure Terraform version constraints.
- [ ] Configure Google provider version constraints.
- [ ] Verify Google provider authentication.
- [ ] Implement a reusable networking module.
- [ ] Implement a reusable compute module.
- [ ] Implement module inputs and outputs.
- [ ] Establish implicit module dependencies.
- [ ] Demonstrate loosely coupled module design.

#### State Management

- [ ] Bootstrap a Google Cloud Storage backend.
- [ ] Configure remote Terraform state.
- [ ] Configure appropriate state storage security controls.
- [ ] Verify Terraform state locking.
- [ ] Understand state migration and recovery considerations.
- [ ] Demonstrate secure state management.

#### Testing and Validation

- [ ] Apply Terraform formatting standards.
- [ ] Perform Terraform configuration validation.
- [ ] Implement Terraform module tests.
- [ ] Review Terraform execution plans.
- [ ] Identify infrastructure change and replacement risks.
- [ ] Verify deployed infrastructure against expected configuration.

#### Infrastructure Deployment

- [ ] Deploy a custom GCP VPC.
- [ ] Deploy a regional subnet.
- [ ] Deploy a Compute Engine virtual machine.
- [ ] Verify network and compute configuration.
- [ ] Verify Terraform-managed resource state.
- [ ] Perform infrastructure teardown.
- [ ] Verify that chargeable lab resources have been removed or explicitly retained.

#### Security and Cost Management

- [ ] Apply least-privilege principles.
- [ ] Avoid hard-coded credentials.
- [ ] Protect Terraform state and sensitive information.
- [ ] Apply secure infrastructure configuration defaults.
- [ ] Review cloud infrastructure costs.
- [ ] Remove unused infrastructure resources.

#### Engineering Documentation

- [ ] Document all nine capstone labs.
- [ ] Create infrastructure architecture diagrams.
- [ ] Document design decisions and trade-offs.
- [ ] Document troubleshooting scenarios.
- [ ] Document infrastructure deployment procedures.
- [ ] Document infrastructure teardown procedures.
- [ ] Update Terraform interview preparation notes.
- [ ] Complete the capstone retrospective.
- [ ] Review and merge capstone documentation into GitHub.

### Practical Competency Assessment

| Competency | Target Outcome | Status |
| --- | --- | --- |
| Terraform architecture | Design structured Terraform configurations | Pending |
| Provider management | Configure and authenticate cloud providers | Pending |
| Infrastructure provisioning | Deploy cloud resources using Terraform | Pending |
| Module development | Design reusable infrastructure modules | Pending |
| Module composition | Integrate loosely coupled infrastructure modules | Pending |
| Dependency management | Manage infrastructure dependencies | Pending |
| State management | Configure and manage remote Terraform state | Pending |
| Infrastructure testing | Validate and test infrastructure configurations | Pending |
| Change management | Assess and manage infrastructure changes | Pending |
| Security | Apply secure infrastructure engineering practices | Pending |
| Cost management | Manage cloud resource lifecycle and costs | Pending |
| Troubleshooting | Diagnose and resolve infrastructure issues | Pending |
| Documentation | Produce professional engineering documentation | Pending |

### Milestone Outcome

Upon successful completion of the capstone, the engineer should be able to independently design, implement, validate and manage a modular GCP infrastructure deployment using Terraform.

The capstone will provide practical evidence of foundational Terraform competency and establish a baseline for more advanced cloud infrastructure engineering.

---

## Milestone Summary

| Milestone | Progress | Status | Completion Date |
| --- | ---: | --- | --- |
| Terraform Foundation — Theory | 100% | Complete | 4 November 2026 |
| Terraform Module 8 Documentation | 100% | Complete | 27 November 2026 |
| GCP Foundation and Workstation Readiness | 100% technical setup | Complete | 27 November 2026 |
| Terraform Capstone 1 — GCP Infrastructure Platform | 11% | In Progress | Pending |
| Terraform Practical Competency | Not yet assessed | Pending | Pending |

> Progress percentages represent completed modules or labs and do not represent an assessment of overall engineering competency.

## Current Programme Checkpoint

| Attribute | Details |
| --- | --- |
| Programme | Atlas Engineering Academy |
| Learning track | Cloud Infrastructure and Platform Engineering |
| Current p | Terraform Practical Implementation |
| Last completed milestone | GCP Foundation and Workstation Readiness |
| Current capstone | Terraform Capstone 1 |
| Next activity | Lab 1 — Repository Structure and Provider Configuration |
| Last updated | 29 November 2026 |

---

