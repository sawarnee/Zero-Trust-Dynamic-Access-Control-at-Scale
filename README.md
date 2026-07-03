# AWS Client VPN + Transit Gateway + Network Firewall — Per-User Port-Based Access Control

A CloudFormation-based solution demonstrating **granular port-level access control per user/user-group** using AWS Client VPN natively terminated on Transit Gateway with AWS Network Firewall (Suricata stateful rules) for centralized enforcement.

## Architecture

![Architecture Overview](docs/architecture-diagram.md)

> See [docs/architecture-diagram.md](docs/architecture-diagram.md) for the full architecture diagram with traffic flows, CIDR allocation, and access control matrix (rendered natively by GitHub as Mermaid diagrams).

```
Remote Users ──► Client VPN (TGW, No SNAT) ──► Transit Gateway ──► Network Firewall ──► Workload VPC
                                                                         │
                                                              Suricata Rules:
                                                              • Dev → SSH, HTTP, HTTPS ✅
                                                              • DBA → PostgreSQL, MySQL ✅
                                                              • All other → DROP ❌
```

## Key Features

- **Source IP preservation** — Client VPN terminates natively on Transit Gateway (no SNAT), enabling per-user firewall rules based on assigned IP
- **Port-level granularity** — Network Firewall Suricata rules control access at the individual port level per user group
- **Centralized enforcement** — Single inspection point for all VPN traffic; workload accounts don't manage per-user rules
- **Multi-account ready** — Transit Gateway shared via AWS RAM to workload accounts across the organization
- **SAML-ready** — Supports federated authentication with IAM Identity Center for automatic group-based access
- **Full audit trail** — DynamoDB session tracking + CloudWatch logs for all connection and access events

## Repository Structure

```
├── cloudformation-clientvpn-tgw-firewall.yaml   # Main CloudFormation template (POC - static rules)
├── cfn-dynamic-port-access.yaml                 # Production-ready template (dynamic per-user rules)
├── docs/
│   ├── architecture-diagram.md                  # Architecture diagrams (Mermaid)
│   ├── design-document.md                       # Detailed design document
│   ├── cost-breakdown.md                        # Monthly cost estimates
│   ├── testing-guide.md                         # CLI-based testing guide
│   ├── testing-guide-console.md                 # Console/GUI-based testing guide
│   ├── saml-setup-guide.md                      # SAML IdP configuration guide
│   └── saml-setup-detailed.md                   # Step-by-step SAML setup with screenshots
├── admin-ui/
│   ├── cfn-admin-api.yaml                       # Admin API CloudFormation template
│   └── index.html                               # Admin UI for managing group permissions
├── .gitignore
├── LICENSE
└── README.md
```

## Prerequisites

- AWS Account with permissions to create VPC, TGW, Client VPN, Network Firewall, Lambda, DynamoDB, ACM PCA
- AWS CLI v2 configured with appropriate credentials
- Region: `ap-south-1` (Mumbai) — adjust parameters for other regions
- Python 3.12 (for Lambda layer build)
- OpenVPN-compatible client (AWS VPN Client, Tunnelblick, or OpenVPN Connect)

### Build the Lambda Layer

The certificate generator Lambda requires the Python `cryptography` library as a Lambda Layer:

```bash
mkdir -p lambda-layer/python && cd lambda-layer

pip install \
  --platform manylinux2014_x86_64 \
  --target python \
  --implementation cp \
  --python-version 3.12 \
  --only-binary=:all: \
  cryptography

zip -r cryptography-layer.zip python/

# Upload to S3 (replace ACCOUNT_ID)
aws s3 mb s3://poc-lambda-layers-ACCOUNT_ID --region ap-south-1
aws s3 cp cryptography-layer.zip s3://poc-lambda-layers-ACCOUNT_ID/cryptography-layer.zip
```

## Deployment

### Quick Deploy (POC — Static Rules)

```bash
aws cloudformation create-stack \
  --stack-name NHA-CVPN-ANF \
  --template-body file://cloudformation-clientvpn-tgw-firewall.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --region ap-south-1
```

### Production Deploy (Dynamic Per-User Rules)

