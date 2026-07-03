# Client VPN Testing Guide — Port-Based Access Control POC

## Prerequisites

- AWS CLI configured with access to your account
- Stack deployed successfully in `ap-south-1`
- macOS (this guide uses macOS commands; adjust for Linux/Windows)

---

## Step 1: Get Stack Outputs

```bash
# Get all stack outputs
aws cloudformation describe-stacks \
  --stack-name NHA-CVPN-ANF \
  --region ap-south-1 \
  --query "Stacks[0].Outputs" \
  --output table
```

Note down:
- `ClientVpnEndpointId` (e.g., `cvpn-endpoint-0abc123...`)
- `WorkloadEC2PrivateIp` (should be `10.100.1.100`)

---

## Step 2: Download Client Certificates from Secrets Manager

```bash
# Create a directory for VPN files
mkdir -p ~/poc-clientvpn
cd ~/poc-clientvpn

# Download client certificate
aws secretsmanager get-secret-value \
  --secret-id POC-ClientVPN/ClientCertificate \
  --region ap-south-1 \
  --query SecretString --output text > client-cert.pem

# Download client private key
aws secretsmanager get-secret-value \
  --secret-id POC-ClientVPN/ClientPrivateKey \
  --region ap-south-1 \
  --query SecretString --output text > client-key.pem

# Download CA certificate chain
aws secretsmanager get-secret-value \
  --secret-id POC-ClientVPN/CACertificateChain \
  --region ap-south-1 \
  --query SecretString --output text > ca-chain.pem

# Verify files are not empty
wc -l client-cert.pem client-key.pem ca-chain.pem
```

---

## Step 3: Download Client VPN Configuration File

```bash
cd ~/poc-clientvpn

# Replace with your actual endpoint ID from Step 1
ENDPOINT_ID="cvpn-endpoint-XXXXXXXXXXXXXXXXX"

aws ec2 export-client-vpn-client-configuration \
  --client-vpn-endpoint-id $ENDPOINT_ID \
  --region ap-south-1 \
  --output text > client-config.ovpn
```

---

## Step 4: Embed Certificates into the .ovpn File

The `.ovpn` file needs the client certificate and key embedded:

```bash
cd ~/poc-clientvpn

# Append client certificate
echo "" >> client-config.ovpn
echo "<cert>" >> client-config.ovpn
cat client-cert.pem >> client-config.ovpn
echo "</cert>" >> client-config.ovpn

# Append client private key
echo "" >> client-config.ovpn
echo "<key>" >> client-config.ovpn
cat client-key.pem >> client-config.ovpn
echo "</key>" >> client-config.ovpn
```

---

## Step 5: Install VPN Client Software

### Option A: AWS VPN Client (Recommended for simplicity)

1. Download from: https://aws.amazon.com/vpn/client-vpn-download/
2. Install the `.pkg` file for macOS
3. Open **AWS VPN Client** app

**Add Profile:**
1. Click **File → Manage Profiles**
2. Click **Add Profile**
3. Display Name: `POC-ClientVPN`
4. VPN Configuration File: Browse to `~/poc-clientvpn/client-config.ovpn`
5. Click **Add Profile**
6. Select the profile and click **Connect**

### Option B: Tunnelblick (macOS, more control)

1. Download from: https://tunnelblick.net/downloads.html
2. Install the `.dmg`
3. Double-click `~/poc-clientvpn/client-config.ovpn` — Tunnelblick will import it
4. Click the Tunnelblick icon in menu bar → Connect `client-config`

### Option C: OpenVPN Connect

1. Download from: https://openvpn.net/client/
2. Install and open
3. Drag `client-config.ovpn` into the app, or use File → Import
4. Click Connect

---

## Step 6: Connect to VPN

1. Open your chosen VPN client
2. Connect using the imported profile
3. Wait for connection to establish (may take 15-30 seconds)

**Verify connection:**

```bash
# Check your assigned VPN tunnel IP
ifconfig utun0
# or
ip addr show utun0

# You should see an IP from 10.200.0.0/16 range
# Developers: 10.200.0.x
# DBAdmins: 10.200.1.x
```

**Check routing:**

```bash
# Verify route to workload VPC exists
netstat -rn | grep 10.100

# You should see:
# 10.100.0.0/16 -> via utun0 (or similar)
```

---

## Step 7: Test Connectivity

### Install test tools (if not already available)

```bash
# Install telnet (macOS doesn't include it by default)
brew install telnet

# Install PostgreSQL client (for psql)
brew install libpq
# Add to PATH:
export PATH="/opt/homebrew/opt/libpq/bin:$PATH"

# Install nmap (optional, for port scanning)
brew install nmap
```

