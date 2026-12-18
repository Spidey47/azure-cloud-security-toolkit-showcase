# Azure Cloud Security Toolkit

A Python-based toolkit designed to assess selected Azure cloud security configurations and generate structured PDF security assessment reports.

Version: 1.0.0 — Early Access

## Project Overview

This project was independently developed to explore Azure cloud security assessment automation using Python and the Azure SDK.

The toolkit collects supported Azure configuration information, evaluates it against implemented security checks, and produces PDF assessment reports.

## Features

- Azure Storage security checks
- Network Security Group configuration checks
- Identity and privileged role assignment reviews
- Azure Key Vault security checks
- Monitoring and diagnostic configuration checks
- Automated findings with severity and status classifications
- PDF security assessment reports
- Live Azure subscription and sample-data assessment modes

## Technology Stack

- Python
- Microsoft Azure SDK
- Azure CLI
- Azure Identity
- ReportLab
- Pytest

## Test Results

27 automated tests passed.

The automated test suite covers security checks, collectors, monitoring checks and PDF report generation.

## Project Scope and Limitations

This toolkit implements selected Azure security configuration checks. It is not a comprehensive cloud security scanner, penetration-testing tool, formal security audit or compliance certification solution.

Not all implemented collectors have been validated against deployed live resources of their respective types.

## Commercial Release

The complete toolkit, including Python source code, automated tests, sample data and documentation, is available separately.

Product: https://harkham.gumroad.com/l/azure-security-toolkit

## License

This public repository is a project showcase. It does not contain or grant access to the complete commercial software.

The commercial toolkit is distributed separately under a proprietary license.

Copyright © 2026 Harkham Shariff. All rights reserved.