```bash
aws cloudformation create-stack \
  --stack-name NHA-CVPN-ANF-Dynamic \
  --template-body file://cfn-dynamic-port-access.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=SAMLProviderArn,ParameterValue=arn:aws:iam::ACCOUNT_ID:saml-provider/ClientVPN-IdP \
  --region ap-south-1
```

## Post-Deployment

### 1. Download Client Certificates

```bash
mkdir -p ~/poc-clientvpn && cd ~/poc-clientvpn

aws secretsmanager get-secret-value \
  --secret-id POC-ClientVPN/ClientCertificate \
  --query SecretString --output text > client-cert.pem

aws secretsmanager get-secret-value \
  --secret-id POC-ClientVPN/ClientPrivateKey \
  --query SecretString --output text > client-key.pem

aws secretsmanager get-secret-value \
  --secret-id POC-ClientVPN/CACertificateChain \
  --query SecretString --output text > ca-chain.pem
```

### 2. Generate .ovpn Configuration

```bash
ENDPOINT_ID=$(aws cloudformation describe-stacks \
  --stack-name NHA-CVPN-ANF \
  --query "Stacks[0].Outputs[?OutputKey=='ClientVpnEndpointId'].OutputValue" \
  --output text)

aws ec2 export-client-vpn-client-configuration \
  --client-vpn-endpoint-id $ENDPOINT_ID \
  --output text > client-config.ovpn

# Embed certificates
echo "<cert>" >> client-config.ovpn
cat client-cert.pem >> client-config.ovpn
echo "</cert>" >> client-config.ovpn
echo "<key>" >> client-config.ovpn
cat client-key.pem >> client-config.ovpn
echo "</key>" >> client-config.ovpn
```

### 3. Connect & Test

Connect using AWS VPN Client, Tunnelblick, or OpenVPN Connect, then verify:

```bash
# Developer (10.200.0.x) — should connect
telnet 10.100.1.100 22    # ✅ SSH allowed
telnet 10.100.1.100 443   # ✅ HTTPS allowed
telnet 10.100.1.100 5432  # ❌ PostgreSQL blocked

# DBA (10.200.1.x) — should connect
telnet 10.100.1.100 5432  # ✅ PostgreSQL allowed
telnet 10.100.1.100 22    # ❌ SSH blocked
```

See [docs/testing-guide.md](docs/testing-guide.md) for the complete testing walkthrough.

## Access Control Matrix

| Source Group | SSH (22) | HTTP (80) | HTTPS (443) | PostgreSQL (5432) | MySQL (3306) | RDP (3389) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Developers (10.200.0.0/24) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| DBAdmins (10.200.1.0/24) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Any other | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

## Cost Estimate

| Component | Monthly Cost |
|-----------|-------------|
| AWS Client VPN (80 avg concurrent) | ~$923 |
| AWS Network Firewall (2 AZ) | ~$580 |
| ACM Private CA | ~$400 |
| Transit Gateway (3 attachments) | ~$154 |
| Other (CloudWatch, Lambda, DynamoDB) | ~$46 |
| **Total** | **~$2,103/month** |

> ⚠️ **ACM Private CA costs ~$400/month.** Delete the stack promptly after testing. See [docs/cost-breakdown.md](docs/cost-breakdown.md) for detailed estimates and optimization options.

## Cleanup

```bash
aws cloudformation delete-stack --stack-name NHA-CVPN-ANF --region ap-south-1
```

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture Diagram](docs/architecture-diagram.md) | Visual architecture with Mermaid diagrams |
| [Design Document](docs/design-document.md) | Detailed design, data flows, capacity planning |
| [Cost Breakdown](docs/cost-breakdown.md) | Per-component cost analysis and optimization |
| [Testing Guide (CLI)](docs/testing-guide.md) | Step-by-step testing with AWS CLI |
| [Testing Guide (Console)](docs/testing-guide-console.md) | Console/GUI-based testing for non-CLI users |
| [SAML Setup Guide](docs/saml-setup-guide.md) | IAM Identity Center SAML configuration |
| [SAML Setup (Detailed)](docs/saml-setup-detailed.md) | Detailed step-by-step with every field |

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Disclaimer

This is a proof-of-concept implementation. For production use, review and harden security configurations, enable multi-AZ for high availability, and follow your organization's security and compliance requirements.
