# Client VPN Testing Guide — Step-by-Step via AWS Console & GUI

This guide walks you through testing the port-based access control POC entirely using the AWS Console and GUI tools. No CLI experience required.

---

## PART 1: Download Client Certificates

You need three files from AWS Secrets Manager to authenticate your VPN connection.

### Step 1.1: Open Secrets Manager

1. Go to **AWS Console** → search for **"Secrets Manager"** in the top search bar → click it
2. Make sure you're in the **Mumbai (ap-south-1)** region (check top-right corner of console)

### Step 1.2: Download Client Certificate

1. In Secrets Manager, click on **`POC-ClientVPN/ClientCertificate`**
2. Scroll down to the **"Secret value"** section
3. Click **"Retrieve secret value"**
4. Click **"Plaintext"** tab
5. Copy the entire content (starts with `-----BEGIN CERTIFICATE-----`)
6. Open a text editor (TextEdit on Mac → Format → Make Plain Text, or VS Code/Notepad)
7. Paste the content and save as **`client-cert.pem`** in a folder (e.g., `~/poc-clientvpn/`)

### Step 1.3: Download Client Private Key

1. Go back to Secrets Manager list
2. Click on **`POC-ClientVPN/ClientPrivateKey`**
3. Click **"Retrieve secret value"** → **"Plaintext"** tab
4. Copy the entire content (starts with the RSA PRIVATE KEY header)
5. Save as **`client-key.pem`** in the same folder

### Step 1.4: Download CA Certificate Chain

1. Go back to Secrets Manager list
2. Click on **`POC-ClientVPN/CACertificateChain`**
3. Click **"Retrieve secret value"** → **"Plaintext"** tab
4. Copy the entire content (starts with `-----BEGIN CERTIFICATE-----`)
5. Save as **`ca-chain.pem`** in the same folder

**You should now have 3 files:**
```
~/poc-clientvpn/
├── client-cert.pem
├── client-key.pem
└── ca-chain.pem
```

---

## PART 2: Download Client VPN Configuration File

### Step 2.1: Open VPC Console

1. Go to **AWS Console** → search for **"VPC"** → click **VPC**
2. In the left sidebar, scroll down and click **"Client VPN endpoints"**

### Step 2.2: Download Configuration

1. Find your endpoint (named `POC-ClientVPN-Endpoint` or similar, status should be **Available**)
2. Select it by clicking the checkbox
3. Click the **"Download client configuration"** button at the top
4. Save the downloaded file as **`client-config.ovpn`** in your `~/poc-clientvpn/` folder

### Step 2.3: Edit the .ovpn File to Add Certificates

1. Open **`client-config.ovpn`** in a text editor (VS Code, Sublime Text, or TextEdit in plain text mode)
2. Scroll to the very bottom of the file
3. Add the following (with the actual content from your certificate files):

```
<cert>
[PASTE THE ENTIRE CONTENT OF client-cert.pem HERE]
</cert>

<key>
[PASTE THE ENTIRE CONTENT OF client-key.pem HERE]
</key>
```

**Example of what it should look like at the bottom:**

```
<cert>
-----BEGIN CERTIFICATE-----
MIIDxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
... (multiple lines) ...
-----END CERTIFICATE-----
</cert>

<key>
(PASTE YOUR RSA PRIVATE KEY CONTENT HERE)
</key>
```

4. **Save the file**

---

## PART 3: Install VPN Client Software

### Option A: AWS VPN Client (Recommended)

1. Open your browser and go to: **https://aws.amazon.com/vpn/client-vpn-download/**
2. Under **macOS**, click **"Download for macOS"**
3. Open the downloaded `.pkg` file
4. Follow the installer prompts (click Continue → Install → enter your Mac password)
5. Once installed, open **"AWS VPN Client"** from your Applications folder or Spotlight search

### Option B: Tunnelblick (Alternative for macOS)

1. Go to: **https://tunnelblick.net/downloads.html**
2. Download the **Stable** release
3. Open the `.dmg` and drag Tunnelblick to Applications
4. Open Tunnelblick from Applications

### Option C: OpenVPN Connect (Cross-platform)

1. Go to: **https://openvpn.net/client/**
2. Download for your OS
3. Install and open

---

## PART 4: Connect to VPN

### Using AWS VPN Client:

