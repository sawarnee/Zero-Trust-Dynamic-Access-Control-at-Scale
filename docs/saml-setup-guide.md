# SAML Setup Guide — IAM Identity Center + Client VPN

This guide walks you through setting up AWS IAM Identity Center (SSO) as the SAML IdP for your Client VPN endpoint, with 4-5 test users in different groups.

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

1. Go to **AWS Console** → search **"IAM Identity Center"** (or "SSO")
2. If not already enabled, click **"Enable"**
3. Choose **"Enable with AWS Organizations"** (or standalone if not using Orgs)
4. Select the **Identity source**: Keep the default **"Identity Center directory"** (built-in)

---

## Step 2: Create Groups

1. In IAM Identity Center → left sidebar → **"Groups"**
2. Create the following groups:

| Group Name | Description |
|-----------|-------------|
| Developers | Application developers - SSH/HTTP/HTTPS access |
| DBAdmins | Database administrators - PostgreSQL/MySQL access |
| NetworkAdmins | Network team - SSH/SNMP access |
| Auditors | Security auditors - HTTPS only |

For each: Click **"Create group"** → enter name → **Create**

---

## Step 3: Create Users

1. In IAM Identity Center → **"Users"** → **"Add user"**
2. Create these users:

| Username | Email | First Name | Last Name | Groups |
|----------|-------|-----------|-----------|--------|
| dev-user | dev-user@yourcompany.com | Dev | User | Developers |
| dba-user | dba-user@yourcompany.com | DBA | User | DBAdmins |
| net-user | net-user@yourcompany.com | Net | User | NetworkAdmins |
| devops-user | devops-user@yourcompany.com | DevOps | User | Developers, DBAdmins |
| audit-user | audit-user@yourcompany.com | Audit | User | Auditors |

For each user:
1. Click **"Add user"**
2. Fill in username, email, first/last name
3. Select **"Send an email..."** for password setup (or set password manually)
4. Click **Next** → assign to the appropriate group(s)
5. Click **"Add user"**

**For devops-user:** Add to BOTH Developers and DBAdmins groups (edit user → Groups → Add to group)

---

## Step 4: Create SAML Application for Client VPN

1. In IAM Identity Center → **"Applications"** → **"Add application"**
2. Select **"I have an application I want to set up"** → **"SAML 2.0"** → **Next**
3. Configure:

| Field | Value |
|-------|-------|
| Display name | `ClientVPN-DynamicAccess` |
| Description | Client VPN SAML authentication |
| Application ACS URL | `http://127.0.0.1:35001` |
| Application SAML audience | `urn:amazon:webservices:clientvpn` |

4. Click **"Submit"**

---

## Step 5: Configure Attribute Mappings

1. In the application you just created → **"Attribute mappings"** tab → **"Edit"**
2. Add these mappings:

| Application attribute | Maps to | Format |
|----------------------|---------|--------|
| `Subject` | `${user:email}` | emailAddress |
| `Name` | `${user:email}` | unspecified |
| `FirstName` | `${user:givenName}` | unspecified |
| `LastName` | `${user:familyName}` | unspecified |
| `memberOf` | `${user:groups}` | unspecified |

**Critical:** The `memberOf` attribute is what Client VPN reads to get group membership.

3. Click **"Save changes"**

---

## Step 6: Assign Users to the Application

1. In the application → **"Assign users and groups"** tab
2. Click **"Assign users and groups"**
3. Select **all 4 groups** (Developers, DBAdmins, NetworkAdmins, Auditors)
4. Click **"Assign"**

This allows all users in those groups to authenticate via this SAML app.

---

## Step 7: Download SAML Metadata

1. In the application → **"Details"** section
2. Find **"IAM Identity Center SAML metadata file"**
3. Click **"Download"** — save as `saml-metadata.xml`

You'll need this to create the IAM SAML provider.

---

## Step 8: Create IAM SAML Identity Provider

1. Go to **IAM** → **"Identity providers"** → **"Add provider"**
2. Provider type: **SAML**
3. Provider name: `ClientVPN-IdP`
4. Metadata document: Upload the `saml-metadata.xml` from Step 7
5. Click **"Add provider"**

