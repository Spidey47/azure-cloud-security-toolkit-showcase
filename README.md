# Azure Cloud Security Toolkit

**Version:** 1.0.0  
**Platform:** Microsoft Azure  
**Language:** Python 3.12  
**Report format:** PDF

## Overview

Azure Cloud Security Toolkit is a lightweight Python-based tool that evaluates selected Microsoft Azure security configurations and generates a PDF assessment report.

It supports two assessment modes:

- **Sample mode** evaluates the included demonstration JSON data without connecting to Azure.
- **Live mode** authenticates to Azure, collects selected configuration information from a subscription, runs the security checks, and generates a report.

The toolkit is intended to help cloud engineers and administrators identify selected configuration risks and review suggested remediation steps.

## Validation

The toolkit has been **validated against a real Microsoft Azure subscription** using live Azure resource data. The live validation exercised the implemented collectors and checks across Storage Accounts, Network Security Groups, role assignments, Key Vaults, and monitoring configuration.

The automated test suite also passed **36 tests** in the development environment. These results demonstrate that the tested workflows ran successfully in that environment; they do not guarantee compatibility with every Azure tenant, resource configuration, permission model, or Python environment.

## Features

- Azure Storage Account security checks
- Network Security Group (NSG) security checks
- Identity and privileged role assignment checks
- Azure Key Vault security checks
- Monitoring and diagnostic configuration checks
- Azure Activity Log Alert checks
- Automated findings with severity classification
- PDF security assessment report generation
- Sample-data and live-subscription assessment modes

## Security checks

| Area | Selected checks |
|---|---|
| Storage | Public blob access, HTTPS-only configuration, and selected storage security settings |
| Network | NSG rules and exposure of selected sensitive ports |
| Identity | Selected privileged role assignments, including Owner and Contributor access |
| Key Vault | Network access, firewall configuration, purge protection, and RBAC settings |
| Monitoring | Diagnostic settings and logging configuration |
| Subscription monitoring | Activity Log Alert configuration |

The toolkit checks selected configurations only. It is not a complete Azure security audit or a comprehensive CSPM solution.

## Requirements

- Python 3.12 recommended
- An active Microsoft Azure subscription for live assessments
- Azure CLI for the documented local authentication workflow
- Internet connectivity to install dependencies and access Azure APIs

## Installation

1. Download and extract the toolkit ZIP file.
2. Open PowerShell or another terminal in the extracted `azure-cloud-security-toolkit` project directory.
3. Create and activate a virtual environment.

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

4. Install the project dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run a sample assessment

Sample mode uses the JSON files in `sample_data/`. It does not connect to Azure and does not assess your own subscription.

```bash
python main.py --mode sample
```

The PDF report is generated at:

```text
reports/azure_security_assessment.pdf
```

## Run a live Azure assessment

Live mode connects to the Azure subscription you specify. The toolkit uses Azure SDK authentication through `DefaultAzureCredential`; the documented local workflow uses the Azure CLI credential.

### 1. Install and sign in to Azure CLI

Install Azure CLI if it is not already installed, then sign in:

```powershell
az login
```

If you have access to multiple subscriptions, select the subscription you intend to assess:

```powershell
az account set --subscription YOUR_SUBSCRIPTION_ID
```

Check the active account and subscription:

```powershell
az account show --output table
```

### 2. Run the assessment

From the project root, run:

```powershell
python main.py --mode live --subscription-id YOUR_SUBSCRIPTION_ID
```

Replace `YOUR_SUBSCRIPTION_ID` with the ID of the subscription you want to assess. Do not share subscription IDs, credentials, or access tokens publicly.

The toolkit collects the selected accessible configuration data, runs its implemented checks, displays a summary, and generates a PDF report.

### 3. View the report

```text
reports/azure_security_assessment.pdf
```

The report may contain subscription identifiers, resource names, or principal identifiers. Review and redact sensitive information before sharing it.

## Azure permissions

The identity used for live assessment needs read access to the Azure resources and subscription-level configuration queried by the toolkit, including:

- Storage resources
- Network Security Groups
- Key Vault resources
- Role assignments and role definitions
- Monitoring configuration and Activity Log Alerts

Use an appropriately scoped read-only identity and grant only the permissions required by your environment. Do not grant Owner or Contributor permissions solely to run this toolkit. The exact permissions needed can vary with the resources, Azure APIs, and tenant configuration. If an API returns an authorization error, ask your Azure administrator to review the missing read permissions at the narrowest practical scope.

The toolkit is designed to collect configuration information and report findings; it does not apply remediation changes to Azure resources.

## Understanding the PDF report

The report includes an executive summary, finding counts by severity, a risk distribution chart, detailed findings, descriptions, recommended actions, and an assessment disclaimer.

### Severity levels

| Severity | Meaning |
|---|---|
| Critical | A potentially severe security issue |
| High | A significant security concern |
| Medium | A configuration that needs attention or review |
| Low | A lower-priority security concern |

### Finding status

| Status | Meaning |
|---|---|
| FAIL | An implemented check identified a condition that does not meet its configured expectation |
| REVIEW | The finding requires manual verification or context before treating it as a confirmed issue |
| PASS | A check passed, where a passing result is implemented |

A finding marked `REVIEW` should not automatically be treated as a confirmed vulnerability. Review each finding in the context of your architecture and security requirements before taking action.

## Project structure

```text
azure-cloud-security-toolkit/
├── src/
│   ├── checks/
│   ├── collectors/
│   ├── reporting/
│   ├── azure_auth.py
│   └── assessment_runner.py
├── sample_data/
├── tests/
├── reports/
├── main.py
├── requirements.txt
└── README.md
```

## Run the tests

The project includes automated tests for security checks, collectors, and PDF reporting.

```bash
pytest -v
```

## Limitations and disclaimer

- The toolkit covers selected Azure security configurations, not every Azure service or security control.
- Findings depend on the configuration information accessible to the authenticated identity.
- Resources that are absent, unsupported, or inaccessible cannot be assessed.
- A lack of findings does not guarantee that a resource or subscription is secure.
- Findings and recommendations should be reviewed by a qualified administrator before remediation.
- The toolkit is not a formal security audit, compliance certification, or guarantee of security.
- Live assessment results reflect the Azure environment and permissions at the time the assessment is run.

## Security and privacy

- Keep Azure credentials and authentication tokens private.
- Do not commit credentials, tokens, or sensitive configuration data to source control.
- Review generated reports before sharing them; they may contain subscription IDs, resource names, or principal IDs.
- Use a read-only identity with appropriately scoped permissions for live assessments.

## Version

**Azure Cloud Security Toolkit — Version 1.0.0**

Initial release providing selected Azure security configuration checks, sample-data assessment, live subscription assessment, automated tests, and PDF report generation.