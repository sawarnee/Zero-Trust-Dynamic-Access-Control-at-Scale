# Architecture Diagram

## Solution Overview

```mermaid
flowchart TB
    subgraph Users["Remote Users"]
        Dev["👨‍💻 Developer<br/>(AWS VPN Client)<br/>SAML Group: Developers"]
        DBA["👩‍💼 DBA<br/>(AWS VPN Client)<br/>SAML Group: DBAdmins"]
        DevOps["🛠️ DevOps<br/>(AWS VPN Client)<br/>SAML Groups: Developers + DBAdmins"]
    end

    subgraph IdP["Corporate Identity Provider"]
        SSO["AWS IAM Identity Center<br/>(SAML 2.0)<br/><br/>Groups: Developers, DBAdmins,<br/>NetworkAdmins, Auditors"]
    end

    subgraph AWS["AWS Region: ap-south-1 (Mumbai)"]
        subgraph CVPN["AWS Client VPN Endpoint"]
            direction LR
            EP["Client VPN Endpoint<br/>Client CIDR: 10.200.0.0/16<br/>Transport: UDP/443<br/>Auth: SAML + Mutual TLS<br/>Split Tunnel: Enabled"]
            Lambda_CH["🔧 Connect Handler Lambda<br/>• Receives SAML groups + dynamic IP<br/>• Looks up GroupPermissions<br/>• Queues rule creation via SQS"]
        end

        subgraph TGW["AWS Transit Gateway"]
            direction LR
            TGW_Core["Transit Gateway<br/>CIDR: 10.250.0.0/16"]
            RT_CVPN["TGW-RT-ClientVPN<br/>0.0.0.0/0 → Inspection VPC"]
            RT_Insp["TGW-RT-Inspection<br/>10.100.0.0/16 → Workload VPC<br/>10.200.0.0/16 → Client VPN"]
            RT_WL["TGW-RT-Workload<br/>10.200.0.0/16 → Inspection VPC"]
        end

        subgraph InspVPC["Inspection VPC (100.64.0.0/16)"]
            direction TB
            TGW_Sub_I["TGW Subnets<br/>100.64.3.0/24 (AZ1)<br/>100.64.4.0/24 (AZ2)"]
            NFW["🔥 AWS Network Firewall<br/>(Suricata - STRICT_ORDER)<br/><br/>Dynamic per-user PASS rules<br/>(created at connect time)<br/>Default: DROP all"]
            FW_Sub["Firewall Subnets<br/>100.64.1.0/24 (AZ1)<br/>100.64.2.0/24 (AZ2)"]
        end

        subgraph WorkVPC["Workload VPC (10.100.0.0/16)"]
            direction TB
            TGW_Sub_W["TGW Subnets<br/>10.100.3.0/24 (AZ1)<br/>10.100.4.0/24 (AZ2)"]
            EC2["🖥️ EC2: Target Server<br/>Workload Subnet: 10.100.1.0/24<br/>Services: SSH, HTTP,<br/>HTTPS, PostgreSQL, MySQL"]
        end

        subgraph RuleEngine["Dynamic Rule Engine"]
            direction LR
            SQS["📨 SQS Queue<br/>(Serialized updates)"]
            RW["⚙️ Rule Writer Lambda<br/>(Concurrency: 1)<br/>Creates per-user Suricata rules"]
            Cleanup["🧹 Cleanup Lambda<br/>(Every 1 min)<br/>Removes rules on disconnect"]
        end

        subgraph Support["Supporting Services"]
            direction LR
            PCA["🔐 ACM Private CA"]
            DDB["📊 DynamoDB<br/>• GroupPermissions<br/>• ActiveSessions<br/>• SIDCounter"]
            CW["📋 CloudWatch<br/>VPN + NFW Logs"]
        end
    end

    Dev -->|"SAML Login"| SSO
    DBA -->|"SAML Login"| SSO
    DevOps -->|"SAML Login"| SSO
    SSO -->|"SAML Assertion<br/>(groups + identity)"| EP
    EP -->|"Dynamic IP assigned<br/>from 10.200.0.0/16"| Lambda_CH
    Lambda_CH -.->|"Queue ADD"| SQS
    SQS -.->|"Process"| RW
    RW -.->|"UpdateRuleGroup<br/>(per-user PASS rules)"| NFW
    Lambda_CH -.->|"Store session<br/>+ lookup permissions"| DDB
    Cleanup -.->|"Queue REMOVE<br/>(disconnected users)"| SQS

    EP -->|"Source IPs Preserved<br/>(NO SNAT)"| TGW_Core
    TGW_Core -->|"All VPN traffic"| TGW_Sub_I
    TGW_Sub_I --> NFW
    NFW --> FW_Sub
    FW_Sub -->|"Allowed traffic only"| TGW_Core
    TGW_Core -->|"Inspected traffic"| TGW_Sub_W
    TGW_Sub_W --> EC2

    NFW -.->|"Alert & Flow logs"| CW

    style NFW fill:#ff6b6b,color:#fff
    style EP fill:#4ecdc4,color:#fff
    style EC2 fill:#45b7d1,color:#fff
    style TGW_Core fill:#96ceb4,color:#fff
    style SSO fill:#f9ca24,color:#333
    style RW fill:#6c5ce7,color:#fff
```