1. Open **AWS VPN Client**
2. Click **File** → **Manage Profiles**
3. Click **Add Profile**
4. Fill in:
   - **Display Name:** `POC-ClientVPN`
   - **VPN Configuration File:** Click Browse → navigate to `~/poc-clientvpn/client-config.ovpn`
5. Click **Add Profile**
6. Back on the main screen, select **`POC-ClientVPN`** from the dropdown
7. Click **Connect**
8. Wait 15-30 seconds for the connection to establish
9. Status should change to **"Connected"** with a green indicator

### Using Tunnelblick:

1. Double-click the `client-config.ovpn` file — Tunnelblick will ask to import it
2. Choose **"Only Me"** when asked
3. Click the Tunnelblick icon in the menu bar (top-right of screen)
4. Click **"Connect client-config"**
5. Wait for connection

### Using OpenVPN Connect:

1. Open OpenVPN Connect
2. Click the **"+"** or **"Import"** button
3. Select **"Upload File"** → browse to `client-config.ovpn`
4. Click **Connect**

---

## PART 5: Verify VPN Connection

### Step 5.1: Check Your Assigned IP

Once connected, you need to know which IP you were assigned. This determines your "group":

**On macOS:**
1. Open **Terminal** (Spotlight → type "Terminal")
2. Type:
   ```
   ifconfig | grep "inet 10.200"
   ```
3. You'll see something like: `inet 10.200.0.2` or `inet 10.200.1.5`

**What your IP means:**
- **10.200.0.x** → You're in the **Developer** group (allowed: SSH port 22, HTTP port 80, HTTPS port 443)
- **10.200.1.x** → You're in the **DBA** group (allowed: PostgreSQL port 5432, MySQL port 3306)

> **Note:** Since this POC uses certificate-based auth (not SAML groups), your IP assignment is random from the 10.200.0.0/16 pool. The Network Firewall rules are based on source IP ranges, so the specific IP you get determines which ports are allowed.

### Step 5.2: Verify Route Exists

In Terminal:
```
netstat -rn | grep 10.100
```

You should see a route for `10.100.0.0/16` going through the VPN tunnel interface (like `utun0` or `utun1`).

---

## PART 6: Test Port Connectivity

Open **Terminal** on your Mac. You'll run simple commands to test which ports are reachable.

### Install telnet (one-time setup)

macOS doesn't include telnet by default. Install it:

```
brew install telnet
```

If you don't have Homebrew, install it first: https://brew.sh/

