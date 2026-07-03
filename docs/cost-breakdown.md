# Detailed Cost Breakdown — Dynamic Port-Based Access Control Solution

## Assumptions

| Parameter | Value |
|-----------|-------|
| Region | ap-south-1 (Mumbai) |
| Total users | 400 |
| Concurrent users (peak) | 150 |
| Average concurrent users | 80 |
| Average session duration | 8 hours/day |
| Working days per month | 22 |
| Workload accounts | 3-5 |
| User groups | 5-10 |
| Availability Zones | 2 |

---

## 1. AWS Client VPN

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| Endpoint association (per AZ) | 2 AZs × $0.15/hour × 730 hours | $219.00 |
| Active connections | 80 avg users × 8 hrs × 22 days × $0.05/hour | $704.00 |

**Subtotal: ~$923/month**

Notes:
- Endpoint association is charged 24/7 regardless of usage
- Connection charges are only while users are actively connected
- Peak (150 users) would be: 150 × 8 × 22 × $0.05 = $1,320/month

---

## 2. AWS Network Firewall

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| Firewall endpoint (per AZ) | 2 endpoints × $0.395/hour × 730 hours | $576.70 |
| Data processing | ~50 GB/month × $0.065/GB | $3.25 |

**Subtotal: ~$580/month**

Notes:
- Endpoints run 24/7
- Data processing is relatively low since only VPN client traffic passes through
- 50 GB estimate: 80 users × 8 hrs × 22 days × ~3.5 KB/sec average = ~44 GB

---

## 3. AWS Transit Gateway

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| TGW attachment (Inspection VPC) | 1 × $0.07/hour × 730 hours | $51.10 |
| TGW attachment (Workload VPC) | 1 × $0.07/hour × 730 hours | $51.10 |
| TGW attachment (Client VPN) | 1 × $0.07/hour × 730 hours | $51.10 |
| Data processing | ~50 GB × $0.02/GB | $1.00 |

**Subtotal: ~$154/month**

Notes:
- Each additional workload account/VPC adds another $51.10/month
- With 5 accounts: 5 × $51.10 + Client VPN + Inspection = $357.70 + $102.20 = ~$460/month

---

## 4. ACM Private Certificate Authority

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| Private CA (general purpose) | 1 CA × $400/month | $400.00 |
| Certificates issued | ~5 certs × $0.75 | $3.75 |

**Subtotal: ~$404/month**

Notes:
- This is the single largest fixed cost
- For production, you likely already have a Private CA (shared cost)
- If using an existing org-wide CA, this cost is $0 for this solution

---

## 5. AWS Lambda

| Function | Invocations/month | Duration (ms) | Memory (MB) | Monthly Cost |
|----------|-------------------|---------------|-------------|-------------|
| Connect Handler | 400 users × 22 days × 1.5 connects = 13,200 | 400 | 128 | $0.04 |
| Cleanup/Provisioning | 1/min × 60 × 24 × 30 = 43,200 | 500 | 128 | $0.07 |
| Rule Writer | ~13,200 (1 per connect + 1 per disconnect) = 26,400 | 2,000 | 256 | $0.28 |

**Subtotal: ~$0.39/month**

Notes:
- Lambda is essentially free at this scale
- Free tier covers 1M requests/month and 400,000 GB-seconds
- All three functions combined are well within free tier

---

## 6. Amazon DynamoDB

| Table | Reads/month | Writes/month | Storage | Monthly Cost |
|-------|-------------|--------------|---------|-------------|
| GroupPermissions | ~43,200 (cleanup scans) + 13,200 (connect reads) | ~50 (admin updates) | <1 KB | $0.15 |
| ActiveSessions | ~43,200 (scans) + 26,400 (get/update) | ~26,400 (put + update + delete) | <10 KB | $0.35 |
| SIDCounter | ~13,200 (atomic increments) | ~13,200 | <1 KB | $0.05 |

**Subtotal: ~$0.55/month**

Notes:
- On-demand pricing: $1.25 per million write units, $0.25 per million read units
- Well within free tier (25 GB storage, 25 WCU, 25 RCU)

---

## 7. Amazon SQS

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| Messages sent/received | ~26,400 × 2 (send + receive) = 52,800 | $0.00 |

**Subtotal: ~$0.00/month**

Notes:
- First 1 million requests/month are free
- We use ~53K requests/month — well within free tier

---

