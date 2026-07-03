# Detailed SAML Setup — IAM Identity Center + Client VPN

Step-by-step with every field explained.

---

## Step 1: Enable IAM Identity Center

1. Go to **AWS Console** → search **"IAM Identity Center"**
2. If you see "Enable", click it
3. Choose **"Enable with AWS Organizations"** (if you have Orgs) or **"Enable"** standalone
4. Wait for it to initialize (~30 seconds)
5. You'll land on the IAM Identity Center dashboard

---

## Step 2: Create Groups

1. Left sidebar → **"Groups"** → **"Create group"**
2. Create each group one by one:

**Group 1:**
- Group name: `Developers`
- Description: `Application developers - SSH/HTTP/HTTPS access`
- Click **"Create group"**

**Group 2:**
- Group name: `DBAdmins`
- Description: `Database administrators - PostgreSQL/MySQL access`
- Click **"Create group"**

**Group 3:**
- Group name: `NetworkAdmins`
- Description: `Network team - SSH/SNMP access`
- Click **"Create group"**

**Group 4:**
- Group name: `Auditors`
- Description: `Security auditors - HTTPS only access`
- Click **"Create group"**

---

## Step 3: Create Users

1. Left sidebar → **"Users"** → **"Add user"**

### User 1: dev-user

| Field | Value |
|-------|-------|
| Username | `dev-user` |
| Email address | `dev-user@yourcompany.com` (use a real email you can access) |
| First name | `Dev` |
| Last name | `User` |
| Display name | `Dev User` (auto-filled) |

- Password: Select **"Generate a one-time password that you can share with this user"**
- Click **"Next"**
- On "Add user to groups" page: check **"Developers"**
- Click **"Add user"**
- **Copy the one-time password** shown — you'll need it to log in

### User 2: dba-user

| Field | Value |
|-------|-------|
| Username | `dba-user` |
| Email address | `dba-user@yourcompany.com` |
| First name | `DBA` |
| Last name | `User` |

- Click **"Next"** → check **"DBAdmins"** → **"Add user"**

### User 3: net-user

| Field | Value |
|-------|-------|
| Username | `net-user` |
| Email address | `net-user@yourcompany.com` |
| First name | `Net` |
| Last name | `User` |

- Click **"Next"** → check **"NetworkAdmins"** → **"Add user"**

### User 4: devops-user (MULTI-GROUP)

| Field | Value |
|-------|-------|
| Username | `devops-user` |
| Email address | `devops-user@yourcompany.com` |
| First name | `DevOps` |
| Last name | `User` |

- Click **"Next"** → check BOTH **"Developers"** AND **"DBAdmins"** → **"Add user"**

### User 5: audit-user

| Field | Value |
|-------|-------|
| Username | `audit-user` |
| Email address | `audit-user@yourcompany.com` |
| First name | `Audit` |
| Last name | `User` |

- Click **"Next"** → check **"Auditors"** → **"Add user"**

---

## Step 4: Create SAML Application for Client VPN

This is the detailed walkthrough of every section:

### 4.1: Start Application Creation

1. Left sidebar → **"Applications"** → **"Add application"**
2. On the "Select application type" page:
   - Select: **"I have an application I want to set up"**
   - Click **"Next"**
3. On the "Select application type" page (second screen):
   - Select: **"SAML 2.0"**
   - Click **"Next"**

### 4.2: Configure Application

You'll see a form with multiple sections. Fill in as follows:

#### Section: Application details

| Field | Value |
|-------|-------|
| Display name | `ClientVPN-DynamicAccess` |
| Description | `SAML authentication for AWS Client VPN` |

#### Section: IAM Identity Center metadata

- **Do NOT change anything here.** This shows the Identity Center's SAML metadata URL and certificate. You'll download this later.
- Note the **"IAM Identity Center SAML metadata file"** download link — you'll need it in Step 7.

#### Section: Application metadata

Choose: **"Manually type your metadata values"**

| Field | Value |
|-------|-------|
| Application ACS URL | `http://127.0.0.1:35001` |
| Application SAML audience | `urn:amazon:webservices:clientvpn` |

**Why these values:**
- ACS URL `http://127.0.0.1:35001` — This is where the AWS VPN Client listens locally for the SAML response after browser-based login
- Audience `urn:amazon:webservices:clientvpn` — This is the standard audience URI that Client VPN expects

#### Section: User and group assignment method

Select: **"Do not require assignments"**

