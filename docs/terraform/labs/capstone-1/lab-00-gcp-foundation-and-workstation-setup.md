## 1. Objective

Establish a secure, cost-controlled Google Cloud environment and local engineering workstation for Terraform infrastructure development.

## 2. Completion Details

| Attribute | Details |
| --- | --- |
| Completion date | 27 November 2026 |
| Status | Complete — technical setup |
| Programme | Atlas Engineering Academy |
| Capstone | Terraform GCP Infrastructure Platform |
| Lab | Lab 0 — Foundation and Workstation Setup |

## 3. Environment Baseline

| Component | Configuration |
| --- | --- |
| GCP Project | `atlas-engineering-labs` |
| Region | `europe-west2` |
| Zone | `europe-west2-a` |
| Monthly budget alert target | £10 |
| Billing | Enabled |
| Terraform | `v1.17.2` |
| Terraform architecture | `darwin_arm64` |
| Terraform executable | `/opt/homebrew/bin/terraform` |
| Google Cloud CLI | `v593.0.0` at installation |
| Authentication | User-based Application Default Credentials (ADC) |
| Compute Engine API | Enabled |
| Cloud Storage API | Enabled |
| Existing VPC | Default auto-VPC |
| Existing VM instances | None |

> **Note:** The £10 monthly budget is an alerting threshold, not a hard spending limit. Final confirmation that the budget configuration was saved and correctly scoped to the lab project is outstanding.

## 4. Implementation Summary

### 4.1 GCP Project and Billing

- Created a dedicated GCP project.
- Linked a billing account.
- Selected a monthly budget of £10.
- Selected budget alert thresholds at 25%, 50%, 75% and 100%.
- Verified that project billing was enabled.

### 4.2 Google Cloud CLI

- Installed Google Cloud CLI using Homebrew.
- Authenticated the Google Cloud CLI.
- Selected the dedicated lab project.
- Enabled the Compute Engine API.
- Configured the London region and default zone.
- Verified Compute Engine API connectivity.

### 4.3 Authentication

- Configured Application Default Credentials (ADC).
- Configured the ADC quota project.
- Verified ADC access token generation without exposing the token.

### 4.4 Terraform Installation

- Installed Terraform using the official HashiCorp Homebrew tap.
- Verified the Terraform version.
- Verified the Terraform executable location.
- Verified the Terraform architecture.

### 4.5 Infrastructure Readiness

- Verified billing status.
- Verified existing Compute Engine resources.
- erified existing VPC networks.
- Verified Cloud Storage API availability.

## 5. Troubleshooting Record

### Incident 1 — Google Cloud CLI Not Available

#### Symptom

```text
zsh: command not found: gcloud
```

#### Impact

Google Cloud CLI commands could not be executed from the local engineering workstation.

#### Resolution

Installed Google Cloud CLI using Homebrew.

```bash
brew install --cask gcloud-cli
```

#### Verification

```bash
gcloud --version
```

#### Outcome

**Status:** Resolved.

Google oud CLI was successfully installed and accessible from the terminal.

---

### Incident 2 — Compute Engine API Disabled

#### Symptom

```text
reason: SERVICE_DISABLED
service: compute.googleapis.com
```

#### Impact

Google Cloud CLI could not retrieve Compute Engine project information or automatically configure the default region and zone.

#### Resolution

Enabled the Compute Engine API for the dedicated lab project.

```bash
gcloud services enable compute.googleapis.com \
  --project=atlas-engineering-labs
```

#### Verification

```bash
gcloud services list --enabled \
  --projecttlas-engineering-labs \
  --filter="config.name=compute.googleapis.com"
```

#### Expected Result

```text
NAME                    TITLE
compute.googleapis.com  Compute Engine API
```

#### Outcome

**Status:** Resolved.

The Compute Engine API was successfully enabled and verified.

---

### Incident 3 — Apparent Browser IAM Permissions Issue

#### Symptom

The Google Cloud Console reported a missing permission:

```text
resourcemanager.projects.get
```

#### Impact

The browser-based workflow appeared to be blocked by an IAM permissions issue.

#### Diagnostic Commands

```bash
gcloud auth list
```

```bash
gcud config list
```

```bash
gcloud projects describe atlas-engineering-labs
```

The CLI successfully retrieved the project metadata and subsequently enabled the Compute Engine API.

#### Findings

- The project existed and was active.
- CLI authentication was successful.
- The CLI identity had the required project read permission.
- The CLI identity could enable the Compute Engine API.
- The browser and CLI behaviour appeared inconsistent.

#### Root Cause

The exact cause of the browser permissions issue was not established.