**Alternative without telnet:** You can use `nc` (netcat) which is pre-installed on macOS:
```
nc -zv -w 5 10.100.1.100 22
```
- `-z` = scan mode (don't send data)
- `-v` = verbose
- `-w 5` = timeout after 5 seconds

---

### TEST 1: SSH (Port 22)

```
nc -zv -w 10 10.100.1.100 22
```

**If ALLOWED (Developer IP):**
```
Connection to 10.100.1.100 port 22 [tcp/ssh] succeeded!
```

**If BLOCKED (DBA IP):**
```
nc: connectx to 10.100.1.100 port 22 (tcp) failed: Operation timed out
```

---

### TEST 2: HTTP (Port 80)

```
nc -zv -w 10 10.100.1.100 80
```

**Or use curl for a more visual test:**
```
curl --connect-timeout 10 http://10.100.1.100
```

**If ALLOWED (Developer IP):** You'll see the nginx welcome page HTML
**If BLOCKED (DBA IP):** `Connection timed out`

---

### TEST 3: HTTPS (Port 443)

```
nc -zv -w 10 10.100.1.100 443
```

**If ALLOWED (Developer IP):** `Connection succeeded!`
**If BLOCKED (DBA IP):** `Operation timed out`

---

### TEST 4: PostgreSQL (Port 5432)

```
nc -zv -w 10 10.100.1.100 5432
```

**If ALLOWED (DBA IP):** `Connection to 10.100.1.100 port 5432 [tcp/postgresql] succeeded!`
**If BLOCKED (Developer IP):** `Operation timed out`

---

### TEST 5: MySQL (Port 3306)

```
nc -zv -w 10 10.100.1.100 3306
```

**If ALLOWED (DBA IP):** `Connection succeeded!` (or "Connection refused" — which still means the firewall ALLOWED it through, but MySQL isn't running)
**If BLOCKED (Developer IP):** `Operation timed out`

---

### TEST 6: RDP (Port 3389) — Should be BLOCKED for everyone

```
nc -zv -w 10 10.100.1.100 3389
```

**Expected for ALL users:** `Operation timed out` (blocked by Network Firewall)

---

## PART 7: Verify Firewall Logs in AWS Console

### Step 7.1: Check Network Firewall Alert Logs (Blocked Traffic)

1. Go to **AWS Console** → search for **"CloudWatch"** → click it
2. In the left sidebar, click **"Log groups"**
3. Click on **`/aws/networkfirewall/poc-alerts`**
4. Click on the most recent **Log stream**
5. You'll see JSON entries for each blocked connection:
   - Look for `"action": "blocked"` or the alert messages
   - The `src` field shows the source IP (your VPN IP)
   - The `dest` field shows `10.100.1.100`
   - The `dest_port` shows which port was blocked

### Step 7.2: Check Network Firewall Flow Logs (All Traffic)

1. In CloudWatch Log groups, click on **`/aws/networkfirewall/poc-flows`**
2. Click the most recent log stream
3. You'll see entries for both allowed and blocked traffic
4. Look for your source IP and check the `action` field

### Step 7.3: Check Client VPN Connection Logs

1. In CloudWatch Log groups, click on **`/aws/clientvpn/poc-endpoint`**
2. This shows connection/disconnection events
3. You can see which certificate common-name connected and when

### Step 7.4: Check DynamoDB Audit Table

1. Go to **AWS Console** → search for **"DynamoDB"** → click it
2. In the left sidebar, click **"Tables"**
3. Click on **`ClientVPN-UserIPMapping`**
4. Click **"Explore table items"** button
5. You'll see entries with:
   - `connection_id` — unique connection identifier
   - `common_name` — certificate CN used to connect
   - `public_ip` — your real public IP
   - `timestamp` — when you connected

---

## PART 8: Understanding the Results

### Why you might get the same results for all ports:

Since this POC uses **mutual certificate authentication** (not SAML/AD groups), all users share the same client certificate. The IP assignment from the `10.200.0.0/16` pool is sequential — the first client gets `10.200.0.2`, the second gets `10.200.0.3`, etc.

**To test BOTH groups:**

1. Connect with VPN → check your IP → test ports → note results
2. If your IP is `10.200.0.x` (Developer range), you've tested the Developer scenario
3. To test the DBA scenario, you would need your IP to be in `10.200.1.x`

**Since IP assignment is sequential starting from 10.200.0.2**, your first connection will likely be in the Developer range. To test DBA rules, you could:
- Connect/disconnect multiple times until you get a `10.200.1.x` IP (unlikely with sequential assignment)
- Or temporarily modify the Network Firewall rules in the console to test with your actual assigned IP

### Quick way to verify the firewall is working:

If you're assigned `10.200.0.5` (Developer range):
- Ports 22, 80, 443 → should connect immediately
- Ports 5432, 3306, 3389 → should time out after 10 seconds

This proves the Network Firewall is correctly filtering based on your source IP.

---

## PART 9: Disconnect and Cleanup

### Disconnect VPN:

- **AWS VPN Client:** Click **Disconnect**
- **Tunnelblick:** Click menu bar icon → Disconnect
- **OpenVPN Connect:** Click Disconnect

### Delete the test endpoint you created manually:

1. Go to **VPC Console** → **Client VPN endpoints**
2. Select the test endpoint `cvpn-endpoint-000f57376567d8662`
3. Click **Actions** → **Delete Client VPN endpoint**
4. Confirm deletion

### Delete the CloudFormation stack:

1. Go to **AWS Console** → search for **"CloudFormation"** → click it
2. Select your stack **`NHA-CVPN-ANF`**
3. Click **Delete**
4. Confirm deletion
5. Wait for stack to reach **DELETE_COMPLETE** (may take 10-15 minutes)

> ⚠️ **IMPORTANT:** Delete the stack when done testing. ACM Private CA costs ~$400/month!

---

## Quick Reference: Expected Results

| Your IP Range | Port 22 (SSH) | Port 80 (HTTP) | Port 443 (HTTPS) | Port 5432 (PG) | Port 3306 (MySQL) | Port 3389 (RDP) |
|---------------|:---:|:---:|:---:|:---:|:---:|:---:|
| 10.200.0.x (Dev) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 10.200.1.x (DBA) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Any other | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

✅ = Connection succeeds within 1-2 seconds
❌ = Connection times out (blocked by Network Firewall)
