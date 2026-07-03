# SAML Setup Guide — IAM Identity Center + Client VPN

This guide walks you through setting up AWS IAM Identity Center (SSO) as the SAML Identity Provider for the Client VPN endpoint.

> **Note:** The CloudFormation template (`cfn-dynamic-port-access.yaml`) already supports SAML natively via the `SAMLProviderArn` parameter. When you provide the SAML provider ARN during deployment, the endpoint is created with both mutual certificate and federated (SAML) authentication. No manual endpoint modification is needed.

---

## Overview

```
┌──────────────────────────────────┐
│  IAM Identity Center (SSO)       │
│                                  │
│  Users:                          │
│  • dev-user    → Developers      │
│  • dba-user    → DBAdmins        │
│  • net-user    → NetworkAdmins   │
│  • devops-user → Developers +    │
│                   DBAdmins       │
│  • audit-user  → Auditors        │
└──────────────────┬───────────────┘
                   │ SAML 2.0
                   ▼
┌──────────────────────────────────┐
│  Client VPN Endpoint             │
│  Auth: SAML + Mutual Cert        │
│  Groups passed in SAML assertion │
└──────────────────────────────────┘
```

---

## Step 1: Enable IAM Identity Center

1. Go to **AWS Console** → search **"IAM Identity Center"**
2. If you see "Enable", click it
3. Choose **"Enable with AWS Organizations"** (if you have Orgs) or **"Enable"** standalone
4. Wait for it to initialize (~30 seconds)
5. You will land on the IAM Identity Center dashboard

---

## Step 2: Create Groups

1. Left sidebar → **"Groups"** → **"Create group"**
2. Create each group one by one:

| Group Name | Description |
|-----------|-------------|
| `Developers` | Application developers — SSH, HTTP, HTTPS access |
| `DBAdmins` | Database administrators — PostgreSQL, MySQL access |
| `NetworkAdmins` | Network team — SSH, SNMP access |
| `Auditors` | Security auditors — HTTPS only access |

For each group: Click **"Create group"** → enter name and description → **Create**

---

## Step 3: Create Users

Left sidebar → **"Users"** → **"Add user"**

Create the following users:

| Username | Email | First Name | Last Name | Groups |
|----------|-------|-----------|-----------|--------|
| dev-user | dev-user@yourcompany.com | Dev | User | Developers |
| dba-user | dba-user@yourcompany.com | DBA | User | DBAdmins |
| net-user | net-user@yourcompany.com | Net | User | NetworkAdmins |
| devops-user | devops-user@yourcompany.com | DevOps | User | Developers, DBAdmins |
| audit-user | audit-user@yourcompany.com | Audit | User | Auditors |

For each user:

1. Click **"Add user"**
2. Fill in username, email, first name, last name
3. Password: Select **"Generate a one-time password that you can share with this user"**
4. Click **Next** → assign to the appropriate group(s)
5. Click **"Add user"**
6. **Copy the one-time password** shown — you will need it for the first login

**For devops-user:** Check BOTH **Developers** AND **DBAdmins** groups on the group assignment screen.

---

## Step 4: Create SAML Application for Client VPN

1. Left sidebar → **"Applications"** → **"Add application"**
2. Select **"I have an application I want to set up"** → **"SAML 2.0"** → **Next**
3. Configure the application:

| Field | Value |
|-------|-------|
| Display name | `ClientVPN-DynamicAccess` |
| Description | `SAML authentication for AWS Client VPN` |
| Application ACS URL | `http://127.0.0.1:35001` |
| Application SAML audience | `urn:amazon:webservices:clientvpn` |

**Why these values:**

- **ACS URL** `http://127.0.0.1:35001` — This is where the AWS VPN Client listens locally for the SAML response after browser-based login
- **Audience** `urn:amazon:webservices:clientvpn` — Standard audience URI that Client VPN expects

4. Under **AWS access portal details**: Leave Application URL empty, set visibility to **"Not visible"** (users connect via VPN client, not the web portal)
5. Click **"Submit"**

---

## Step 5: Configure Attribute Mappings

1. In the application you just created → **"Attribute mappings"** tab → **"Edit"**
2. Add or update these mappings:

| Application Attribute | Maps To | Format |
|----------------------|---------|--------|
| `Subject` | `${user:email}` | emailAddress |
| `Name` | `${user:email}` | unspecified |
| `FirstName` | `${user:givenName}` | unspecified |
| `LastName` | `${user:familyName}` | unspecified |
| `memberOf` | `${user:groups}` | unspecified |

> **Critical:** The `memberOf` → `${user:groups}` mapping is what sends group membership to Client VPN. Without this, the `groups` field in the Connect Handler Lambda event will be empty and no per-user rules will be provisioned.

3. Click **"Save changes"**

---

## Step 6: Assign Groups to the Application

1. On the application page → **"Assigned users and groups"** tab
2. Click **"Assign users and groups"**
3. Click the **"Groups"** tab in the assignment dialog
4. Check all groups: Developers, DBAdmins, NetworkAdmins, Auditors
5. Click **"Assign"**

This allows all users in those groups to authenticate via this SAML application.

---

## Step 7: Download SAML Metadata

1. Go back to the application's main page
2. In the **"IAM Identity Center metadata"** section
3. Find **"IAM Identity Center SAML metadata file"**
4. Click **"Download"** — save as `saml-metadata.xml`