A potential difference between the browser identity and the authenticated CLI identity was considered but not confirmed.

#### Resolution

Continued the environment configuration using the authenticated Google Cloud CLI.

No additional IAM permissions were required to complete the CLI-based setup.

#### Outcome

**Status:** CLI-based setup unblocked.

The underlying browser permissions issue remains unconfirmed.

#### Engineering Lesson

Investigate the effective identity and missing permission before requesting or assigning additional IAM roles.

Avoid unnecessary privilege escalation.

---

### Incident 4 — Terraform Not Available

#### Symptom

```text
zsh: command not found: terraform
```

#### Impact

Terraform commands could not be executed from the local engineering workstation.

#### Resolution

Added the official HashiCorp Homebrew tap and installed Terraform.

```bash
brew tap hashicorp/tap
```

```bash
brew install hashicorp/tap/terraform
```

#### Verification

```bash
terraform version
```

```bash
which terraform
```

#### Verified Results

```text
Terraform v1.17.2
on darwin_arm64
```

```text
/opt/homebrew/bin/terraform
```

#### Outcome

**Status:** Resolved.

Terraform was successfully installed and accessible from the terminal.

---

### 5.1 Troubleshooting Summary

| Incident | Symptom | Resolution | Status |
| --- | --- | --- | --- |
| 1 | Google Cloud CLI unavailable | Installed using Homebrew | Resolved |
| 2 | Compute Engine API disabled | Enabled the required API | Resolved |
| 3 | Apparent browser IAM issue | Continued using authenticated CLI | Workaround successful; root cause unconfirmed |
| 4 | Terraform unavailable | Installed using HashiCorp Homebrew tap | Resolved |

## 6. Security Considerations

### 6.1 Credential Management

- Application Default Credentials are stored outside the Git repository.
- Credential files and access tokens must not be committed or shared.
- Long-lived service account keys should be avoided.
- Production automation should use dedicated workload identities rather than personal credentials.

The local ADC credential file is stored at:

```text
~/.config/gcloud/application_default_credentials.json
```

> **Warning:** This file contains sensitive authentication credentials and must never be committed to GitHub or shared with other users.

### 6.2 Identity and Access Management

- Additional IAM privileges should not be requested unnecessarily.
- Authentication and authorisation must be treated as separate concepts.
- Effective identities should be verified before troubleshooting permissions.
- Least privilege should be maintained throughout infrastructure development.

### 6.3 Infrastructure Security

- Existing infrastructure was inspected before making changes.
- The default VPC remains unchanged.
- Infrastructure should be deployed into dedicated, explicitly defined networks.
- Existing resources should be understood before introducing Terraform-managed infrastructure.

### 6.4 Cost Management

- Budget alerts are not hard spending limits.
- Cloud resources should be monitored throughout the lab lifecycle.
- Unused resources should be removed when no longer required.
- Billing should be reviewed regularly.

The selected monthly budget alert thresholds were:

| Threshold | Amount |
| --- | ---: |
| 25% | £2.50 |
| 50% | £5.00 |
| 75% | £7.50 |
| 100% | £10.00 |

## 7. Readiness Verification

### 7.1 GCP Project and Billing

- [x] GCP project active.
- [x] Billing enabled.
- [x] Budget alert thresholds selected.
- [ ] Confirm budget configuration saved and scoped to the lab project.

### 7.2 Engineering Workstation

- [x] Google Cloud CLI installed.
- [x] CLI authentication verified.
- [x] Terraform installed.
- [x] Terraform version verified.
- [x] Terraform architecture verified.
- [x] Terraform executable location verified.

### 7.3 GCP Configuration

- [x] Compute Engine API enabled.
- [x] Region and zone configured.
- [x] Cloud Storage API enabled.

### 7.4 Authentication

- [x] Application Default Credentials configured.
- [x] ADC quota project configured.
- [x] ADC token generation verified.
- [ ] Terraform Google provider authentication verified — scheduled for Lab 1.

### 7.5 Infrastructure Baseline

- [x] Compute Engine resource queries successful.
- [x] Existing VPC identified.
- [x] Existing VM instances inspected.
- [x] No existing VM instances identified.

### 7.6 Final Infrastruure Readiness Commands

#### Verify Project Billing

```bash
gcloud billing projects describe atlas-engineering-labs
```

Verified result:

```text
billingEnabled: true
projectId: atlas-engineering-labs
```

#### Verify Existing Compute Engine Instances

```bash
gcloud compute instances list \
  --project=atlas-engineering-labs
```

Verified result:

```text
Listed 0 items.
```

