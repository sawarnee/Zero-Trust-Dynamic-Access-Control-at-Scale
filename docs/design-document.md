# Design Document: Centralized Port-Based Per-User Access Control via AWS Client VPN

## Document Information

| Field | Value |
|-------|-------|
| Version | 1.0 |
| Date | May 2026 |
| Status | Draft — For Team Review |
| Region | ap-south-1 (Mumbai) |

---

## 1. Executive Summary

This document describes the architecture for a centralized, dynamic, per-user port-level access control system using AWS Client VPN, Transit Gateway, and AWS Network Firewall. The solution enables granular control over which users can access which resources on which ports, across multiple AWS accounts under the same organization.

**Key capabilities:**
- Single Client VPN endpoint serving all users (up to 400)
- SAML-based authentication with group membership from corporate IdP
- Dynamic per-user firewall rules based on group membership
- Support for users belonging to multiple groups (union of permissions)
- Centralized enforcement across multiple AWS accounts
- Automatic rule cleanup on user disconnection
- Full audit trail of access grants and revocations

---

## 2. Requirements

### 2.1 Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | Users must authenticate via corporate identity provider (SAML) |
| FR-2 | Access to specific ports on specific resources must be controlled per user group |
| FR-3 | A user belonging to multiple groups must receive the union of all group permissions |
| FR-4 | Access rules must be dynamically applied when a user connects to VPN |
| FR-5 | Access rules must be automatically removed when a user disconnects |
| FR-6 | The solution must work across multiple AWS accounts under the same organization |
| FR-7 | Group-to-permission mappings must be easily updatable without infrastructure redeployment |
| FR-8 | All access grants and revocations must be auditable |

### 2.2 Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR-1 | Support up to 400 total users |
| NFR-2 | Support up to 150 concurrent VPN connections |
| NFR-3 | Support 5-10 user groups |
| NFR-4 | Access provisioning latency: under 60 seconds after VPN connection |
| NFR-5 | Access revocation latency: under 5 minutes after VPN disconnection |
| NFR-6 | Single AWS region deployment (ap-south-1) |
| NFR-7 | Multiple workload accounts (5-20 accounts) |
| NFR-8 | Centralized management from a single networking/security account |

### 2.3 Constraints

| Constraint | Detail |
|------------|--------|
| No per-account SG management | Security Groups cannot cross account boundaries; managing dynamic SGs in 10+ accounts is operationally infeasible |
| No native disconnect trigger | AWS Client VPN does not provide a Lambda trigger for disconnection events |
| NFW update propagation | Network Firewall rule updates take 15-60 seconds to propagate |
| Client VPN IP assignment | Cannot deterministically assign specific IPs to specific users/groups from a single endpoint |

---

## 3. Architecture Overview

### 3.1 High-Level Architecture

```
                    ┌─────────────────────┐
                    │  Corporate IdP       │
                    │  (IAM Identity Center│
                    │   / Okta / Azure AD) │
                    │                      │
                    │  Groups:             │
                    │  • Developers        │
                    │  • DBAdmins          │
                    │  • NetworkAdmins     │
                    │  • Auditors          │
                    │  • AppSupport        │
                    │  • ... (5-10 groups) │
                    └──────────┬───────────┘
                               │ SAML 2.0
                               ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                    NETWORKING / SECURITY ACCOUNT                           │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  AWS Client VPN Endpoint                                            │  │
│  │  • Client CIDR: 10.200.0.0/16                                      │  │
│  │  • Auth: SAML (federated) + Mutual Certificate                     │  │
│  │  • Transport: UDP/443                                               │  │
│  │  • Split Tunnel: Enabled                                            │  │
│  │  • Association: Transit Gateway (native, no SNAT)                   │  │
│  │  • Client Connect Handler: Lambda (on-connect trigger)              │  │
│  └────────────────────────────────┬───────────────────────────────────┘  │
│                                   │                                       │
│  ┌────────────────────────────────▼───────────────────────────────────┐  │
│  │  Transit Gateway (shared via AWS RAM)                               │  │
│  │  • CIDR: 10.250.0.0/16                                             │  │
│  │  • Route Tables: ClientVPN, Inspection, Workload                    │  │
│  │  • Attachments: ClientVPN, Inspection VPC, Workload VPCs (multi)   │  │
│  └────────────────────────────────┬───────────────────────────────────┘  │
│                                   │                                       │
│  ┌────────────────────────────────▼───────────────────────────────────┐  │
│  │  Inspection VPC (100.64.0.0/16)                                     │  │
│  │  • AWS Network Firewall (Suricata, STRICT_ORDER)                    │  │
│  │  • Dynamic per-user PASS rules (managed by Lambda)                  │  │
│  │  • Static DROP-ALL default rules                                    │  │
│  │  • Appliance mode enabled on TGW attachment                         │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Supporting Services                                                │  │
│  │  • DynamoDB: GroupPermissions table + ActiveSessions table          │  │
│  │  • SQS: Rule update queue (serialization)                           │  │
│  │  • Lambda: Connect Handler, Rule Writer, Cleanup                    │  │
│  │  • EventBridge: 1-minute cleanup/provisioning schedule                │  │
│  │  • CloudWatch: Logs, metrics, alarms                                │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
          │                         │                         │
          ▼                         ▼                         ▼
┌──────────────────┐  ┌──────────────────────┐  ┌──────────────────────────┐
│ WORKLOAD ACCT A   │  │ WORKLOAD ACCT B       │  │ WORKLOAD ACCT C           │
│ VPC: 10.100.0.0/16│  │ VPC: 10.101.0.0/16   │  │ VPC: 10.102.0.0/16       │
│                   │  │                       │  │                           │
│ • App Servers     │  │ • Prod Web Servers    │  │ • RDS PostgreSQL          │
│ • Build Servers   │  │ • API Servers         │  │ • RDS MySQL               │
│                   │  │                       │  │ • ElastiCache             │
│ TGW Attachment    │  │ TGW Attachment        │  │ TGW Attachment            │
│ (via RAM share)   │  │ (via RAM share)       │  │ (via RAM share)           │
└──────────────────┘  └──────────────────────┘  └──────────────────────────┘
```