Keep this file — you need it for the next step.

---

## Step 8: Create IAM SAML Identity Provider

1. Go to **IAM** (not Identity Center) → search "IAM" in the console
2. Left sidebar → **"Identity providers"** → **"Add provider"**
3. Fill in:

| Field | Value |
|-------|-------|
| Provider type | **SAML** |
| Provider name | `ClientVPN-IdP` |
| Metadata document | Click **"Choose file"** → select the `saml-metadata.xml` from Step 7 |

4. Click **"Add provider"**
5. **Copy the Provider ARN:**

```
arn:aws:iam::<YOUR_ACCOUNT_ID>:saml-provider/ClientVPN-IdP
```

---

## Step 9: Deploy with SAML Enabled

Use the ARN from Step 8 as the `SAMLProviderArn` parameter when deploying the CloudFormation stack:

```bash
aws cloudformation create-stack \
  --stack-name NHA-CVPN-ANF \
  --template-body file://cfn-dynamic-port-access.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=SAMLProviderArn,ParameterValue=arn:aws:iam::ACCOUNT_ID:saml-provider/ClientVPN-IdP \
  --region ap-south-1
```

If updating an existing stack:

```bash
aws cloudformation update-stack \
  --stack-name NHA-CVPN-ANF \
  --template-body file://cfn-dynamic-port-access.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters \
    ParameterKey=SAMLProviderArn,ParameterValue=arn:aws:iam::ACCOUNT_ID:saml-provider/ClientVPN-IdP \
  --region ap-south-1
```

> **Warning:** Adding SAML to an existing certificate-only endpoint will **replace** the endpoint (new endpoint ID). You will need to download a new `.ovpn` configuration file.

---

## Step 10: Download .ovpn and Connect

After the stack deploys or updates:

1. Download the new `.ovpn` config file (see the [Testing Guide](testing-guide.md))
2. Add the client certificate and key to the `.ovpn` file as before
3. **Add this line** before the `<cert>` block (required for SAML):

```
auth-federate
```

4. Open **AWS VPN Client** → import the new profile → click **Connect**
5. A **browser window opens** → IAM Identity Center login page
6. Enter username and password
7. On first login, set a new password when prompted
8. After success, the browser shows "Authentication successful" and closes
9. VPN client shows **Connected**

> **Note:** SAML-based login only works with the AWS VPN Client. Tunnelblick and OpenVPN Connect do not support SAML/federated authentication.

---

## Step 11: Test Each User

Disconnect between users (only one connection at a time from the same machine).

| User | Login | Expected Groups | Expected Allowed Ports |
|------|-------|----------------|------------------------|
| dev-user | dev-user@yourcompany.com | [Developers] | 22, 80, 443 |
| dba-user | dba-user@yourcompany.com | [DBAdmins] | 5432, 3306 |
| net-user | net-user@yourcompany.com | [NetworkAdmins] | 22, 161 |
| devops-user | devops-user@yourcompany.com | [Developers, DBAdmins] | 22, 80, 443, 5432, 3306 |
| audit-user | audit-user@yourcompany.com | [Auditors] | 443 |

Test with:

```bash
nc -zv -w 10 10.100.1.100 <port>
```

Wait approximately 2 minutes after connecting for rules to provision before testing.

---

## Step 12: Verify in Logs

After connecting as `devops-user`:

1. **CloudWatch** → Log group `/aws/lambda/AWSClientVPN-POC-ConnectHandler`

```json
{
  "groups": ["Developers", "DBAdmins"],
  "username": "devops-user@yourcompany.com"
}
```

2. **DynamoDB** → Table `POC-ActiveSessions`
   - `groups`: `["Developers", "DBAdmins"]`
   - `assigned_ip` and `rule_sids` populated after approximately 1 minute

3. **Network Firewall** → Rule group `POC-Dynamic-UserAccess`
   - Shows per-user PASS rules with the user's assigned IP

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Browser does not open when connecting | Add `auth-federate` line to `.ovpn` file. Use AWS VPN Client (not OpenVPN Connect or Tunnelblick). |
| "Access denied" or "Application not authorized" | Verify the user's group is assigned to the SAML application (Step 6). |
| Groups show as empty in Lambda logs | Check attribute mapping: `memberOf` → `${user:groups}` (Step 5). |
| "Invalid SAML response" error | Verify ACS URL is exactly `http://127.0.0.1:35001` and audience is exactly `urn:amazon:webservices:clientvpn`. |
| User gets wrong permissions | Group names are case-sensitive. Ensure they match exactly between Identity Center and the DynamoDB `GroupPermissions` table. |

---

## Authentication Flow with SAML

```
User opens VPN Client
        │
        ▼
AWS VPN Client → Opens browser → IAM Identity Center login page
        │
        │ User enters credentials (dev-user@company.com)
        │
        ▼
IAM Identity Center authenticates → Returns SAML assertion:
  {
    "Subject": "dev-user@company.com",
    "memberOf": ["Developers"]
  }
        │
        ▼
Client VPN validates SAML + Mutual Cert → Invokes Connect Handler Lambda
        │
        │ event.groups = ["Developers"]   ← from SAML assertion
        │ event.username = "dev-user@company.com"
        │
        ▼
Connect Handler → DynamoDB session → SQS → Rule Writer → NFW rules created
        │
        ▼
User has access to allowed ports only
```