#### Verify Existing VPC Networks

```bash
gcloud compute networks list \
  --project=atlas-engineering-labs
```

Verified result:

```text
NAME     SUBNET_MODE  BGP_ROUTING_MODE
default  AUTO         REGIONAL
```

#### Verify Cloud Storage API

```bash
gcloud services list --enabled \
  --project=atlas-engineering-labs \
  --filter="config.name=storage.googleapis.com"
```

Verified result:

```text
NAME                    TITLE
storage.googleapis.com  Cloud Storage API
```

### 7.7 Readiness Summary

| Component | Status |
| --- | --- |
| GCP project | Ready |
| Billing | Ready |
| Budget alerts | Final confirmation pending |
| Google Cloud CLI | Ready |
| Compute Engine API | Ready |
| Cloud Storage API | Ready |
| Region and zone | Ready |
| Application Default Credentials | Ready |
| Terraform installation | Ready |
| Existing infrastructure baseline | Verified |
| Terraform Google provider authentication | Pending — Lab 1 |

> **Important:** Successful Google Cloud CLI authentication and ADC token generation do not independently confirm that Terraform can authenticate and perform all required Google Cloud API operations.

## 8. Lessons Learned

### 8.1 Technical Lessons

- Authentication does not automatically guarantee authorisation.
- GCP APIs must be enabled before relevant services can be managed.
- Google Cloud CLI credentials and Application Default Credentials are separate.
- Local CLI region and zone defaults do not replace explicit Terraform provider configuration.
- Successful credentialeneration does not guarantee permission to perform every cloud operation.
- Infrastructure deployment should begin with a verified environment baseline.

### 8.2 Troubleshooting Lessons

- Diagnostic evidence should guide IAM troubleshooting.
- Verify the effective identity before investigating permissions.
- Identify the underlying issue before applying corrective changes.
- Avoid requesting excessive IAM permissions.
- Verify the outcome after implementing a resolution.
- Distinguish between a confirmed root cause and a successful workaround.

### 8.3 Security and Cost Management Lessons

- Least privilege should be maintained during troubleshooting.
- Credentials must be protected throughout the infrastructure lifecycle.
- Cloud budget alerts must be supported by resource lifecycle and cost controls.
- Existing infrastructure should be inspected before deploying new resources.

### 8.4 Engineering Principles

The following engineering principles were reinforced throughout Lab 0:

1. Verify before deploying.
2. Diagnose before modifying.
3. Maintain least privilege.
4. Protect authentication credentials.
5. Establish a known infrastructure baseline.
6. Validate corrective actions.
7. Document confirmed findings separately from assumptions.
8. Consider security and cost throughout the infrastructure lifecycle.

## 9. Next Steps

Proceed to **Terraform Capstone 1 — Lab 1: Repository Structure and Provider Configuration**.

The next lab will verify Terraform's actual Google provider access before deploying infrastructure.

### 9.1 Lab 1 Objectives

- Establish the Terraform project directory structure.
- Define the root module configuration.
- Configure Terraform version constraints.
- Configure Google provider version constraints.
- Configure the GCP project, region and zone.
- Initialise the Terraform working directory.
- Generate and inspect the Terraform provider dependency lock file.
- Validate the Terraform configuration.
- Verify Google provider authentication using a read-only operation.
- Prepare the environment for reusable networking and compute modules.

### 9.2 Capstone Roadmap

| Lab | Description | Status |
| --- | --- | --- |
| Lab 0 | GCP Foundation and Workstation Setup | Complete — technical setup |
| Lab 1 | Repository Structure and Provider Configuration | Next |
| Lab 2 | Reusable Networking Module | Pending Lab 3 | Reusable Compute Module | Pending |
| Lab 4 | Module Composition and Dependencies | Pending |
| Lab 5 | Remote State and State Locking | Pending |
| Lab 6 | Module Testing and Validation | Pending |
| Lab 7 | Infrastructure Deployment and Verification | Pending |
| Lab 8 | Infrastructure Teardown and Retrospective | Pending |

---

## Document Information

| Attribute | Details |
| --- | --- |
| Programme | Atlas Engineering Academy |
| Document | Terraform Capstone 1 — Lab 0 |
| Document type | Practal Lab and Troubleshooting Record |
| Version | 1.0 |
| Created | 27 November 2026 |
| Last updated | 27 November 2026 |
| Status | Technical setup complete |
| Classification | Internal — Engineering Learning |
| Next lab | Lab 1 — Repository Structure and Provider Configuration |

---

*Atlas Engineering Academy — Cloud Infrastructure and Platform Engineering Programme*