Note the ARN: `arn:aws:iam::<ACCOUNT_ID>:saml-provider/ClientVPN-IdP`

---

## Step 9: Create Self-Service SAML Provider (Optional)

If you want the self-service portal:
1. Repeat Step 8 with a different name: `ClientVPN-IdP-SelfService`
2. Use the same metadata file

---

## Step 10: Update Client VPN Endpoint Authentication

Now update your Client VPN endpoint to use SAML authentication:

1. Go to **VPC** → **Client VPN endpoints** → select your endpoint
2. Click **Actions** → **Modify Client VPN endpoint**
3. Under **Authentication Options**, you need to add federated authentication

**Unfortunately, you cannot change authentication type on an existing endpoint.** You need to create a new endpoint or update via CloudFormation.

### Update via CloudFormation:

Update the `ClientVPNEndpoint` resource in your template to use both mutual cert AND SAML:

```yaml
AuthenticationOptions:
  - Type: certificate-authentication
    MutualAuthentication:
      ClientRootCertificateChainArn: !GetAtt ClientCertificate.CertificateArn
  - Type: federated-authentication
    FederatedAuthentication:
      SAMLProviderArn: arn:aws:iam::ACCOUNT_ID:saml-provider/ClientVPN-IdP
```

**Note:** Changing authentication requires endpoint replacement (CloudFormation will delete and recreate it).

---

## Step 11: Update the CloudFormation Template

Add a parameter for the SAML provider ARN and update the Client VPN endpoint:

```yaml
Parameters:
  SAMLProviderArn:
    Type: String
    Default: ''
    Description: ARN of IAM SAML provider (leave empty for cert-only auth)

Conditions:
  HasSAML: !Not [!Equals [!Ref SAMLProviderArn, '']]
```

Then update the ClientVPNEndpoint AuthenticationOptions based on whether SAML is configured.

---

## Step 12: Test Each User

After the endpoint is recreated with SAML auth:

1. Download the new `.ovpn` config file
2. Connect using AWS VPN Client — it will open a browser for SAML login
3. Log in as each user:

| User | Login | Expected Groups | Expected Ports |
|------|-------|----------------|----------------|
| dev-user | dev-user@yourcompany.com | [Developers] | 22, 80, 443 |
| dba-user | dba-user@yourcompany.com | [DBAdmins] | 5432, 3306 |
| net-user | net-user@yourcompany.com | [NetworkAdmins] | 22, 161 |
| devops-user | devops-user@yourcompany.com | [Developers, DBAdmins] | 22, 80, 443, 5432, 3306 |
| audit-user | audit-user@yourcompany.com | [Auditors] | 443 |

4. After connecting, wait ~2 minutes for rules to provision
5. Test with `nc -zv -w 10 10.100.1.100 <port>`

---

## Step 13: Verify Group Membership in Logs

After connecting as a user:

1. Check **CloudWatch** → `/aws/lambda/AWSClientVPN-POC-ConnectHandler`
2. The event should now show:
   ```json
   {
     "groups": ["Developers", "DBAdmins"],
     "username": "devops-user@yourcompany.com",
     ...
   }
   ```

3. Check **DynamoDB** → `POC-ActiveSessions` — the `groups` field should reflect the SAML groups

---

## Quick Reference: What Changes with SAML

| Aspect | Certificate-Only (current) | With SAML |
|--------|---------------------------|-----------|
| Login flow | VPN client connects directly | Browser opens for SSO login |
| Groups | Empty (Lambda guesses) | Populated from IdP |
| User identity | Certificate CN | Email/username from SAML |
| Multi-group | Not possible | Automatic (user in multiple groups) |
| User management | Issue new certificates | Add/remove in Identity Center |
| Revocation | Revoke certificate | Disable user in Identity Center |

---

## Architecture with SAML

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
        │ event.groups = ["Developers"]  ← FROM SAML!
        │ event.username = "dev-user@company.com"
        │
        ▼
Connect Handler stores session → Cleanup Lambda provisions rules → NFW updated
        │
        ▼
User has access to ports 22, 80, 443 on 10.100.1.100
```
