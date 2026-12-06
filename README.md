# Azure DevOps and GitHub Pipeline Sandbox

[![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipelines-0078D7?logo=azuredevops&logoColor=white)](https://azure.microsoft.com/products/devops/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Automation-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

A sandbox repository for experimenting with Terraform parent/child modules and CI/CD automation across Azure DevOps and GitHub.

## Module catalogue

The `child_module/` directory contains resource-focused module examples:

- Azure Resource Group
- Virtual Network
- Subnet
- Network Interface
- Public IP
- Virtual Machine

The `parent_module/` directory composes child modules into a higher-level infrastructure deployment.

## Architecture

```mermaid
flowchart TB
  Code[Terraform Source] --> Pipeline[CI Pipeline]
  Pipeline --> Checks[Format / Init / Validate]
  Checks --> Parent[Parent Module]
  Parent --> RG[Resource Group Module]
  Parent --> VNet[VNet Module]
  Parent --> Subnet[Subnet Module]
  Parent --> NIC[NIC and Public IP Modules]
  Parent --> VM[Virtual Machine Module]
  VM --> Azure[Microsoft Azure]
```

## Prerequisites

- Terraform CLI
- Azure CLI and an authenticated subscription
- Azure permissions for the resources being tested
- GitHub Actions or Azure DevOps project, depending on the pipeline experiment

## Run the parent module

```bash
cd parent_module
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
```

Apply only after reviewing the plan:

```bash
terraform apply
```

## Pipeline setup

Before enabling automated deployment:

1. Configure an Azure service connection or workload identity federation.
2. Configure a remote Terraform backend for team use.
3. Store sensitive inputs in protected pipeline variables or a secret manager.
4. Run formatting, validation and IaC security scans on pull requests.
5. Publish a saved Terraform plan and require approval before applying it.

## Security

- Do not commit `.tfstate`, plan files, private keys or real `.tfvars` files.
- Scope the pipeline identity to the target resource groups.
- Use approval gates for shared environments.
- Keep provider versions and the lock file under version control.

## Current scope

This is a pipeline and Terraform module sandbox. Confirm the exact workflow files under `.github/workflows` and the configured Azure DevOps pipeline before treating any deployment stage as active.

## License

See [LICENSE](LICENSE).

## Security scan status

The Checkov job currently reports three baseline findings in the sample Windows VM and subnet modules. The scan remains visible but non-blocking while the lab configuration is being remediated. Treat those findings as open work; do not use this sample as a production landing zone until they are addressed.

## Credential exposure remediation

An earlier workflow revision contained an Azure service-principal secret directly in YAML. The current workflow no longer contains that credential and performs backend-free validation only. Because previous commits may still retain the old value, immediately revoke/rotate that service-principal secret in Microsoft Entra ID, audit its sign-in/activity logs, and consider rewriting Git history before making the repository public. Never reuse the old secret.