### 3.2 Design Principles

1. **Centralized enforcement** — All access control decisions happen at the Network Firewall in the networking account. Workload accounts don't need to manage per-user rules.

2. **Identity-driven access** — User's group membership (from SAML) determines what they can access. No reliance on IP ranges for group identification.

3. **Least privilege by default** — Default action is DROP. Only explicitly granted access (via dynamic rules) is allowed.

4. **Serialized updates** — SQS queue ensures rule updates are applied sequentially, eliminating race conditions.

5. **Defense in depth** — Network Firewall provides centralized enforcement; workload account SGs provide broad secondary filtering.

6. **Auditable** — Every access grant and revocation is logged with user identity, timestamp, and specific permissions.

---

## 4. Detailed Component Design

### 4.1 Identity Provider (SAML)

**Recommended: AWS IAM Identity Center** (included with AWS Organizations, no additional cost)

**Configuration:**
- SAML 2.0 application configured for Client VPN
- ACS URL: `http://127.0.0.1:35001`
- Audience URI: `urn:amazon:webservices:clientvpn`
- Attribute mapping: `memberOf` → user's group list

**Groups (example):**

| Group | Description | Members (example) |
|-------|-------------|-------------------|
| Developers | Application developers | 80 users |
| DBAdmins | Database administrators | 20 users |
| NetworkAdmins | Network/infra team | 10 users |
| AppSupport | Application support | 50 users |
| SecurityAuditors | Security team | 15 users |
| DataEngineers | Data/ETL team | 40 users |
| QATesters | QA/Testing team | 60 users |
| DevOps | CI/CD and deployment | 25 users |
| Managers | Read-only dashboards | 30 users |
| ExternalVendors | Third-party contractors | 70 users |

**Multi-group example:** A DevOps engineer might be in `[DevOps, Developers, NetworkAdmins]`

---

### 4.2 AWS Client VPN Endpoint

| Property | Value |
|----------|-------|
| Client CIDR | 10.200.0.0/16 (~65,000 IPs, supports 400 users easily) |
| Authentication | SAML (federated) + Mutual TLS Certificate |
| Association | Transit Gateway (native, preserves source IPs) |
| Transport | UDP/443 |
| Split Tunnel | Enabled |
| Session Timeout | 12 hours |
| Client Connect Handler | Lambda function |
| Connection Logging | CloudWatch Logs |
| AZs | ap-south-1a, ap-south-1b |

**Authorization Rules:**

| Destination CIDR | Access Group | Description |
|-----------------|--------------|-------------|
| 10.100.0.0/16 | All Groups | Account A workloads |
| 10.101.0.0/16 | All Groups | Account B workloads |
| 10.102.0.0/16 | All Groups | Account C workloads |

Note: Authorization rules are broad (allow all authenticated users to reach workload CIDRs). Fine-grained port-level filtering is handled by Network Firewall.

**Client VPN Routes:**

| Destination | Target |
|-------------|--------|
| 10.100.0.0/16 | Transit Gateway |
| 10.101.0.0/16 | Transit Gateway |
| 10.102.0.0/16 | Transit Gateway |

---

### 4.3 Transit Gateway

| Property | Value |
|----------|-------|
| CIDR | 10.250.0.0/16 |
| Default RT Association | Disabled |
| Default RT Propagation | Disabled |
| DNS Support | Enabled |
| Shared via | AWS RAM (to workload accounts) |

**Route Tables:**

**TGW-RT-ClientVPN** (associated with Client VPN attachment):

| Destination | Target | Purpose |
|-------------|--------|---------|
| 0.0.0.0/0 | Inspection VPC attachment | All VPN traffic goes through firewall |

**TGW-RT-Inspection** (associated with Inspection VPC attachment):