## Traffic Flow — Allowed (Developer → SSH)

```mermaid
sequenceDiagram
    participant Dev as Developer<br/>(dynamically assigned<br/>10.200.0.42)
    participant CVPN as Client VPN<br/>Endpoint
    participant TGW as Transit<br/>Gateway
    participant NFW as Network<br/>Firewall
    participant EC2 as Target Server<br/>(10.100.1.x)

    Note over Dev,CVPN: User already connected via SAML.<br/>Per-user rules provisioned by Rule Writer.

    Dev->>CVPN: TCP SYN → 10.100.1.x:22
    Note over CVPN: Source IP preserved<br/>(NO SNAT)
    CVPN->>TGW: Forward (src: 10.200.0.42)
    Note over TGW: TGW-RT-ClientVPN:<br/>0.0.0.0/0 → Inspection VPC
    TGW->>NFW: Route to firewall endpoint
    Note over NFW: Suricata Rule Evaluation:<br/>PASS tcp 10.200.0.42/32 any<br/>→ 10.100.1.0/24 22<br/>(created at connect time)<br/>✅ MATCH — PASS
    NFW->>TGW: Forwarded (allowed)
    Note over TGW: TGW-RT-Inspection:<br/>10.100.0.0/16 → Workload VPC
    TGW->>EC2: Deliver packet
    Note over EC2: SSH connection<br/>established ✅
    EC2-->>Dev: Response (via same path, stateful)
```

## Traffic Flow — Blocked (DBA → SSH)

```mermaid
sequenceDiagram
    participant DBA as DBA User<br/>(dynamically assigned<br/>10.200.0.87)
    participant CVPN as Client VPN<br/>Endpoint
    participant TGW as Transit<br/>Gateway
    participant NFW as Network<br/>Firewall

    Note over DBA,CVPN: User connected via SAML (group: DBAdmins).<br/>Rules provisioned for ports 5432, 3306 only.

    DBA->>CVPN: TCP SYN → 10.100.1.x:22
    CVPN->>TGW: Forward (src: 10.200.0.87)
    TGW->>NFW: Route to firewall endpoint
    Note over NFW: Suricata Rule Evaluation:<br/>No PASS rule for 10.200.0.87<br/>→ 10.100.1.x:22<br/>(only :5432, :3306 rules exist<br/>for this user)<br/>Default: DROP tcp any → any<br/>❌ DROPPED
    NFW--xDBA: Connection times out
    Note over NFW: Alert logged to<br/>CloudWatch
```

## Connection Lifecycle

```mermaid
sequenceDiagram
    participant User as VPN User
    participant Browser as Browser
    participant IdP as IAM Identity<br/>Center
    participant CVPN as Client VPN
    participant CH as Connect Handler<br/>(Lambda)
    participant DDB as DynamoDB
    participant SQS as SQS Queue
    participant RW as Rule Writer<br/>(Lambda, concurrency=1)
    participant NFW as Network Firewall

    User->>CVPN: Initiate connection (Mutual TLS)
    CVPN->>Browser: Open SAML login page
    Browser->>IdP: User authenticates
    IdP-->>CVPN: SAML assertion (groups, username)
    Note over CVPN: Assigns dynamic IP<br/>from 10.200.0.0/16 pool<br/>(e.g., 10.200.0.42)

    CVPN->>CH: Invoke (groups, IP, connection_id)
    CH->>DDB: Lookup GroupPermissions for each group
    DDB-->>CH: Return permissions (destinations + ports)
    CH->>DDB: Store ActiveSession (IP, groups, permissions)
    CH->>SQS: Send ADD message (IP + permissions)
    CH-->>CVPN: {allow: true}
    CVPN-->>User: Connected ✅

    SQS->>RW: Process ADD message
    RW->>NFW: DescribeRuleGroup (get current rules)
    NFW-->>RW: Current Suricata rules
    RW->>DDB: Get next SIDs (atomic increment)
    RW->>NFW: UpdateRuleGroup (add per-user PASS rules)
    RW->>DDB: Store rule SIDs in ActiveSession
    Note over NFW: Rules propagate (15-60s)
    Note over User: Access available ~60s after connect

    Note over User,NFW: ... User works ...

    User->>CVPN: Disconnect
    Note over CVPN: Session terminated

    Note over RW: Cleanup Lambda (every 1 min)<br/>detects disconnected session
    RW->>SQS: Send REMOVE message
    SQS->>RW: Process REMOVE message
    RW->>DDB: Get SIDs for session
    RW->>NFW: UpdateRuleGroup (remove user's rules)
    RW->>DDB: Delete ActiveSession
    Note over NFW: User's rules removed ✅
```

