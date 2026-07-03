# Admin UI — VPN Access Control Panel

A lightweight web-based admin panel for the security team to manage group-level access permissions without directly editing DynamoDB.

## Purpose

When users connect to the VPN, the Connect Handler Lambda looks up the `GroupPermissions` DynamoDB table to determine what firewall rules to provision. This Admin UI provides a visual interface to manage those permission entries — creating groups, defining which IP/CIDR destinations and ports each group can access, and removing access when no longer needed.

**Without this UI**, the security team would need to manually write JSON items into DynamoDB via the console or CLI. **With this UI**, they get a simple form-based interface.

## What It Does

- **View groups** — See all defined groups and their current permission rules
- **Create groups** — Add new groups that map to SAML IdP group names
- **Add rules** — Grant a group access to a specific destination IP/CIDR on specific ports (TCP/UDP)
- **Remove rules** — Revoke access by removing individual rules
- **Delete groups** — Remove entire group definitions
- **Local mode** — Test and preview changes in the browser (saved to localStorage) before pushing to DynamoDB

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│  Admin UI (index.html)                                         │
│  Static HTML + JS — hosted locally or on S3/CloudFront         │
└──────────────────────────────┬────────────────────────────────┘
                               │ REST API calls
                               ▼
┌───────────────────────────────────────────────────────────────┐
│  API Gateway (Regional)                                        │
│  Endpoints:                                                    │
│    GET    /groups              — List all groups                │
│    GET    /groups/{groupName}  — Get single group details      │
│    PUT    /groups/{groupName}  — Create or update a group      │
│    DELETE /groups/{groupName}  — Delete a group                 │
└──────────────────────────────┬────────────────────────────────┘
                               │ Lambda proxy integration
                               ▼
┌───────────────────────────────────────────────────────────────┐
│  Lambda Function (Python 3.12)                                 │
│  Reads/writes the GroupPermissions DynamoDB table               │
└──────────────────────────────┬────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────┐
│  DynamoDB: GroupPermissions Table                               │
│                                                                │
│  PK: group_name (String)                                       │
│  Attributes:                                                   │
│    permissions — JSON array of access rules                    │
│    description — Group description                             │
│                                                                │
│  Example item:                                                 │
│  {                                                             │
│    "group_name": "Developers",                                 │
│    "permissions": [                                            │
│      {                                                         │
│        "destination": "10.100.1.0/24",                         │
│        "ports": [22, 80, 443],                                 │
│        "protocol": "tcp",                                      │
│        "description": "Workload Subnet"                        │
│      }                                                         │
│    ]                                                           │
│  }                                                             │
└───────────────────────────────────────────────────────────────┘
```

## Deployment

### Step 1: Deploy the Admin API stack

```bash
aws cloudformation create-stack \
  --stack-name NHA-CVPN-AdminAPI \
  --template-body file://admin-ui/cfn-admin-api.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=GroupPermissionsTableName,ParameterValue=POC-GroupPermissions \
  --region ap-south-1
```

### Step 2: Get the API URL

```bash
aws cloudformation describe-stacks \
  --stack-name NHA-CVPN-AdminAPI \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" \
  --output text
```

### Step 3: Open the UI

1. Open `admin-ui/index.html` in your browser (no server needed — it's a standalone HTML file)
2. Paste the API URL from Step 2 into the "API Gateway URL" field
3. Click **Connect**
4. You should see the groups loaded from DynamoDB

## Usage

### Managing Groups

1. Click **"+ New Group"** to create a new group
2. Enter the group name (must match the SAML group name exactly, case-sensitive)
3. Click **Create Group**

### Managing Access Rules

1. Select a group from the tabs
2. Click **"+ Add Rule"** to grant access
3. Fill in:
   - **Destination** — IP or CIDR (e.g., `10.100.1.50/32` for a single host, `10.100.0.0/16` for a subnet)
   - **Ports** — Comma-separated port numbers (e.g., `22, 80, 443`)
   - **Protocol** — TCP or UDP
   - **Description** — Friendly name for the resource
4. Click **Add**

The rule is immediately saved to DynamoDB. The next time a user from that group connects to the VPN, the Connect Handler Lambda will pick up the new rule and provision a corresponding Network Firewall rule.

### Removing Access

Click **Remove** on any rule. The change takes effect on the user's next VPN connection (existing connections retain their current rules until they disconnect).

## Security Considerations

- The API currently uses `AuthorizationType: NONE` — suitable for POC behind a corporate network
- For production, add IAM auth, Cognito authorizer, or API key authentication
- Consider hosting the HTML on a private S3 bucket with CloudFront and OAC
- Restrict API Gateway access via resource policy to your corporate IP range

## Local Mode

If you don't want to deploy the API stack yet, click **"Use Local Mode"** in the UI. Changes are saved to your browser's localStorage. You can use this to prototype your group/permission structure before deploying.