---

### Test Scenarios

Your assigned IP determines which group you belong to:
- **10.200.0.x** = Developer group (allowed: SSH/22, HTTP/80, HTTPS/443)
- **10.200.1.x** = DBA group (allowed: PostgreSQL/5432, MySQL/3306)

Check your assigned IP first:

```bash
# Check which IP you got assigned
ifconfig utun0 | grep "inet "
```

---

### Test Case 1: SSH to target (Port 22)

```bash
# Should SUCCEED if you're in Developer range (10.200.0.x)
# Should be BLOCKED if you're in DBA range (10.200.1.x)

# Using telnet to test port connectivity
telnet 10.100.1.100 22

# Expected success output:
# Trying 10.100.1.100...
# Connected to 10.100.1.100.
# Escape character is '^]'.
# SSH-2.0-OpenSSH_8.7

# Expected blocked output:
# Trying 10.100.1.100...
# (hangs, then times out after ~30 seconds)

# Press Ctrl+] then type 'quit' to exit telnet

# Or use SSH directly:
ssh ec2-user@10.100.1.100
# (This will fail with auth error if port is open but you don't have the key,
#  which still proves the port is reachable)
```

---

### Test Case 2: HTTPS to target (Port 443)

```bash
# Should SUCCEED if you're in Developer range (10.200.0.x)
# Should be BLOCKED if you're in DBA range (10.200.1.x)

# Using curl (will get connection refused or nginx response if port is open)
curl -v --connect-timeout 10 https://10.100.1.100:443 -k

# Or using telnet
telnet 10.100.1.100 443

# Expected success: "Connected to 10.100.1.100"
# Expected blocked: timeout/no response
```

---

### Test Case 3: HTTP to target (Port 80)

```bash
# Should SUCCEED if you're in Developer range (10.200.0.x)
# Should be BLOCKED if you're in DBA range (10.200.1.x)

curl -v --connect-timeout 10 http://10.100.1.100:80

# Expected success output:
# < HTTP/1.1 200 OK
# (nginx welcome page HTML)

# Expected blocked: "Connection timed out"

# Or using telnet:
telnet 10.100.1.100 80
```

---

### Test Case 4: PostgreSQL to target (Port 5432)

```bash
# Should SUCCEED if you're in DBA range (10.200.1.x)
# Should be BLOCKED if you're in Developer range (10.200.0.x)

# Using telnet
telnet 10.100.1.100 5432

# Expected success: "Connected to 10.100.1.100"
# Expected blocked: timeout

# Using psql client (if installed):
psql -h 10.100.1.100 -U testuser -d testdb -p 5432
# Password: P0C_T3st_2024!

# Expected success: psql prompt "testdb=>"
# Expected blocked: "could not connect to server: Connection timed out"
```

---

### Test Case 5: MySQL to target (Port 3306)

```bash
# Should SUCCEED if you're in DBA range (10.200.1.x)
# Should be BLOCKED if you're in Developer range (10.200.0.x)

telnet 10.100.1.100 3306

# Expected success: "Connected to 10.100.1.100"
# (Note: MySQL isn't actually installed, so you'll get "Connection refused"
#  which still proves the port is REACHABLE through the firewall)
# Expected blocked: timeout
```

---

### Test Case 6: RDP to target (Port 3389) — Should be BLOCKED for ALL

```bash
# Should be BLOCKED for ALL users regardless of group

telnet 10.100.1.100 3389

# Expected: timeout (blocked by Network Firewall drop-all rule)
```

---

### Test Case 7: Using nmap for quick port scan

```bash
# Scan multiple ports at once
nmap -Pn -p 22,80,443,3306,5432,3389 10.100.1.100 --host-timeout 30s

# Expected output for Developer (10.200.0.x):
# PORT     STATE    SERVICE
# 22/tcp   open     ssh
# 80/tcp   open     http
# 443/tcp  open     https
# 3306/tcp filtered mysql        <-- blocked by NFW
# 5432/tcp filtered postgresql   <-- blocked by NFW
# 3389/tcp filtered ms-wbt-server <-- blocked by NFW

# Expected output for DBA (10.200.1.x):
# PORT     STATE    SERVICE
# 22/tcp   filtered ssh          <-- blocked by NFW
# 80/tcp   filtered http         <-- blocked by NFW
# 443/tcp  filtered https        <-- blocked by NFW
# 3306/tcp open     mysql
# 5432/tcp open     postgresql
# 3389/tcp filtered ms-wbt-server <-- blocked by NFW
```

---

## Step 8: Verify in AWS Console