| Destination | Target | Purpose |
|-------------|--------|---------|
| 10.100.0.0/16 | Account A VPC attachment | Forward to workload |
| 10.101.0.0/16 | Account B VPC attachment | Forward to workload |
| 10.102.0.0/16 | Account C VPC attachment | Forward to workload |
| 10.200.0.0/16 | Client VPN attachment (propagated) | Return traffic to VPN clients |

**TGW-RT-Workload** (associated with all workload VPC attachments):

| Destination | Target | Purpose |
|-------------|--------|---------|
| 10.200.0.0/16 | Inspection VPC attachment | Return traffic goes through firewall |

---

### 4.4 Inspection VPC & Network Firewall

**VPC CIDR:** 100.64.0.0/16

**Subnets (2 AZs):**

| Subnet | CIDR | AZ | Purpose |
|--------|------|-----|---------|
| Firewall-AZ1 | 100.64.1.0/24 | ap-south-1a | NFW endpoints |
| Firewall-AZ2 | 100.64.2.0/24 | ap-south-1b | NFW endpoints |
| TGW-AZ1 | 100.64.3.0/24 | ap-south-1a | TGW ENIs |
| TGW-AZ2 | 100.64.4.0/24 | ap-south-1b | TGW ENIs |

**Route Tables (per-AZ for symmetric routing):**

TGW-Subnet-RT-AZ1: `0.0.0.0/0 → Firewall endpoint AZ1`
TGW-Subnet-RT-AZ2: `0.0.0.0/0 → Firewall endpoint AZ2`
Firewall-Subnet-RT: `10.200.0.0/16 → TGW` | `10.100.0.0/14 → TGW`

**Network Firewall Configuration:**

| Property | Value |
|----------|-------|
| Stateful Rule Order | STRICT_ORDER |
| Default Action | aws:drop_established, aws:alert_established |
| Appliance Mode | Enabled (on TGW attachment) |

**Rule Groups:**

| Rule Group | Capacity | Purpose | Managed By |
|------------|----------|---------|------------|
| Dynamic-UserAccess | 5000 | Per-user PASS rules | Lambda (automated) |
| Static-DenyAll | 100 | Default deny rules | CloudFormation (static) |

**Static-DenyAll Rules (always present, lowest priority):**

```
drop tcp any any -> 10.100.0.0/14 any (msg:"DENY: All unauthorized TCP"; sid:99001; rev:1;)
drop udp any any -> 10.100.0.0/14 any (msg:"DENY: All unauthorized UDP"; sid:99002; rev:1;)
drop icmp any any -> 10.100.0.0/14 any (msg:"DENY: All unauthorized ICMP"; sid:99003; rev:1;)
```

**Dynamic-UserAccess Rules (example, managed by Lambda):**

```
# User: john.doe (10.200.0.162) - Groups: [Developers, DBAdmins]
pass tcp 10.200.0.162/32 any -> 10.100.1.10/32 22 (msg:"john.doe->app-server:ssh"; sid:10001; rev:1;)
pass tcp 10.200.0.162/32 any -> 10.100.1.10/32 80 (msg:"john.doe->app-server:http"; sid:10002; rev:1;)
pass tcp 10.200.0.162/32 any -> 10.100.1.10/32 443 (msg:"john.doe->app-server:https"; sid:10003; rev:1;)
pass tcp 10.200.0.162/32 any -> 10.102.1.30/32 5432 (msg:"john.doe->rds-pg:postgresql"; sid:10004; rev:1;)
pass tcp 10.200.0.162/32 any -> 10.102.1.31/32 3306 (msg:"john.doe->rds-mysql:mysql"; sid:10005; rev:1;)

# User: jane.smith (10.200.0.45) - Groups: [Developers]
pass tcp 10.200.0.45/32 any -> 10.100.1.10/32 22 (msg:"jane.smith->app-server:ssh"; sid:10006; rev:1;)
pass tcp 10.200.0.45/32 any -> 10.100.1.10/32 80 (msg:"jane.smith->app-server:http"; sid:10007; rev:1;)
pass tcp 10.200.0.45/32 any -> 10.100.1.10/32 443 (msg:"jane.smith->app-server:https"; sid:10008; rev:1;)

# User: bob.dba (10.200.1.88) - Groups: [DBAdmins, SecurityAuditors]
pass tcp 10.200.1.88/32 any -> 10.102.1.30/32 5432 (msg:"bob.dba->rds-pg:postgresql"; sid:10009; rev:1;)
pass tcp 10.200.1.88/32 any -> 10.102.1.31/32 3306 (msg:"bob.dba->rds-mysql:mysql"; sid:10010; rev:1;)
pass tcp 10.200.1.88/32 any -> 10.101.1.20/32 443 (msg:"bob.dba->prod-web:https-audit"; sid:10011; rev:1;)
```

---

### 4.5 DynamoDB Tables

**Table: GroupPermissions**

Stores the mapping of groups to allowed resources and ports. Updated by administrators when access policies change.

