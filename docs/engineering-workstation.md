# Engineering Workstation Guide

**Document ID:** AEL-HB-001

**Version:** 0.1.0

**Status:** Draft

**Owner:** Leon Pitkin

**Reviewed By:** Pending

**Last Updated:** 2026-07-20

---

# Purpose

This document defines the standard engineering workstation used throughout Atlas Engineering Labs.

The workstation provides a reproducible, secure and professional development environment for cloud infrastructure engineering, platform engineering and software development.

---

# Hardware Specification

| Component | Specification |
|----------|---------------|
| Device | MacBook Pro M2 |
| Memory | 32 GB |
| Storage | 1 TB SSD |
| Free Space | ~600 GB |
| Operating System | macOS 15.7.3 |

---

# Directory Structure

```text
~/AtlasEngineeringLabs/
│
├── handbook/
├── repositories/
├── labs/
├── architecture/
├── diagrams/
├── notes/
├── scripts/
├── downloads/
├── tools/
└── archive/
```

---

# Core Engineering Tools

| Tool | Purpose | Status |
|------|---------|--------|
| Homebrew | Package Manager | ✅ |
| Git | Source Control | ✅ |
| GitHub CLI | GitHub Integration | ✅ |
| Cursor | Primary IDE | ✅ |
| Docker Desktop | Container Platform | ✅ |
| SSH | GitHub Authentication | ✅ |

---

# Engineering Principles

- Infrastructure should be reproducible.
- Automation should replace manual configuration wherever practical.
- All engineering work should be version controlled.
- Security should be considered from the beginning.
- Documentation is treated as part of the deliverable.
- Keep solutions as simple as possible while meeting the requirements.

---

# Future Toolchain

The following tools will be installed during Sprint 2:

- Terraform
- AWS CLI
- Google Cloud CLI
- Python
- Go
- kubectl
- kind
- Helm
- k9s

---

# Verification

## Git

```bash
git --version
```

## Cursor

```bash
cursor --version
```

## Docker

```bash
docker --version
```

## GitHub CLI

```bash
gh --version
```
---
# Revision History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 0.1.0 | 2026-07-20 | Leon Pitkin | Initial document created |


# References

- Atlas Engineering Standards
- Technology Standards
- Programme Charter

## Google Cloud and Terraform Engineering Environment

### 1. Overview

The engineering workstation is configured to support Google Cloud infrastructure development, Infrastructure as Code (IaC), infrastructure automation and Terraform-based deployments.

This configuration provides the foundation for the practical cloud infrastructure labs within the Atlas Engineering Academy programme.

### 2. Workstation Baseline

| Component | Configuration |
| --- | --- |
| Workstation | Apple MacBook Pro |
| Processor | Apple M2 |
| Architecture | ARM64 |
| Memory | 32 GB |
| Storage | 1 TB SSD |
| Operating system | macOS |
| Package manager | Homebrew |
| Shell | Zsh |
| IDE | Cursor |
| Version control | Git |
| Source control platform | GitHub |
| Cloud platform | Google Cloud Platform |
| Infrastructure as Code | Terraform |

### 3. Installed Cloud Engineering Tools

| Tool | Purpose | Version at Verification | Status |
| --- | --- | --- | --- |
| Homebrew | Package management | Existing installation | Installed |
| Google Cloud CLI | GCP administration and authentication | v593.0.0 | Verified |
| Terraform | Infrastructure as Code | v1.17.2 | Verified |
| Git | Version control | Existing installation | Installed |
| GitHub CLI | GitHub repository and PR management | Existing installation | Installed |
| Cursor | Infrastructure and software development | Existing installation | Installed |

> Versions represent the workstation baseline at the time of verification and may change following future upgrades.

---

### 4. Google Cloud CLI

#### 4.1 Purpose

The Google Cloud CLI provides command-line access to Google Cloud services and resources.

Typical engineering use cases include:

- Cloud resource administration.
- Project configuration.
- Identity and authentication management.
- API enablement.
- Infrastructure inspection.
- Operational troubleshooting.
- Automation and scripting.
- Cloud service verification.

#### 4.2 Installation

Update Homebrew package information:

```bash
brew update
```

Install Google Cloud CLI:

```bash
brew install --cask gcloud-cli
```

Verify the installation:

```bash
gcloud --version
```

Verify the executable location:

```bash
which gcloud
```

#### 4.3 Initial Configuration

Initialise the Google Cloud CLI:

```bash
gcloud init
```

The initialisation process includes:

1. Authenticate using the appropriate Google account.
2. Select the dedicated engineering lab project.
3. Configure the default region and zone where applicable.
4. Verify the active configuration.

#### 4.4 Project Configuration

Set the active GCP project:

```bash
gcloud config set project atlas-engineering-labs
```

Configure the default region:

```bash
gcloud config set compute/region europe-west2
```

Configure the default zone:

```bash
gcloud config set compute/zone europe-west2-a
```

Verify the configuration:

```bash
gcloud config list
```

#### 4.5 GCP Environment Baseline

| Attribute | Configuration |
| --- | --- |
| Project ID | `atlas-engineering-labs` |
| Region | `europe-west2` |
| Zone | `europe-west2-a` |
| Geographic location | London, United Kingdom |
| Compute Engine API | Enabled |
| Cloud Storage API | Enabled |
| Billing | Enabled |
| Monthly budget target | £10 |

> Local Google Cloud CLI defaults do not automatically replace explicit Terraform provider configuration.

#### 4.6 Autentication Verification

Display authenticated Google Cloud CLI accounts:

```bash
gcloud auth list
```

Verify the active project:

```bash
gcloud config get-value project
```

Verify project accessibility:

```bash
gcloud projects describe atlas-engineering-labs
```

#### 4.7 API Management

Enable the Compute Engine API:

```bash
gcloud services enable compute.googleapis.com \
  --project=atlas-engineering-labs
```

List enabled APIs:

```bash
gcloud services list --enabled \
  --project=atlas-engineering-labs
```

Verify the Compute Engine API:

```bash
gcloud services list --enabled \
  --project=atlas-engineering-labs \
  --filter="config.name=compute.googleapis.com"
```

Verify the Cloud Storage API:

```bash
gcloud services list --enabled \
  --project=atlas-engineering-labs \
  --filter="config.name=storage.googleapis.com"
```

---

### 5. Application Default Credentials (ADC)

#### 5.1 Purpose

Application Default Credentials provide a standard mechanism for applications, client libraries and infrastructure automation tools to discover Google Cloud credentials.

Terraform can use ADC to authenticate through the Google provider.

#### 5.2 CLI Authentication vs ADC

| Attribute | Google Cloud CLI Authentication | Application Default Credentials |
| --- | --- | --- |
| Primary purpose | Interactive CLI administration | Application and automation authentication |
| Typical consumer | `gcloud` CLI | Terraform and Google Cloud client libraries |
| Authentication command | `gcloud auth login` | `gcloud auth application-default login` |
| Credentials | CLI-managed credentials | Application default credentials |
| Local development | Supported | Supported |
| Production automation | Prefer dedicated workload identities | Prefer dedicated workload identities |

> Successful Google Cloud CLI authentication does not automatically establish Application Default Credentials.

#### 5.3 Configure Application Default Credentials

Authenticate:

```bash
gcloud auth application-default login
```

Configure the quota project:

```bash
gcloud auth application-default set-quota-project \
  atlas-engineering-labs
```

Verify ADC token generation without displaying the access token:

```bash
gcloud auth application-default print-access-token \
  > /dev/null && echo "ADC authentication successful"
```

Expected output:

```text
ADC authentication successful
```

#### 5.4 Credential Storage

The local ADC credential file is typically stored at:

```text
~/.config/gcloud/application_default_credentials.json
```

This file contains sensitive authentication information.

It must never be:

- Committed to Git.
- Uploaded to GitHub.
- Included in Terraform configuration.
- Shared with other users.
- Included in troubleshooting screenshots.
- Copied into documentation.

#### 5.5 Authentication Strategy

| Environment | Recommended Authentication |
| --- | --- |
| Local engineering workstation | User-based ADC |
| GitHub Actions | Workload Identity Federation |
| GCP-hosted workloads | Attached service account |
| External automation platforms | Workload Identity Federation where supported |
| Production infrastructure | Dedicated, least-privilege workload identity |

Long-lived service account keys should be avoided wherever possible.

#### 5.6 Authentication Architecture