## 8. Amazon CloudWatch

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| Log ingestion (NFW alerts) | ~2 GB/month × $0.67/GB | $1.34 |
| Log ingestion (NFW flows) | ~10 GB/month × $0.67/GB | $6.70 |
| Log ingestion (Client VPN) | ~1 GB/month × $0.67/GB | $0.67 |
| Log ingestion (Lambda) | ~0.5 GB/month × $0.67/GB | $0.34 |
| Log storage (30 day retention) | ~13.5 GB × $0.033/GB | $0.45 |
| EventBridge (cleanup schedule) | 43,200 events × $1/million | $0.04 |

**Subtotal: ~$9.54/month**

Notes:
- NFW flow logs are the biggest contributor
- Can reduce by disabling flow logs or reducing retention
- Alert logs are critical for security — keep these

---

## 9. VPC Endpoints (SSM)

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| Interface endpoints | 3 endpoints × $0.014/hour × 730 hours | $30.66 |
| Data processing | ~1 GB × $0.01/GB | $0.01 |

**Subtotal: ~$31/month**

Notes:
- 3 endpoints: ssm, ssmmessages, ec2messages
- Only needed if EC2 instances are in private subnets without NAT
- Can be removed if using NAT Gateway or public subnets for management

---

## 10. Amazon API Gateway (Admin UI)

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| REST API requests | ~500 requests/month (admin usage) | $0.00 |

**Subtotal: ~$0.00/month**

Notes:
- First 1 million requests free
- Admin UI is used infrequently — negligible cost

---

## 11. EC2 Instances (Workload — not part of solution cost)

| Component | Calculation | Monthly Cost |
|-----------|-------------|-------------|
| t3.micro (test instance) | 1 × $0.0108/hour × 730 | $7.88 |

**Subtotal: ~$8/month** (POC only, customer's workload cost)

---

## Total Monthly Cost Summary

| Component | Monthly Cost | % of Total |
|-----------|-------------|-----------|
| AWS Client VPN | $923 | 43.5% |
| AWS Network Firewall | $580 | 27.3% |
| ACM Private CA | $404 | 19.0% |
| Transit Gateway (3 attachments) | $154 | 7.3% |
| VPC Endpoints (SSM) | $31 | 1.5% |
| CloudWatch Logs | $10 | 0.5% |
| Lambda + DynamoDB + SQS + API GW | $1 | <0.1% |
| **TOTAL** | **~$2,103/month** | 100% |

---

## Cost with Scale Variations

| Scenario | Concurrent Users | Client VPN Cost | Total |
|----------|-----------------|-----------------|-------|
| Light (POC/Dev) | 10-20 | ~$88 | ~$1,267 |
| Medium (Team) | 50-80 | ~$440-704 | ~$1,619-1,883 |
| **Production (as designed)** | **80-150** | **$704-1,320** | **$1,883-$2,499** |
| Heavy | 200-300 | $1,760-2,640 | $2,939-4,119 |

---

## Cost Optimization Opportunities

| Optimization | Savings | Trade-off |
|-------------|---------|-----------|
| Use existing org Private CA | -$400/month | Dependency on central team |
| Remove SSM VPC endpoints (use NAT) | -$31/month | NAT costs ~$45 but shared |
| Reduce NFW to 1 AZ (non-prod) | -$288/month | No HA, single point of failure |
| Disable NFW flow logs | -$7/month | Less visibility |
| Reduce Client VPN to 1 AZ | -$110/month | Reduced availability |
| Reserved pricing (Savings Plans) | -10-20% on compute | 1-year commitment |

**Minimum viable production cost (with org CA, 1 AZ NFW): ~$1,200/month**

---

## Comparison: This Solution vs Alternatives

| Solution | Monthly Cost | Per-User/Month | Granularity |
|----------|-------------|----------------|-------------|
| **This solution (NFW dynamic)** | **~$2,100** | **~$5.25** | Per-user, per-port, per-resource |
| AWS Client VPN + static SGs | ~$1,100 | ~$2.75 | Per-group CIDR only |
| Third-party VPN (Zscaler/Palo Alto) | ~$4,000-8,000 | ~$10-20 | Full ZTNA |
| AWS Verified Access | ~$1,500 | ~$3.75 | HTTP/HTTPS only (no TCP) |
| Multiple Client VPN endpoints | ~$1,800 | ~$4.50 | Per-group only, no multi-group |

---

## Annual Cost Projection

| Component | Annual Cost |
|-----------|------------|
| Production (80 avg concurrent) | ~$25,200/year |
| With Private CA shared | ~$20,400/year |
| Fully optimized (1 AZ, shared CA) | ~$14,400/year |