| Attribute | Type | Description |
|-----------|------|-------------|
| group_name (PK) | String | Group identifier from IdP |
| permissions | List | Array of {destination, ports, protocol, description} |

**Example entries:**

```json
{
  "group_name": "Developers",
  "permissions": [
    {"destination": "10.100.1.10/32", "ports": [22, 80, 443], "protocol": "tcp", "description": "App Server A"},
    {"destination": "10.100.1.11/32", "ports": [22, 8080], "protocol": "tcp", "description": "Build Server"},
    {"destination": "10.101.1.20/32", "ports": [443], "protocol": "tcp", "description": "Prod Web (read-only)"}
  ]
}

{
  "group_name": "DBAdmins",
  "permissions": [
    {"destination": "10.102.1.30/32", "ports": [5432], "protocol": "tcp", "description": "RDS PostgreSQL"},
    {"destination": "10.102.1.31/32", "ports": [3306], "protocol": "tcp", "description": "RDS MySQL"},
    {"destination": "10.102.1.32/32", "ports": [6379], "protocol": "tcp", "description": "ElastiCache Redis"}
  ]
}

{
  "group_name": "NetworkAdmins",
  "permissions": [
    {"destination": "10.100.0.0/16", "ports": [22, 161, 162], "protocol": "tcp", "description": "Account A - SSH/SNMP"},
    {"destination": "10.101.0.0/16", "ports": [22, 161, 162], "protocol": "tcp", "description": "Account B - SSH/SNMP"},
    {"destination": "10.102.0.0/16", "ports": [22, 161, 162], "protocol": "tcp", "description": "Account C - SSH/SNMP"}
  ]
}
```

**Table: ActiveSessions**

Tracks currently connected users and their assigned firewall rules.

| Attribute | Type | Description |
|-----------|------|-------------|
| connection_id (PK) | String | Client VPN connection ID |
| username | String | User's identity from SAML |
| assigned_ip | String | IP assigned from Client CIDR |
| groups | List | User's group memberships |
| rule_sids | List | SIDs of Suricata rules created for this session |
| connected_at | String | ISO timestamp of connection |
| ttl | Number | DynamoDB TTL (epoch + 12 hours) |

**Table: SIDCounter**

Atomic counter for generating unique Suricata rule SIDs.

| Attribute | Type | Description |
|-----------|------|-------------|
| counter_name (PK) | String | Always "sid_counter" |
| current_value | Number | Current SID value (atomic increment) |

---

### 4.6 Lambda Functions

#### 4.6.1 Client Connect Handler

**Trigger:** Client VPN connection event (automatic)
**Timeout:** 30 seconds
**Purpose:** Authenticate user, resolve permissions, queue rule creation

**Flow:**

```
1. Receive connection event:
   {
     "connection-id": "cvpn-connection-abc123",
     "endpoint-id": "cvpn-endpoint-xyz",
     "username": "john.doe@company.com",
     "groups": ["Developers", "DBAdmins"],
     "common-name": "john.doe",
     "public-ip": "203.0.113.50"
   }

2. Query GroupPermissions table for each group in user's groups[]

3. Compute effective permissions (union):
   Developers: [{10.100.1.10: [22,80,443]}, {10.100.1.11: [22,8080]}, ...]
   DBAdmins:   [{10.102.1.30: [5432]}, {10.102.1.31: [3306]}, ...]
   Effective:  [{10.100.1.10: [22,80,443]}, {10.100.1.11: [22,8080]},
                {10.102.1.30: [5432]}, {10.102.1.31: [3306]}, ...]

4. Note: assigned_ip is available in the event as the client's tunnel IP

5. Send message to SQS RuleUpdateQueue:
   {
     "action": "ADD",
     "connection_id": "cvpn-connection-abc123",
     "username": "john.doe@company.com",
     "assigned_ip": "10.200.0.162",
     "permissions": [effective permissions list]
   }

6. Store session in ActiveSessions DynamoDB table

7. Return: {"allow": true, "schema-version": "v3"}
```

**Note on assigned_ip:** The Client Connect Handler event includes the user's assigned tunnel IP. This is the IP that will appear as the source in Network Firewall.

#### 4.6.2 Rule Writer Lambda

**Trigger:** SQS queue (RuleUpdateQueue)
**Reserved Concurrency:** 1 (ensures serialized processing)
**Timeout:** 120 seconds
**Batch Size:** 10 messages
**Purpose:** Apply rule changes to Network Firewall atomically

**Flow:**

```
1. Receive batch of SQS messages (ADD or REMOVE actions)

2. Call DescribeRuleGroup to get current rules

3. Parse existing Suricata rules string

4. For each ADD message:
   a. Get next SID from SIDCounter (atomic increment)
   b. Generate Suricata PASS rules for each permission
   c. Append to rules string
   d. Record SIDs in ActiveSessions table

5. For each REMOVE message:
   a. Look up SIDs from ActiveSessions table
   b. Remove those rules from rules string
   c. Delete ActiveSessions entry

6. Call UpdateRuleGroup with new rules string

7. Delete processed SQS messages
```

