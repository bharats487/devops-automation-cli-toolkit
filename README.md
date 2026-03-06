# DevOps Automation CLI Toolkit

[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)](https://python.org/)
[![Boto3](https://img.shields.io/badge/AWS-Boto3-orange?logo=amazonaws)](https://boto3.amazonaws.com/)
[![Azure SDK](https://img.shields.io/badge/Azure-SDK-blue?logo=microsoftazure)](https://github.com/Azure/azure-sdk-for-python)
[![Click](https://img.shields.io/badge/CLI-Click-black)](https://click.palletsprojects.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Professional Python-based DevOps automation CLI toolkit for AWS and Azure operations. Provides a unified command interface for infrastructure management, cost reporting, incident response, deployment automation, backup validation, and compliance scanning — replacing manual Console operations with scriptable, auditable commands.

---

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                     DEVOPS AUTOMATION TOOLKIT                    │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  CLI INTERFACE (Click)                   │  │
│  │                                                          │  │
│  │  devopsctl aws    devopsctl azure    devopsctl k8s       │  │
│  │  devopsctl cost   devopsctl sec      devopsctl deploy    │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│  ┌──────────────┬────────────┴────────────┬──────────────────┐  │
│  │  AWS Module  │     Azure Module        │   K8s Module     │  │
│  │              │                         │                  │  │
│  │  Boto3       │  Azure SDK for Python   │  kubernetes      │  │
│  │  EC2/S3/EKS  │  ARM / Resource Graph  │  python-client   │  │
│  │  Cost Expl.  │  AKS / Cost Mgmt       │  Helm SDK        │  │
│  └──────────────┴─────────────────────────┴──────────────────┘  │
│                              │                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               OUTPUT & REPORTING                         │  │
│  │  Rich terminal │ JSON/CSV export │ HTML reports │ Slack  │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Features

- **AWS Operations** – EC2 AMI management, RDS snapshots, EKS node drain/cordon, S3 lifecycle enforcement
- **Azure Operations** – VM deallocate schedules, AKS upgrade automation, resource group cleanup
- **Cost Reporting** – AWS Cost Explorer + Azure Cost API unified cost dashboard with anomaly detection
- **Incident Response** – Automated runbooks: isolate EC2, revoke IAM, quarantine S3, snapshot before termination
- **Deployment Automation** – Deploy Helm charts, trigger CodePipeline, manage App Service slots
- **Backup Validation** – Verify RDS, DynamoDB, and Azure SQL backup completion and integrity
- **Compliance Scanner** – Check security group rules, public S3 buckets, unencrypted EBS, stale IAM keys
- **Kubernetes Ops** – Node maintenance mode, pod eviction, resource usage reports, namespace summary
- **Secret Rotation** – Automated AWS Secrets Manager and Azure Key Vault secret rotation with zero-downtime
- **Notification Integrations** – Slack, Teams, PagerDuty, and email notifications for all operations

---

## Repository Structure

```
devops-automation-cli-toolkit/
├── README.md
├── .gitignore
├── pyproject.toml                  # Project configuration (PEP 621)
├── poetry.lock
│
├── devopsctl/
│   ├── __init__.py
│   ├── cli.py                      # Main Click CLI entry point
│   │
│   ├── aws/
│   │   ├── __init__.py
│   │   ├── ec2.py                  # EC2 operations
│   │   ├── s3.py                   # S3 management
│   │   ├── rds.py                  # RDS snapshot/backup
│   │   ├── eks.py                  # EKS cluster operations
│   │   ├── iam.py                  # IAM audit & rotation
│   │   └── cost.py                 # Cost Explorer queries
│   │
│   ├── azure/
│   │   ├── __init__.py
│   │   ├── compute.py              # VM operations
│   │   ├── aks.py                  # AKS management
│   │   ├── storage.py              # Blob storage
│   │   └── cost.py                 # Azure Cost Management
│   │
│   ├── kubernetes/
│   │   ├── __init__.py
│   │   ├── nodes.py                # Node management
│   │   ├── pods.py                 # Pod operations
│   │   └── reports.py              # Resource reporting
│   │
│   ├── incident/
│   │   ├── __init__.py
│   │   ├── isolate.py              # Incident isolation
│   │   └── runbooks.py             # Automated runbooks
│   │
│   └── utils/
│       ├── output.py               # Rich terminal output
│       ├── notify.py               # Slack/Teams notifications
│       └── config.py               # Configuration management
│
├── tests/
│   ├── test_aws_ec2.py
│   ├── test_azure_compute.py
│   └── conftest.py
│
├── .github/
│   └── workflows/
│       ├── tests.yml               # pytest + coverage
│       ├── release.yml             # PyPI publish
│       └── security-scan.yml
│
└── docs/
    ├── commands-reference.md
    ├── configuration.md
    └── examples/
```

---

## Quick Start

```bash
# Install using pip
pip install devopsctl

# Or install from source
git clone https://github.com/bharats487/devops-automation-cli-toolkit.git
cd devops-automation-cli-toolkit
pip install -e ".[dev]"

# Configure
export AWS_PROFILE=devops
export AZURE_SUBSCRIPTION_ID=your-subscription-id
devopsctl config init

# Example commands
# List EC2 instances with cost
devopsctl aws ec2 list --region us-east-1 --show-cost

# Generate cost report
devopsctl cost report --cloud aws --period 30d --format html --output report.html

# Audit IAM credentials older than 90 days
devopsctl aws iam audit --days 90 --action report

# Rotate Secrets Manager secret
devopsctl aws secrets rotate --secret-name prod/db-password

# Kubernetes node maintenance mode
devopsctl k8s node drain --node node-1 --grace-period 60

# Incident response: isolate compromised EC2
devopsctl incident isolate-ec2 --instance-id i-0abc123 --notify slack

# Check for public S3 buckets (compliance)
devopsctl aws s3 compliance-check --fix-public
```

---

## GitHub CLI — Create & Upload

```bash
gh repo create devops-automation-cli-toolkit \
  --public \
  --description "Python CLI toolkit for AWS and Azure DevOps automation — cost reporting, incident response, compliance scanning, secret rotation, and Kubernetes operations"

gh repo edit bharats487/devops-automation-cli-toolkit \
  --add-topic python \
  --add-topic aws \
  --add-topic azure \
  --add-topic cli \
  --add-topic automation \
  --add-topic devops \
  --add-topic boto3 \
  --add-topic kubernetes

git init && git checkout -b main
git add . && git commit -m "feat: DevOps automation CLI toolkit initial release"
git remote add origin https://github.com/bharats487/devops-automation-cli-toolkit.git
git push -u origin main
```

---

## License

MIT License — see [LICENSE](LICENSE)
