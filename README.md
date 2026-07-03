# AWS Client VPN + Transit Gateway + Network Firewall — Per-User Port-Based Access Control

A CloudFormation-based solution demonstrating **granular port-level access control per user/user-group** using AWS Client VPN natively terminated on Transit Gateway with AWS Network Firewall (Suricata stateful rules) for centralized enforcement.

## Architecture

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
├── cfn-dynamic-port-access.yaml       # CloudFormation template (SAML + mutual cert, dynamic rules)
├── docs/
│   ├── architecture-diagram.md        # Architecture diagrams (Mermaid — rendered by GitHub)
│   ├── design-document.md             # Detailed design document
│   ├── cost-breakdown.md              # Monthly cost estimates and optimization options
│   ├── testing-guide.md               # End-to-end testing walkthrough
│   └── saml-setup-guide.md            # IAM Identity Center SAML configuration
├── admin-ui/
│   ├── README.md                      # Admin panel deployment and usage guide
│   ├── cfn-admin-api.yaml             # Admin API CloudFormation template
│   └── index.html                     # Admin UI for managing group permissions
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Prerequisites

- AWS Account with permissions to create VPC, TGW, Client VPN, Network Firewall, Lambda, DynamoDB, ACM PCA
- AWS CLI v2 configured with appropriate credentials
- Region: `ap-south-1` (Mumbai) — adjust parameters for other regions
- OpenVPN-compatible client (AWS VPN Client, Tunnelblick, or OpenVPN Connect)

## Deployment

### Deploy (Certificate-Only Auth)

```bash
aws cloudformation create-stack \
  --stack-name NHA-CVPN-ANF \
  --template-body file://cfn-dynamic-port-access.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --region ap-south-1
```

### Deploy with SAML (Certificate + Federated Auth)

```bash
aws cloudformation create-stack \
  --stack-name NHA-CVPN-ANF \
  --template-body file://cfn-dynamic-port-access.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=SAMLProviderArn,ParameterValue=arn:aws:iam::ACCOUNT_ID:saml-provider/ClientVPN-IdP \
  --region ap-south-1
```

See [docs/saml-setup-guide.md](docs/saml-setup-guide.md) for creating the IAM SAML provider.

## Post-Deployment

### 1. Download Client Certificates

```bash
mkdir -p ~/poc-clientvpn && cd ~/poc-clientvpn

aws secretsmanager get-secret-value \
  --secret-id POC-DynAccess/ClientCert \
  --query SecretString --output text > client-cert.pem

aws secretsmanager get-secret-value \
  --secret-id POC-DynAccess/ClientKey \
  --query SecretString --output text > client-key.pem

aws secretsmanager get-secret-value \
  --secret-id POC-DynAccess/CAChain \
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

Connect using AWS VPN Client, Tunnelblick, or OpenVPN Connect, then verify port access using the `WorkloadEC2PrivateIp` from the stack outputs:

```bash
# Get the target EC2 IP from stack outputs
TARGET_IP=$(aws cloudformation describe-stacks \
  --stack-name NHA-CVPN-ANF \
  --query "Stacks[0].Outputs[?OutputKey=='WorkloadEC2PrivateIp'].OutputValue" \
  --output text)

# Developer (10.200.0.x) — should connect
nc -zv -w 10 $TARGET_IP 22    # ✅ SSH allowed
nc -zv -w 10 $TARGET_IP 443   # ✅ HTTPS allowed
nc -zv -w 10 $TARGET_IP 5432  # ❌ PostgreSQL blocked

# DBA (10.200.1.x) — should connect
nc -zv -w 10 $TARGET_IP 5432  # ✅ PostgreSQL allowed
nc -zv -w 10 $TARGET_IP 22    # ❌ SSH blocked
```

See [docs/testing-guide.md](docs/testing-guide.md) for the complete testing walkthrough.

## Admin UI — Managing Group Permissions

The `admin-ui/` folder contains a web-based Admin Panel for the security team to manage per-group access rules without directly editing DynamoDB.

**What it provides:**
- View, create, and delete user groups
- Add or remove port-level access rules per group (destination IP/CIDR + ports + protocol)
- Changes are immediately persisted to the `GroupPermissions` DynamoDB table
- New rules take effect on the user's next VPN connection

**Quick start:**

```bash
# 1. Deploy the Admin API stack
aws cloudformation create-stack \
  --stack-name NHA-CVPN-AdminAPI \
  --template-body file://admin-ui/cfn-admin-api.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters ParameterKey=GroupPermissionsTableName,ParameterValue=POC-GroupPermissions \
  --region ap-south-1

# 2. Get the API URL
aws cloudformation describe-stacks \
  --stack-name NHA-CVPN-AdminAPI \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" --output text

# 3. Open admin-ui/index.html in a browser, paste the API URL, click Connect
```

See [admin-ui/README.md](admin-ui/README.md) for full deployment and usage details.

## Access Control Matrix

| SAML Group | SSH (22) | HTTP (80) | HTTPS (443) | PostgreSQL (5432) | MySQL (3306) | RDP (3389) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Developers | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| DBAdmins | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Developers + DBAdmins (multi-group) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| No matching rules | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

> Access is determined by SAML group membership, not by IP range. Users get dynamic IPs; per-user firewall rules are created at connect time based on their group permissions.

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
| [Testing Guide](docs/testing-guide.md) | End-to-end testing walkthrough |
| [SAML Setup Guide](docs/saml-setup-guide.md) | IAM Identity Center SAML configuration |
| [Admin UI Guide](admin-ui/README.md) | Admin panel deployment and usage |

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Disclaimer

This is a proof-of-concept implementation. For production use, review and harden security configurations, enable multi-AZ for high availability, and follow your organization's security and compliance requirements.