### Check Network Firewall Logs (Alert/Drop events)

```bash
# View recent alert logs (blocked connections)
aws logs filter-log-events \
  --log-group-name /aws/networkfirewall/poc-alerts \
  --region ap-south-1 \
  --start-time $(date -v-1H +%s000) \
  --query 'events[*].message' \
  --output text | python3 -m json.tool

# View flow logs (all traffic)
aws logs filter-log-events \
  --log-group-name /aws/networkfirewall/poc-flows \
  --region ap-south-1 \
  --start-time $(date -v-1H +%s000) \
  --query 'events[*].message' \
  --output text | python3 -m json.tool
```

### Check DynamoDB for Connection Audit

```bash
aws dynamodb scan \
  --table-name ClientVPN-UserIPMapping \
  --region ap-south-1 \
  --output table
```

### Check Client VPN Connection Logs

```bash
aws logs filter-log-events \
  --log-group-name /aws/clientvpn/poc-endpoint \
  --region ap-south-1 \
  --start-time $(date -v-1H +%s000) \
  --query 'events[*].message' \
  --output text
```

---

## Troubleshooting

### VPN connects but can't reach 10.100.1.100 at all

1. Check your route table: `netstat -rn | grep 10.100`
2. Verify split-tunnel route exists for `10.100.0.0/16`
3. Check TGW route tables in AWS Console:
   - TGW-RT-ClientVPN should have `0.0.0.0/0 → Inspection VPC attachment`
   - TGW-RT-Inspection should have `10.100.0.0/16 → Workload VPC attachment`
   - TGW-RT-Workload should have `10.200.0.0/16 → Inspection VPC attachment`

### All ports are blocked (even ones that should be allowed)

1. Check your assigned IP: `ifconfig utun0 | grep inet`
2. Verify it's in the expected range (10.200.0.x for Dev, 10.200.1.x for DBA)
3. Check Network Firewall rules match the source CIDR
4. Check Inspection VPC route tables have routes to Network Firewall endpoints

### All ports are open (nothing is blocked)

1. Verify Network Firewall is in the traffic path
2. Check Inspection VPC TGW subnet route table has `0.0.0.0/0 → Firewall endpoint`
3. Verify TGW routes send traffic through Inspection VPC

### Connection times out immediately

1. Check EC2 instance is running: 
   ```bash
   aws ec2 describe-instances --filters "Name=tag:Name,Values=POC-Target-Server" \
     --region ap-south-1 --query "Reservations[*].Instances[*].State.Name"
   ```
2. Check Security Group allows traffic from `10.200.0.0/16`
3. Verify Workload VPC has return route `10.200.0.0/16 → TGW`

---

## Summary: Expected Results Matrix

| # | Source IP Range | Destination | Port | Protocol | Expected |
|---|----------------|-------------|------|----------|----------|
| 1 | 10.200.0.x (Dev) | 10.100.1.100 | 22 | TCP | ✅ OPEN |
| 2 | 10.200.0.x (Dev) | 10.100.1.100 | 80 | TCP | ✅ OPEN |
| 3 | 10.200.0.x (Dev) | 10.100.1.100 | 443 | TCP | ✅ OPEN |
| 4 | 10.200.0.x (Dev) | 10.100.1.100 | 5432 | TCP | ❌ BLOCKED |
| 5 | 10.200.0.x (Dev) | 10.100.1.100 | 3306 | TCP | ❌ BLOCKED |
| 6 | 10.200.1.x (DBA) | 10.100.1.100 | 5432 | TCP | ✅ OPEN |
| 7 | 10.200.1.x (DBA) | 10.100.1.100 | 3306 | TCP | ✅ OPEN |
| 8 | 10.200.1.x (DBA) | 10.100.1.100 | 22 | TCP | ❌ BLOCKED |
| 9 | 10.200.1.x (DBA) | 10.100.1.100 | 80 | TCP | ❌ BLOCKED |
| 10 | Any | 10.100.1.100 | 3389 | TCP | ❌ BLOCKED |

---

## Cleanup

When done testing, delete the stack to avoid ongoing charges (especially ACM Private CA at ~$400/month):

```bash
aws cloudformation delete-stack \
  --stack-name NHA-CVPN-ANF \
  --region ap-south-1

# Monitor deletion
aws cloudformation wait stack-delete-complete \
  --stack-name NHA-CVPN-ANF \
  --region ap-south-1
```

Also manually delete the test Client VPN endpoint you created via console earlier:
```bash
aws ec2 delete-client-vpn-endpoint \
  --client-vpn-endpoint-id cvpn-endpoint-000f57376567d8662 \
  --region ap-south-1
```