```mermaid
flowchart TD
    USER["Engineer"]
    CLI["Google Cloud CLI"]
    CLICRED["CLI Credentials"]
    ADC["Application Default Credentials"]
    TF["Terraform"]
    PROVIDER["Google Provider"]
    API["Google Cloud APIs"]
    IAM["IAM Authorisation"]
    PROJECT["GCP Lab Project"]

    USER -->|"Interactive authentication"| CLI
    CLI -->|"CLI login"| CLICRED
    CLI -->|"Application-default login"| ADC

    CLICRED -->|"CLI API requests"| API
    TF --> PROVIDER
    ADC -->|"Application credentials"| PROVIDER
    PROVIDER -->|"Authenticated API requests"| API
    API --> IAM
    IAM -->|"Authorised operations"| PROJECT

    classDef workstation fill:#334155,color:#fff,stroke:#334155
    classDef authentication fill:#7e22ce,color:#fff,stroke:#7e22ce
    classDef terraform fill:#1d4ed8,color:#fff,stroke:#1d4ed8
    classDef cloud fill:#0f766e,color:#fff,stroke:#0f766e

    class USER,CLI workstation
    class CLICRED,ADC,IAM authentication
    class TF,PROVIDER terraform
    class API,PROJECT cloud
```

> This diagram represents the intended authentication architecture. Terraform Google provider authentication will be verified during Capstone 1 — Lab 1.

---

### 6. Terraform

#### 6.1 Purpose

Terraform is an Infrastructure as Code tool used to define, provision and manage infrastructure through declarative configuration.

Typical engineering use cases include:

- Cloud infrastructure provisioning.
- Infrastructure configuration management.
- Reusable infrastructure modules.
- Infrastructure lifecycle management.
- Environment standardisation.
- Infrastructure change planning.
- Infrastructure automation.
- Infrastructure state management.

#### 6.2 Installation

Add the official Hashirp Homebrew tap:

```bash
brew tap hashicorp/tap
```

Install Terraform:

```bash
brew install hashicorp/tap/terraform
```

Verify the installation:

```bash
terraform version
```

Verified installation baseline:

```text
Terraform v1.17.2
on darwin_arm64
```

Verify the executable location:

```bash
which terraform
```

Verified executable location:

```text
/opt/homebrew/bin/terraform
```

#### 6.3 Terraform Installation Baseline

| Attribute | Configuration |
| --- | --- |
| Terraform version | `v1.17.2` |
| Operating system | Darwin |
| Architecture | ARM64 |
| Installation method | Homebrew |
| Package source | HashiCorp Homebrew tap |
| Executable | `/opt/homebrew/bin/terraform` |
| GCP authentication method | Application Default Credentials |
| Google provider authentication | Pending Lab 1 verification |

#### 6.4 Terraform Upgrade Procedure

Inspect available package upgrades:

```bash
brew outdated
```

Review the Terraform release notes and compatibility requirements before upgrading.

Upgrade Terraform:

```bash
brew upgrade hashicorp/tap/terraform
```

Verify the installed version:

```bash
terraform version
```

#### 6.5 Terraform Upgrade Considerations

Before upgrading Terraform:

- Review the official release notes.
- Review Terraform version constraints.
- Review provider compatibility.
- Review module compatibility.
- Assess potential state compatibility implications.
- Validate existing configurations.
- Test changes in a non-production environment.
- Review Terraform execution plans.
- Establish an appropriate recovery strategy.

> Upgrading the Terraform CLI does not automatically upgrade Terraform providers or reusable modules.

---

### 7. Engineering Repository Structure

The engineering environment separates technical documentation from practical infrastructure implementation.

```text
AtlasEngineeringLabs/
└── repositories/
    ├── engineering-handbook/
    │   ├── docs/
    │   ├── README.md
    │   └── LICENSE
    │
    └── engineering-playground/
        └── terraform/
```

| Repository | Purpose |
| --- | --- |
| `engineering-handbook` | Engineering standards, technical documentation, architecture diagrams, learning records and operational procedures |
| `engineering-playground` | Practical engineering labs, Terraform configurations, automation and infrastructure experiments |

This separation supports independent documentation and implementation workflows.

---

### 8. Infrastructure Readiness Verificat--version

gh --version

gcloud --version

terraform version
```

#### 8.2 Verify Active GCP Configuration

```bash
gcloud auth list

gcloud config list

gcloud projects describe atlas-engineering-labs
```

#### 8.3 Verify Application Default Credentials

```bash
gcloud auth application-default print-access-token \
  > /dev/null && echo "ADC authentication successful"