## Network Topology (CIDR Allocation)

```mermaid
graph LR
    subgraph ClientVPN["Client VPN Pool<br/>10.200.0.0/16<br/>(Dynamic assignment — no fixed subnets per group)"]
        Pool["All users get IPs from<br/>the shared 10.200.0.0/16 pool.<br/>Group identity comes from SAML,<br/>not from IP range."]
    end

    subgraph TGWBlock["Transit Gateway<br/>10.250.0.0/16"]
        TGW_CIDR["TGW Internal"]
    end

    subgraph Inspection["Inspection VPC<br/>100.64.0.0/16"]
        FW1["Firewall AZ1<br/>100.64.1.0/24"]
        FW2["Firewall AZ2<br/>100.64.2.0/24"]
        TGWI1["TGW Sub AZ1<br/>100.64.3.0/24"]
        TGWI2["TGW Sub AZ2<br/>100.64.4.0/24"]
    end

    subgraph Workload["Workload VPC<br/>10.100.0.0/16"]
        WL1["Workload AZ1<br/>10.100.1.0/24"]
        WL2["Workload AZ2<br/>10.100.2.0/24"]
        TGWW1["TGW Sub AZ1<br/>10.100.3.0/24"]
        TGWW2["TGW Sub AZ2<br/>10.100.4.0/24"]
    end

    ClientVPN ---|"TGW Attachment"| TGWBlock
    TGWBlock ---|"VPC Attachment<br/>(Appliance Mode ON)"| Inspection
    TGWBlock ---|"VPC Attachment"| Workload
```

## How Access Control Works

Unlike traditional approaches where specific IP ranges map to specific groups, this solution uses **identity-driven dynamic rules**:

1. **User connects** → gets a random IP from `10.200.0.0/16` (e.g., `10.200.0.42`)
2. **SAML assertion** tells the system the user belongs to `[Developers]`
3. **Connect Handler** looks up `Developers` group permissions in DynamoDB → `{destination: 10.100.1.0/24, ports: [22, 80, 443]}`
4. **Rule Writer** creates Suricata rules specific to that user's IP:
   ```
   pass tcp 10.200.0.42/32 any -> 10.100.1.0/24 22  (msg:"dev-user->:ssh"; sid:10001; rev:1;)
   pass tcp 10.200.0.42/32 any -> 10.100.1.0/24 80  (msg:"dev-user->:http"; sid:10002; rev:1;)
   pass tcp 10.200.0.42/32 any -> 10.100.1.0/24 443 (msg:"dev-user->:https"; sid:10003; rev:1;)
   ```
5. **Default action** is DROP — any traffic without a matching per-user PASS rule is blocked
6. **On disconnect** — the user's rules are automatically removed

### Access Control Matrix (by SAML Group)

| SAML Group | SSH (22) | HTTP (80) | HTTPS (443) | PostgreSQL (5432) | MySQL (3306) | RDP (3389) | Other |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Developers** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **DBAdmins** | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| **NetworkAdmins** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | SNMP ✅ |
| **Auditors** | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Developers + DBAdmins** (multi-group) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **No matching rules** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

> Users in multiple groups receive the **union** of all group permissions.

## PKI Certificate Chain

```mermaid
graph TD
    RootCA["🔐 ACM Private CA (Root)<br/>CN: DynamicAccess-RootCA<br/>Validity: 10 years"]
    ServerCert["📄 Server Certificate<br/>CN: server.dynaccess.internal<br/>Used by: Client VPN Endpoint<br/>(TLS termination)"]
    ClientCert["📄 Client Certificate<br/>CN: client.dynaccess.internal<br/>Used by: VPN Clients<br/>(mutual authentication)"]

    RootCA -->|"Issues"| ServerCert
    RootCA -->|"Issues"| ClientCert

    ServerCert -.->|"Stored in"| ACM["ACM"]
    ClientCert -.->|"Stored in"| SM["Secrets Manager"]
```

> Mutual TLS provides transport-level authentication. SAML provides identity and group membership. Both are required for connection.