**Concurrency = 1 ensures:**
- No two Lambda invocations read-modify-write the rule group simultaneously
- No lost updates or race conditions
- Batching multiple changes into a single UpdateRuleGroup call (efficiency)

#### 4.6.3 Cleanup & Provisioning Lambda

**Trigger:** EventBridge scheduled rule (every 1 minute)
**Timeout:** 120 seconds
**Purpose:** Provision rules for newly connected users (assign IPs) and remove rules for disconnected users

**Flow:**

```
1. Call DescribeClientVpnConnections to get all active connections
   (filter: status = "active")

2. Scan ActiveSessions DynamoDB table

3. For each session in DynamoDB NOT in active connections list:
   a. Send REMOVE message to SQS RuleUpdateQueue:
      {
        "action": "REMOVE",
        "connection_id": "cvpn-connection-abc123",
        "username": "john.doe@company.com"
      }

4. Log cleanup actions to CloudWatch
```

**Safety mechanisms:**
- DynamoDB TTL (12 hours) auto-expires entries even if cleanup fails
- Reconciliation: if a rule exists in NFW but not in DynamoDB, it's orphaned and should be removed
- Monthly full reconciliation Lambda compares NFW rules vs DynamoDB and removes any orphans

---

### 4.7 SQS Queue

| Property | Value |
|----------|-------|
| Queue Name | NFW-RuleUpdate-Queue |
| Type | Standard |
| Visibility Timeout | 180 seconds |
| Message Retention | 4 hours |
| Dead Letter Queue | Yes (after 3 failed attempts) |

**Purpose:** Serializes all rule update operations to prevent race conditions when multiple users connect/disconnect simultaneously.

---

### 4.8 Workload Account VPCs

Each workload account has:
- VPC attached to the shared Transit Gateway (via RAM)
- Broad Security Groups allowing `10.200.0.0/16` on relevant ports
- Return route: `10.200.0.0/16 → Transit Gateway`

**Security Groups in workload accounts (broad, secondary defense):**

```
Inbound:
  TCP 22   from 10.200.0.0/16  (SSH - if any group needs it)
  TCP 80   from 10.200.0.0/16  (HTTP)
  TCP 443  from 10.200.0.0/16  (HTTPS)
  TCP 5432 from 10.200.0.0/16  (PostgreSQL)
  TCP 3306 from 10.200.0.0/16  (MySQL)
  ... (all ports that any group might need)

Outbound:
  All traffic allowed
```

These SGs are intentionally broad — the Network Firewall handles per-user filtering. SGs provide defense-in-depth (e.g., if NFW is misconfigured, SGs still block ports not in the list).

---

## 5. Data Flow

### 5.1 Connection Flow (User Connects)

```
┌──────┐    ┌──────────┐    ┌─────────┐    ┌─────────┐    ┌──────────┐    ┌─────────┐
│ User │    │Client VPN│    │ Connect │    │  SQS    │    │Rule Writer│   │  NFW    │
│      │    │ Endpoint │    │ Handler │    │  Queue  │    │  Lambda   │   │         │
└──┬───┘    └────┬─────┘    └────┬────┘    └────┬────┘    └─────┬─────┘   └────┬────┘
   │             │               │              │               │              │
   │ 1.Connect   │               │              │               │              │
   │ (SAML auth) │               │              │               │              │
   │────────────▶│               │              │               │              │
   │             │               │              │               │              │
   │             │ 2.Invoke      │              │               │              │
   │             │ (groups,ip)   │              │               │              │
   │             │──────────────▶│              │               │              │
   │             │               │              │               │              │
   │             │               │ 3.Lookup     │               │              │
   │             │               │ permissions  │               │              │
   │             │               │ (DynamoDB)   │               │              │
   │             │               │              │               │              │
   │             │               │ 4.Send rules │               │              │
   │             │               │─────────────▶│               │              │
   │             │               │              │               │              │
   │             │               │ 5.Store      │               │              │
   │             │               │ session      │               │              │
   │             │               │ (DynamoDB)   │               │              │
   │             │               │              │               │              │
   │             │ 6.allow=true  │              │               │              │
   │             │◀──────────────│              │               │              │
   │             │               │              │               │              │
   │ 7.Connected │               │              │ 8.Process     │              │
   │◀────────────│               │              │──────────────▶│              │
   │             │               │              │               │              │
   │             │               │              │               │ 9.Update     │
   │             │               │              │               │ RuleGroup    │
   │             │               │              │               │─────────────▶│
   │             │               │              │               │              │
   │             │               │              │               │  10.Rules    │
   │             │               │              │               │  propagate   │
   │             │               │              │               │  (15-60s)    │
   │             │               │              │               │              │
   │ 11.Access   │               │              │               │              │
   │ available   │               │              │               │              │
   │ (after ~60s)│               │              │               │              │
```