```

#### 8.4 Verify Billing

```bash
gcloud billing projects describe atlas-engineering-labs
```

#### 8.5 Verify Existing Compute Resources

```bash
gcloud compute instances list \
  --project=atlas-engineering-labs
```

#### 8.6 Verify Existing Networks

```bash
gcloud compute networks list \
  --project=atlas-engineering-labs
```

#### 8.7 Verify Enabled APIs

```bash
gcloud services list --enabled \
  --project=atlas-engineering-labs
```

#### 8.8 Verify Git Repository Health

```bash
git fetch --prune origin

git status

git branch -avv

git log --oneline -5

gh pr list
```

---

### 9. Common Troubleshooting Scenarios

| Symptom | Possible Cause | Diagnostic Action |
| --- | --- | --- |
| `gcloud: command not found` | CLI not installed or missing from PATH | Verify Homebrew installation and executable location |
| `terraform: command not found` | Terraform not installed or missing from PATH | Verify Homebrew installation and executable location |
| `SERVICE_DISABLED` | Required GCP API not enabled | Inspect enabled APIs |
| `PERMISSION_DENIED` | Missing IAM permissions or incorrect identity | Verify active identity and project |
| ADC authentication failure | Missing, invalid or revoked credentials | Verify ADC and reauthenticate where required |
| Incorrect GCP project | Incorrect active CLI configuration | Run `gcloud config list` |
| Terraform provider authentication failure | Credential discovery or IAM issue | Verify ADC and provider configuration |
| Unexpected Terraform version | Multiple installations or PATH precedence | Run `which terraform` and `terraform version` |

Detailed historical troubleshooting records are maintained in the Terraform Capstone 1 — Lab 0 documentation.

---

### 10. Engineering Workstation Maintenance

#### 10.1 Routine Maintenance Checklist

- [ ] Review macOS security updates.
- [ ] Update Homebrew package information.
- [ ] Review outdated engineering tools.
- [ ] Review release notes before upgrading critical tools.
- [ ] Verify Terraform version compatibility.
- [ ] Verify Google Cloud CLI authentication.
- [ ] Verify Application Default Credentials where required.
- [ ] Verify the active GCP project.
- [ ] Review local credential security.
- [ ] Review Git repository health.
- [ ] Remove obsolete local feature branches.
- [ ] Review available workstation storage.
- [ ] Review GCP billing and resource usage.
- [ ] Update workstation documentation following signifint changes.

#### 10.2 Maintenance Commands

```bash
brew update

brew outdated

gcloud --version

terraform version

git --version

gh --version
```

> Avoid indiscriminate upgrades of critical engineering tools. Review compatibility and operational impact before implementing changes.

---

### 11. Security Standards

- Maintain least-privilege access.
- Never commit authentication credentials.
- Never hard-code cloud access tokens.
- Avoid long-lived service account keys.
- Use dedicated workload identities for production automation.
- Protect Terraform state files.
- Review infrastructure changes before deployment.
- Verify the target GCP project before executing commands.
- Maintain current security patches.
- Monitor cloud resource usage and costs.
- Separate personal development credentials from production identities.

---

### 12. Workstation Readiness Status

| Component | Status |
| --- | --- |
| Apple Silicon workstation | Ready |
| Homebrew | Ready |
| Cursor IDE | Ready |
| Git | Ready |
| GitHub CLI | Ready |
| Google Cloud CLI | Verified |
| GCP CLI authentication | Verified |
| Application Default Credentials | Verified |
| Terraform CLI | Verified |
| GCP project accessibility | Verified |
| Required GCP APIs | Verified |
| Terraform Google provider authentication | Pending Lab 1 |

### 13. References

- [Google Cloud CLI Documentation](https://cloud.google.com/sdk/docs)
- [Google Cloud CLI Installation](https://cloud.google.com/sdk/docs/install)
- [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)
- [Google Cloud Authentication](https://cloud.google.com/docs/authentication)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Installation](https://developer.hashicorp.com/terraform/install)
- [Terraform Google Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [Homebrew Documentation](https://docs.brew.sh/)
- [GitHub CLI Documentation](https://cli.github.com/manual/)

---

**Last updated:** 29 November 2026

*Atlas Engineering Academy — Engineering Workstation Standards*