(This means any user in Identity Center CAN authenticate, but only users assigned to the app will actually be able to. We'll assign groups in a later step. Alternatively, select "Require assignments" if you want stricter control — then only explicitly assigned users/groups can use the app.)

**Recommended for POC:** Select **"Require assignments"** — this way only your 4 groups can use it.

#### Section: AWS access portal details

| Field | Value |
|-------|-------|
| Application URL | Leave **EMPTY** (not needed for Client VPN) |
| Application visibility in AWS access portal | **Uncheck / set to "Not visible"** |

**Why:** Client VPN doesn't use the AWS access portal. Users connect via the VPN client app, not the web portal. So this app doesn't need to be visible there.

#### Section: Authentication with trusted token issuer

- **Leave this entire section as default / unconfigured**
- Do NOT enable trusted token issuer
- This is for OAuth/OIDC token exchange scenarios, not relevant for SAML Client VPN

4. Click **"Submit"** to create the application

---

## Step 5: Configure Attribute Mappings

After the application is created, you'll be on its detail page.

1. Click the **"Attribute mappings"** tab (or **"Actions" → "Edit attribute mappings"**)
2. You'll see a default mapping for `Subject`. Update and add mappings:

| # | Application attribute | Maps to this string value or user attribute | Format |
|---|----------------------|---------------------------------------------|--------|
| 1 | `Subject` | `${user:email}` | `emailAddress` |
| 2 | `Name` | `${user:email}` | `unspecified` |
| 3 | `FirstName` | `${user:givenName}` | `unspecified` |
| 4 | `LastName` | `${user:familyName}` | `unspecified` |
| 5 | `memberOf` | `${user:groups}` | `unspecified` |

**To add a new mapping:** Click **"Add new attribute mapping"** for each row.

**Critical mapping:** Row 5 (`memberOf` → `${user:groups}`) is what sends group membership to Client VPN. Without this, the `groups` field in the Connect Handler event will be empty.

3. Click **"Save changes"**

---

## Step 6: Assign Groups to the Application

1. On the application page → **"Assigned users and groups"** tab
2. Click **"Assign users and groups"**
3. Click the **"Groups"** tab in the assignment dialog
4. Check all 4 groups:
   - ☑ Developers
   - ☑ DBAdmins
   - ☑ NetworkAdmins
   - ☑ Auditors
5. Click **"Assign"**

Now all users in these groups can authenticate via this SAML application.

---

## Step 7: Download SAML Metadata

1. Go back to the application's main page
2. In the **"IAM Identity Center metadata"** section (or under Details)
3. Find **"IAM Identity Center SAML metadata file"**
4. Click **"Download"** — saves as an XML file (e.g., `saml-metadata.xml`)

Keep this file — you need it for the next step.

---

## Step 8: Create IAM SAML Identity Provider

1. Go to **IAM** (not Identity Center) → search "IAM" in console
2. Left sidebar → **"Identity providers"** → **"Add provider"**
3. Fill in:

| Field | Value |
|-------|-------|
| Provider type | **SAML** |
| Provider name | `ClientVPN-IdP` |
| Metadata document | Click **"Choose file"** → select the `saml-metadata.xml` from Step 7 |

4. Click **"Add provider"**
5. **Copy the Provider ARN** shown on the confirmation page:
   ```
   arn:aws:iam::<YOUR_ACCOUNT_ID>:saml-provider/ClientVPN-IdP
   ```

---

## Step 9: Update CloudFormation Stack with SAML

1. Go to **CloudFormation** → select your stack → **Update** → **Direct update**
2. Upload the latest `cfn-dynamic-port-access.yaml`
3. On the Parameters page:
   - `SAMLProviderArn`: Paste the ARN from Step 8 (e.g., `arn:aws:iam::618990973341:saml-provider/ClientVPN-IdP`)
   - Leave other parameters unchanged
4. Click through Next → Next → check IAM acknowledgment → **Submit**

**⚠️ Important:** This will REPLACE the Client VPN endpoint (new endpoint ID). You'll need to:
- Download a new `.ovpn` configuration file
- Update your VPN client profile

---

## Step 10: Download New .ovpn Configuration

After the stack update completes:

1. Go to **VPC** → **Client VPN endpoints**
2. Select the new endpoint → **"Download client configuration"**
3. Edit the `.ovpn` file — add the client cert and key at the bottom (same as before):

```
<cert>
[content of POC-DynAccess/ClientCert from Secrets Manager]
</cert>

<key>
[content of POC-DynAccess/ClientKey from Secrets Manager]
</key>
```

4. **Also add this line** before the `<cert>` block (required for SAML):
```
auth-federate
```

This tells the VPN client to open a browser for SAML authentication.

---

## Step 11: Connect and Test

### First-time login for each user:

1. Open **AWS VPN Client**
2. Update your profile with the new `.ovpn` file (or create a new profile)
3. Click **Connect**
4. A **browser window opens** → IAM Identity Center login page
5. Enter username (e.g., `dev-user`) and password (the one-time password from Step 3)
6. On first login, you'll be asked to **set a new password**
7. After successful login, the browser shows "Authentication successful" and closes
8. VPN client shows **Connected**

### Test each user:

**Disconnect between users** (you can only have one connection at a time from the same machine).

| Test | Login as | Wait 2 min, then test | Expected |
|------|----------|----------------------|----------|
| 1 | dev-user | `nc -zv -w 10 10.100.1.100 22` | ✅ Connected |
| 2 | dev-user | `nc -zv -w 10 10.100.1.100 5432` | ❌ Timeout |
| 3 | dba-user | `nc -zv -w 10 10.100.1.100 5432` | ✅ Connected |
| 4 | dba-user | `nc -zv -w 10 10.100.1.100 22` | ❌ Timeout |
| 5 | devops-user | `nc -zv -w 10 10.100.1.100 22` | ✅ Connected |
| 6 | devops-user | `nc -zv -w 10 10.100.1.100 5432` | ✅ Connected |
| 7 | devops-user | `nc -zv -w 10 10.100.1.100 3389` | ❌ Timeout |
| 8 | audit-user | `nc -zv -w 10 10.100.1.100 443` | ✅ Connected |
| 9 | audit-user | `nc -zv -w 10 10.100.1.100 22` | ❌ Timeout |

---

## Step 12: Verify in Logs

After connecting as `devops-user`:

1. **CloudWatch** → `/aws/lambda/AWSClientVPN-POC-ConnectHandler`
   - Should show: `"groups": ["Developers", "DBAdmins"]`

2. **DynamoDB** → `POC-ActiveSessions`
   - Should show: `groups: ["Developers", "DBAdmins"]`
   - After ~1 min: `assigned_ip` populated, `rule_sids` populated

3. **Network Firewall** → Rule group `POC-Dynamic-UserAccess`
   - Should show rules like:
     ```
     pass tcp 10.200.x.x/32 any -> 10.100.1.100/32 22 (msg:"devops-user->...")
     pass tcp 10.200.x.x/32 any -> 10.100.1.100/32 80 (msg:"devops-user->...")
     pass tcp 10.200.x.x/32 any -> 10.100.1.100/32 443 (msg:"devops-user->...")
     pass tcp 10.200.x.x/32 any -> 10.100.1.100/32 5432 (msg:"devops-user->...")
     pass tcp 10.200.x.x/32 any -> 10.100.1.100/32 3306 (msg:"devops-user->...")
     ```

---

## Troubleshooting

### Browser doesn't open when connecting
- Make sure `auth-federate` line is in your `.ovpn` file
- Make sure you're using AWS VPN Client (not OpenVPN Connect — it doesn't support SAML)