### 5.2 Traffic Flow (User Accesses Resource)

```
User (10.200.0.162)
    │
    │ TCP SYN to 10.102.1.30:5432
    ▼
Client VPN Endpoint
    │ Source IP preserved (no SNAT)
    ▼
Transit Gateway
    │ TGW-RT-ClientVPN: 0.0.0.0/0 → Inspection VPC
    ▼
Inspection VPC (TGW Subnet)
    │ Route: 0.0.0.0/0 → NFW endpoint (same AZ)
    ▼
AWS Network Firewall
    │ Evaluates rules (STRICT_ORDER):
    │ ✅ MATCH: pass tcp 10.200.0.162/32 any -> 10.102.1.30/32 5432
    │ Action: PASS
    ▼
Inspection VPC (Firewall Subnet)
    │ Route: 10.102.0.0/16 → Transit Gateway
    ▼
Transit Gateway
    │ TGW-RT-Inspection: 10.102.0.0/16 → Account C VPC attachment
    ▼
Account C VPC (10.102.0.0/16)
    │ Security Group: Allow TCP 5432 from 10.200.0.0/16 ✅
    ▼
RDS Instance (10.102.1.30:5432)
    │ Connection established ✅
```

### 5.3 Blocked Traffic Flow

```
User (10.200.0.162) — Groups: [Developers] (no DBAdmin)
    │
    │ TCP SYN to 10.102.1.30:5432
    ▼
Client VPN → Transit Gateway → Inspection VPC → Network Firewall
    │
    │ Evaluates rules (STRICT_ORDER):
    │ ❌ No PASS rule for 10.200.0.162 → 10.102.1.30:5432
    │ ✅ MATCH: drop tcp any any -> 10.100.0.0/14 any (SID:99001)
    │ Action: DROP
    │
    │ Alert logged to CloudWatch (/aws/networkfirewall/alerts)
    ▼
Connection times out on client side
```

### 5.4 Disconnection Flow

```
┌──────┐    ┌──────────┐    ┌──────────┐    ┌─────────┐    ┌──────────┐    ┌─────────┐
│ User │    │Client VPN│    │EventBridge│   │ Cleanup │    │  SQS     │    │Rule Writer│
│      │    │ Endpoint │    │ (5 min)  │    │ Lambda  │    │  Queue   │    │  Lambda   │
└──┬───┘    └────┬─────┘    └────┬─────┘    └────┬────┘    └────┬─────┘    └─────┬────┘
   │             │               │               │              │               │
   │ 1.Disconnect│               │               │              │               │
   │────────────▶│               │               │              │               │
   │             │               │               │              │               │
   │             │ 2.Session     │               │              │               │
   │             │ terminated    │               │              │               │
   │             │               │               │              │               │
   │             │               │ 3.Trigger     │              │               │
   │             │               │ (every 1 min) │              │               │
   │             │               │──────────────▶│              │               │
   │             │               │               │              │               │
   │             │               │               │ 4.Describe   │              │
   │             │               │               │ connections  │              │
   │             │               │               │ (active list)│              │
   │             │               │               │              │               │
   │             │               │               │ 5.Compare vs │              │
   │             │               │               │ DynamoDB     │              │
   │             │               │               │              │               │
   │             │               │               │ 6.Send REMOVE│              │
   │             │               │               │─────────────▶│              │
   │             │               │               │              │               │
   │             │               │               │              │ 7.Process     │
   │             │               │               │              │──────────────▶│
   │             │               │               │              │               │
   │             │               │               │              │  8.Remove     │
   │             │               │               │              │  rules from   │
   │             │               │               │              │  NFW          │
   │             │               │               │              │               │
   │             │               │               │              │  9.Delete     │
   │             │               │               │              │  DynamoDB     │
   │             │               │               │              │  entry        │
```

---

## 6. Capacity Planning

### 6.1 Network Firewall Rule Capacity

| Metric | Calculation | Value |
|--------|-------------|-------|
| Max concurrent users | 150 | |
| Avg rules per user | 6 (avg 2 groups × 3 permissions each) | |
| Max rules per user | 15 (user in 5 groups × 3 permissions each) | |
| Typical concurrent rules | 150 × 6 | 900 |
| Peak concurrent rules | 150 × 15 | 2,250 |
| Static deny rules | 3 | 3 |
| **Rule group capacity needed** | | **3,000 (with headroom: 5,000)** |
| NFW max capacity per rule group | | 30,000 ✅ |

### 6.2 API Rate Limits

| API Call | Rate Limit | Our Usage | Headroom |
|----------|-----------|-----------|----------|
| UpdateRuleGroup | 10 req/sec | ~1 per 30 sec (batched) | ✅ Large |
| DescribeRuleGroup | 25 req/sec | ~1 per 30 sec | ✅ Large |
| DescribeClientVpnConnections | 15 req/sec | 1 per 5 min | ✅ Large |
| DynamoDB writes | On-demand (unlimited) | ~20/hour | ✅ |

