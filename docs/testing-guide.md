# Testing Guide — Port-Based Access Control

## Prerequisites

- Stack deployed successfully in `ap-south-1`
- AWS CLI v2 configured with appropriate credentials
- macOS (adjust commands for Linux/Windows where noted)
- OpenVPN-compatible client installed (see Step 4)

---

## Step 1: Get Stack Outputs

```bash
aws cloudformation describe-stacks \
  --stack-name NHA-CVPN-ANF \
  --region ap-south-1 \
  --query "Stacks[0].Outputs" \
  --output table
```

Note down:
- `ClientVpnEndpointId` (e.g., `cvpn-endpoint-0abc123...`)
- `WorkloadEC2PrivateIp` (the dynamically assigned IP of the target EC2 instance)

---

## Step 2: Download Client Certificates

```bash
mkdir -p ~/poc-clientvpn && cd ~/poc-clientvpn

# Client certificate
aws secretsmanager get-secret-value \
  --secret-id POC-DynAccess/ClientCert \
  --region ap-south-1 \
  --query SecretString --output text > client-cert.pem

# Client private key
aws secretsmanager get-secret-value \
  --secret-id POC-DynAccess/ClientKey \
  --region ap-south-1 \
  --query SecretString --output text > client-key.pem

# CA certificate chain
aws secretsmanager get-secret-value \
  --secret-id POC-DynAccess/CAChain \
  --region ap-south-1 \
  --query SecretString --output text > ca-chain.pem

# Verify files are not empty
wc -l client-cert.pem client-key.pem ca-chain.pem
```

**Console alternative:** Open Secrets Manager in the AWS Console → search for secrets starting with `POC-DynAccess/` → click each secret → "Retrieve secret value" → "Plaintext" tab → copy content into files manually.

---

## Step 3: Download and Prepare .ovpn Configuration

```bash
cd ~/poc-clientvpn

ENDPOINT_ID="cvpn-endpoint-XXXXXXXXXXXXXXXXX"  # from Step 1

aws ec2 export-client-vpn-client-configuration \
  --client-vpn-endpoint-id $ENDPOINT_ID \
  --region ap-south-1 \
  --output text > client-config.ovpn

# Embed client certificate
echo "" >> client-config.ovpn
echo "<cert>" >> client-config.ovpn
cat client-cert.pem >> client-config.ovpn
echo "</cert>" >> client-config.ovpn

# Embed client private key
echo "" >> client-config.ovpn
echo "<key>" >> client-config.ovpn
cat client-key.pem >> client-config.ovpn
echo "</key>" >> client-config.ovpn
```

> **If using SAML authentication:** Also add `auth-federate` on a new line before the `<cert>` block. This tells the VPN client to open a browser for SSO login.

**Console alternative:** VPC → Client VPN endpoints → select endpoint → "Download client configuration" → edit the `.ovpn` file in a text editor to append the cert and key blocks.

---

## Step 4: Install VPN Client

| Client | Platform | SAML Support | Link |
|--------|----------|:---:|------|
| AWS VPN Client (recommended) | macOS/Windows | ✅ | https://aws.amazon.com/vpn/client-vpn-download/ |
| Tunnelblick | macOS | ❌ | https://tunnelblick.net/downloads.html |
| OpenVPN Connect | Cross-platform | ❌ | https://openvpn.net/client/ |

**AWS VPN Client setup:**
1. Install the `.pkg`
2. Open → File → Manage Profiles → Add Profile
3. Display Name: `POC-ClientVPN`
4. VPN Configuration File: Browse to `~/poc-clientvpn/client-config.ovpn`
5. Add Profile → Select profile → Connect

---

## Step 5: Connect and Verify

1. Connect using your VPN client (wait 15-30 seconds)
2. Verify your assigned IP:

```bash
ifconfig | grep "inet 10.200"
```

Your IP determines your effective group:
- **10.200.0.x** → Developer group (cert-only auth)
- **10.200.1.x** → DBA group (cert-only auth)
- With SAML: group is determined by IdP membership, IP is assigned dynamically

3. Verify routing:

```bash
netstat -rn | grep 10.100
# Should show 10.100.0.0/16 routed via the VPN tunnel interface
```

---

## Step 6: Test Port Connectivity

> **Note:** The target EC2 IP is dynamically assigned. Use the `WorkloadEC2PrivateIp` value from Step 1 instead of `10.100.1.x` in the commands below. The seed data configures rules for the `10.100.1.0/24` subnet, so any IP in that range will be covered.