### "Access denied" or "Application not authorized"
- Check that the user is in a group that's assigned to the application (Step 6)
- Check that the user's group is assigned to the SAML app

### Groups show as empty in Lambda logs
- Verify attribute mapping: `memberOf` → `${user:groups}` (Step 5)
- Make sure you assigned GROUPS (not individual users) to the application

### "Invalid SAML response" error
- Verify ACS URL is exactly `http://127.0.0.1:35001`
- Verify audience is exactly `urn:amazon:webservices:clientvpn`
- Verify the IAM SAML provider uses the correct metadata XML

### User gets wrong permissions
- Check DynamoDB `POC-GroupPermissions` table — are the group names exact matches?
- Group names are case-sensitive: `Developers` ≠ `developers`
- Check the SAML assertion sends group names matching your DynamoDB entries exactly

---

## Summary of All Components

```
IAM Identity Center
├── Groups: Developers, DBAdmins, NetworkAdmins, Auditors
├── Users: dev-user, dba-user, net-user, devops-user, audit-user
└── Application: ClientVPN-DynamicAccess
    ├── ACS URL: http://127.0.0.1:35001
    ├── Audience: urn:amazon:webservices:clientvpn
    ├── Attribute: memberOf → ${user:groups}
    └── Assigned: All 4 groups

IAM
└── Identity Provider: ClientVPN-IdP (SAML, using metadata from above)

Client VPN Endpoint
└── Auth: Mutual Cert + Federated (SAML → ClientVPN-IdP)

Flow:
User → AWS VPN Client → Browser → Identity Center login
→ SAML assertion (with groups) → Client VPN → Connect Handler Lambda
→ DynamoDB session → Cleanup Lambda (1 min) → gets IP
→ SQS → Rule Writer → NFW rules created → Access granted
```