### 6.3 SID Management

| Metric | Value |
|--------|-------|
| SID range | 10000 - 99000 |
| Available SIDs | 89,000 |
| SIDs used per day (400 users × 6 rules) | 2,400 |
| SID recycling | After session ends, SIDs are freed |
| Max concurrent SIDs | ~2,250 (peak) |

SIDs are recycled when rules are removed. The counter wraps around or resets daily.

---

## 7. Security Considerations

### 7.1 Threat Model

| Threat | Mitigation |
|--------|-----------|
| User spoofs another user's IP | Not possible — Client VPN assigns IPs; users cannot choose |
| Stale rules after disconnect | Cleanup Lambda runs every 1 min; DynamoDB TTL at 12 hours; monthly reconciliation |
| Lambda failure leaves rules in place | Acceptable (user still authenticated); cleanup catches it next cycle |
| Lambda failure prevents rule creation | User has no access (fail-closed); retry via SQS DLQ |
| Unauthorized rule modification | IAM restricts NFW UpdateRuleGroup to Rule Writer Lambda role only |
| DynamoDB tampering | IAM restricts write access to Lambda roles only |
| SAML assertion manipulation | IdP signs assertions; Client VPN validates signature |
| Cross-account lateral movement | NFW blocks all traffic not explicitly permitted per-user |

### 7.2 Fail-Closed Design

- **Default action: DROP** — if no PASS rule exists for a user's IP, all traffic is blocked
- **If Connect Handler fails:** User's VPN connects but they have no firewall rules → no access
- **If Rule Writer fails:** Messages stay in SQS, retried automatically → delayed access (not open access)
- **If Cleanup fails:** Stale rules remain → user retains access after disconnect (max 12 hours via TTL)

### 7.3 Audit Trail

| Event | Logged To | Retention |
|-------|-----------|-----------|
| VPN connection/disconnection | CloudWatch: /aws/clientvpn/logs | 90 days |
| Rule creation (who, what ports, which resources) | CloudWatch: /aws/lambda/connect-handler | 90 days |
| Rule removal (cleanup) | CloudWatch: /aws/lambda/cleanup | 90 days |
| Traffic allowed | CloudWatch: /aws/networkfirewall/flows | 30 days |
| Traffic blocked | CloudWatch: /aws/networkfirewall/alerts | 90 days |
| Session records | DynamoDB: ActiveSessions | 12 hours (TTL) |
| Historical sessions | DynamoDB: SessionHistory (optional) | 1 year |

---

## 8. Operational Procedures

### 8.1 Adding a New Group

1. Create group in IdP (IAM Identity Center)
2. Assign users to the group
3. Add entry to DynamoDB `GroupPermissions` table:
   ```json
   {
     "group_name": "NewTeam",
     "permissions": [
       {"destination": "10.101.1.25/32", "ports": [443, 8443], "protocol": "tcp", "description": "New App"}
     ]
   }
   ```
4. No infrastructure changes needed. Next time a user in this group connects, they get the correct rules.

### 8.2 Adding a New Resource/Account

1. Create VPC in new account
2. Share TGW via RAM, create TGW attachment
3. Add route in TGW-RT-Inspection for new VPC CIDR
4. Add Client VPN route for new VPC CIDR
5. Add Client VPN authorization rule for new VPC CIDR
6. Update `GroupPermissions` DynamoDB entries to include new resource IPs
7. Update static deny rules if new CIDR is outside 10.100.0.0/14

### 8.3 Revoking Access for a User

**Immediate revocation:**
1. Terminate user's VPN connection via Console or API:
   ```
   aws ec2 terminate-client-vpn-connections --client-vpn-endpoint-id cvpn-xxx --connection-id cvpn-connection-xxx
   ```
2. Cleanup Lambda will detect terminated session within 1-2 minutes and remove rules
3. For immediate rule removal: manually trigger Cleanup Lambda

**Permanent revocation:**
1. Remove user from IdP groups
2. Terminate active VPN connection (if any)
3. User cannot reconnect (SAML auth will fail or return no groups)

### 8.4 Emergency: Block All Access

1. Update the Static-DenyAll rule group to priority 0 (highest)
2. Or: disable the Dynamic-UserAccess rule group entirely
3. All traffic immediately blocked regardless of per-user rules

---

## 9. Cost Estimate (Monthly)

| Service | Usage | Estimated Cost |
|---------|-------|---------------|
| AWS Client VPN | 400 users × ~4 hrs/day avg × 22 days | ~$3,500 |
| Client VPN endpoint association | 2 AZs | ~$150 |
| Transit Gateway | 3-5 attachments + data processing | ~$200 |
| Network Firewall | 2 endpoints + data processing | ~$700 |
| ACM Private CA | 1 CA | ~$400 |
| Lambda | ~5000 invocations/month | ~$1 |
| DynamoDB | On-demand, low volume | ~$5 |
| CloudWatch Logs | ~50 GB/month | ~$25 |
| SQS | ~5000 messages/month | ~$1 |
| VPC Endpoints (SSM) | 3 endpoints | ~$30 |
| **Total** | | **~$5,000/month** |