### Install test tools (one-time)

```bash
brew install telnet nmap  # optional, nc is pre-installed on macOS
```

### Run Tests

Use `nc` (netcat, pre-installed on macOS) for port connectivity tests:

```bash
# Syntax: nc -zv -w <timeout_seconds> <ip> <port>

# SSH (Port 22)
nc -zv -w 10 10.100.1.100 22

# HTTP (Port 80)
nc -zv -w 10 10.100.1.100 80

# HTTPS (Port 443)
nc -zv -w 10 10.100.1.100 443

# PostgreSQL (Port 5432)
nc -zv -w 10 10.100.1.100 5432

# MySQL (Port 3306)
nc -zv -w 10 10.100.1.100 3306

# RDP (Port 3389) — should be blocked for ALL
nc -zv -w 10 10.100.1.100 3389
```

**Reading the output:**
- `Connection to 10.100.1.100 port 22 [tcp/ssh] succeeded!` → Port is **ALLOWED** through the firewall
- `nc: connectx to 10.100.1.100 port 22 (tcp) failed: Operation timed out` → Port is **BLOCKED**
- `Connection refused` → Port is reachable (firewall allowed it) but no service is listening

### Quick scan with nmap (optional)

```bash
nmap -Pn -p 22,80,443,3306,5432,3389 10.100.1.100 --host-timeout 30s
```

### Alternative: curl for HTTP/HTTPS

```bash
curl -v --connect-timeout 10 http://10.100.1.100
curl -v --connect-timeout 10 -k https://10.100.1.100
```

---

## Expected Results

| Source (Your IP) | SSH (22) | HTTP (80) | HTTPS (443) | PostgreSQL (5432) | MySQL (3306) | RDP (3389) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **10.200.0.x** (Developer) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **10.200.1.x** (DBA) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Any other 10.200.x.x | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

✅ = Connection succeeds within 1-2 seconds
❌ = Connection times out (~10 seconds, blocked by Network Firewall)

---

## Step 7: Verify Audit Trail

### Network Firewall Logs (blocked connections)

```bash
aws logs filter-log-events \
  --log-group-name /aws/networkfirewall/POC-alerts \
  --region ap-south-1 \
  --start-time $(date -v-1H +%s000) \
  --query 'events[*].message' \
  --output text | python3 -m json.tool
```

### Network Firewall Flow Logs (all traffic)

```bash
aws logs filter-log-events \
  --log-group-name /aws/networkfirewall/POC-flows \
  --region ap-south-1 \
  --start-time $(date -v-1H +%s000) \
  --query 'events[*].message' \
  --output text | python3 -m json.tool
```

### DynamoDB Active Sessions

```bash
aws dynamodb scan \
  --table-name POC-ActiveSessions \
  --region ap-south-1 \
  --output table
```

### Client VPN Connection Logs

```bash
aws logs filter-log-events \
  --log-group-name /aws/clientvpn/POC-endpoint \
  --region ap-south-1 \
  --start-time $(date -v-1H +%s000) \
  --query 'events[*].message' \
  --output text
```

**Console alternative:** CloudWatch → Log groups → click the relevant log group → browse the most recent log stream.

---

## Troubleshooting

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| VPN connects but can't reach 10.100.1.100 at all | Missing route or TGW misconfiguration | Check `netstat -rn | grep 10.100`. Verify TGW route tables in console. |
| All ports blocked (even allowed ones) | IP not in expected range | Check `ifconfig | grep "inet 10.200"`. Verify NFW rules match the source CIDR. |
| All ports open (nothing blocked) | NFW not in traffic path | Verify Inspection VPC TGW subnet route table has `0.0.0.0/0 → Firewall endpoint`. |
| Immediate timeout on all ports | EC2 not running or SG blocking | Check EC2 state. Verify SG allows from `10.200.0.0/16`. |
| Browser doesn't open for SAML | Missing `auth-federate` in .ovpn | Add `auth-federate` line. Use AWS VPN Client (others don't support SAML). |

---

## Cleanup

> ⚠️ **ACM Private CA costs ~$400/month.** Delete the stack promptly after testing.

```bash
aws cloudformation delete-stack \
  --stack-name NHA-CVPN-ANF \
  --region ap-south-1

# Wait for deletion to complete
aws cloudformation wait stack-delete-complete \
  --stack-name NHA-CVPN-ANF \
  --region ap-south-1
```

**Console alternative:** CloudFormation → select stack → Delete → confirm.