Note: Client VPN is the largest cost driver. Actual cost depends on connection hours.

---

## 10. Alternatives Considered

| Alternative | Why Not Chosen |
|-------------|---------------|
| Multiple Client VPN endpoints (one per group) | Doesn't handle multi-group membership; 10 endpoints is operationally complex |
| Dynamic Security Groups | Cannot cross account boundaries; requires cross-account IAM for 10+ accounts |
| Static NFW rules with IP ranges | Cannot handle multi-group membership; requires deterministic IP assignment per group |
| AWS Verified Access | Doesn't support arbitrary TCP ports (SSH, PostgreSQL); HTTP/HTTPS only |
| Third-party VPN (Palo Alto, Zscaler) | Additional cost and complexity; doesn't integrate natively with TGW |
| VPC association model (SNAT) | Loses source IP; cannot identify users downstream |

---

## 11. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| NFW rule update takes >60s | Medium | User waits for access | Communicate expected delay; consider pre-warming |
| Cleanup Lambda fails repeatedly | Low | Stale rules accumulate | DLQ alerting; DynamoDB TTL as safety net; monthly reconciliation |
| NFW capacity exceeded | Very Low | New users can't get rules | Monitor capacity metric; alert at 80%; increase capacity |
| SQS message lost | Very Low | User has no access | DLQ; user can disconnect/reconnect to retry |
| IdP outage | Low | No new connections | Mutual cert auth still works (but no group info); fallback to broad access? |
| TGW shared attachment limit | Low | Can't add new accounts | Monitor; request limit increase proactively |

---

## 12. Future Enhancements

1. **Self-service portal** — Users can see their active permissions and connected resources
2. **Time-based access** — Rules auto-expire after N hours even if session is active (break-glass scenarios)
3. **Approval workflows** — Certain groups require manager approval before rules are applied (Step Functions)
4. **Anomaly detection** — Alert if a user accesses unusual ports or resources compared to their history
5. **Integration with AWS Config** — Track resource inventory automatically; update GroupPermissions when new EC2/RDS instances are created
6. **IPv6 support** — Extend to dual-stack when Client VPN supports IPv6 with TGW
7. **Multi-region** — Replicate architecture to other regions with Global Accelerator for VPN entry

---

## 13. Implementation Phases

| Phase | Scope | Duration |
|-------|-------|----------|
| Phase 1 | Core infrastructure: TGW, Inspection VPC, NFW, Client VPN (single account) | 2 weeks |
| Phase 2 | SAML integration, Connect Handler Lambda, Rule Writer Lambda | 2 weeks |
| Phase 3 | Cleanup Lambda, EventBridge, SQS serialization, DynamoDB tables | 1 week |
| Phase 4 | Multi-account: RAM sharing, additional VPC attachments, routes | 1 week |
| Phase 5 | Testing: 10-user pilot, validate all flows, load testing | 2 weeks |
| Phase 6 | Production rollout: all 400 users, monitoring, alerting | 2 weeks |

**Total estimated timeline: 10 weeks**

---

## 14. Appendix

### A. CIDR Allocation

| CIDR | Purpose | Account |
|------|---------|---------|
| 10.200.0.0/16 | Client VPN pool | Networking |
| 10.250.0.0/16 | Transit Gateway | Networking |
| 100.64.0.0/16 | Inspection VPC | Networking |
| 10.100.0.0/16 | Workload VPC A | Account A |
| 10.101.0.0/16 | Workload VPC B | Account B |
| 10.102.0.0/16 | Workload VPC C | Account C |
| 10.103.0.0/16 | (Reserved for future) | — |
| 10.104.0.0/16 | (Reserved for future) | — |

### B. IAM Permissions Summary

| Role | Permissions | Used By |
|------|-------------|---------|
| ConnectHandler-Role | DynamoDB (RW), SQS (SendMessage), Logs | Connect Handler Lambda |
| RuleWriter-Role | NFW (UpdateRuleGroup, DescribeRuleGroup), DynamoDB (RW), SQS (Receive/Delete), Logs | Rule Writer Lambda |
| Cleanup-Role | EC2 (DescribeClientVpnConnections), DynamoDB (RW), SQS (SendMessage), Logs | Cleanup Lambda |

### C. Monitoring & Alerting

| Metric | Threshold | Action |
|--------|-----------|--------|
| NFW rule count | >4000 (80% of 5000) | Alert: increase capacity |
| SQS DLQ messages | >0 | Alert: investigate failed rule updates |
| Cleanup Lambda errors | >3 consecutive | Alert: stale rules accumulating |
| NFW UpdateRuleGroup latency | >120 seconds | Alert: performance degradation |
| Active VPN connections | >120 (80% of 150) | Alert: approaching capacity |
| DynamoDB throttling | Any | Alert: increase capacity |
