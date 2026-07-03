# Architecture Diagram

## Solution Overview

```mermaid
flowchart TB
    subgraph Users["Remote Users"]
        Dev["👨‍💻 Developer<br/>(OpenVPN Client)<br/>Assigned IP: 10.200.0.x"]
        DBA["👩‍💼 DBA<br/>(OpenVPN Client)<br/>Assigned IP: 10.200.1.x"]
    end

    subgraph AWS["AWS Region: ap-south-1 (Mumbai)"]
        subgraph CVPN["AWS Client VPN Endpoint"]
            direction LR
            EP["Client VPN Endpoint<br/>Client CIDR: 10.200.0.0/16<br/>Transport: UDP/443<br/>Auth: Mutual TLS + SAML<br/>Split Tunnel: Enabled"]
            Lambda_CH["🔧 Client Connect Handler<br/>(Lambda)<br/>Logs user/IP to DynamoDB"]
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
            NFW["🔥 AWS Network Firewall<br/>(Suricata - STRICT_ORDER)<br/><br/>PASS: Dev → :22, :80, :443<br/>PASS: DBA → :5432, :3306<br/>DROP: All other traffic"]
            FW_Sub["Firewall Subnets<br/>100.64.1.0/24 (AZ1)<br/>100.64.2.0/24 (AZ2)"]
        end

        subgraph WorkVPC["Workload VPC (10.100.0.0/16)"]
            direction TB
            TGW_Sub_W["TGW Subnets<br/>10.100.3.0/24 (AZ1)<br/>10.100.4.0/24 (AZ2)"]
            EC2["🖥️ EC2: Target Server<br/>IP: 10.100.1.100<br/>Services: SSH, HTTP,<br/>HTTPS, PostgreSQL"]
        end

        subgraph Support["Supporting Services"]
            direction LR
            PCA["🔐 ACM Private CA<br/>(Root CA)"]
            DDB["📊 DynamoDB<br/>UserIPMapping"]
            SM["🔑 Secrets Manager<br/>Client Certs & Keys"]
            CW["📋 CloudWatch<br/>VPN + NFW Logs"]
        end
    end

    Dev -->|"Mutual TLS"| EP
    DBA -->|"Mutual TLS"| EP
    EP --> Lambda_CH
    EP -->|"Source IPs Preserved<br/>(NO SNAT)"| TGW_Core
    TGW_Core -->|"All VPN traffic"| TGW_Sub_I
    TGW_Sub_I --> NFW
    NFW --> FW_Sub
    FW_Sub -->|"Allowed traffic only"| TGW_Core
    TGW_Core -->|"Inspected traffic"| TGW_Sub_W
    TGW_Sub_W --> EC2

    Lambda_CH -.->|"Logs sessions"| DDB
    NFW -.->|"Alert & Flow logs"| CW

    style NFW fill:#ff6b6b,color:#fff
    style EP fill:#4ecdc4,color:#fff
    style EC2 fill:#45b7d1,color:#fff
    style TGW_Core fill:#96ceb4,color:#fff
```

## Traffic Flow — Allowed (Developer → SSH)

```mermaid
sequenceDiagram
    participant Dev as Developer<br/>(10.200.0.5)
    participant CVPN as Client VPN<br/>Endpoint
    participant TGW as Transit<br/>Gateway
    participant NFW as Network<br/>Firewall
    participant EC2 as Target Server<br/>(10.100.1.100)

    Dev->>CVPN: TCP SYN → 10.100.1.100:22
    Note over CVPN: Source IP preserved<br/>(NO SNAT)
    CVPN->>TGW: Forward (src: 10.200.0.5)
    Note over TGW: TGW-RT-ClientVPN:<br/>0.0.0.0/0 → Inspection VPC
    TGW->>NFW: Route to firewall endpoint
    Note over NFW: Suricata Rule Evaluation:<br/>SID 1001: PASS tcp 10.200.0.0/24<br/>any → 10.100.1.100:22<br/>✅ MATCH — PASS
    NFW->>TGW: Forwarded (allowed)
    Note over TGW: TGW-RT-Inspection:<br/>10.100.0.0/16 → Workload VPC
    TGW->>EC2: Deliver packet
    Note over EC2: SSH connection<br/>established ✅
    EC2-->>Dev: Response (via same path, stateful)
```

## Traffic Flow — Blocked (DBA → SSH)

```mermaid
sequenceDiagram
    participant DBA as DBA User<br/>(10.200.1.3)
    participant CVPN as Client VPN<br/>Endpoint
    participant TGW as Transit<br/>Gateway
    participant NFW as Network<br/>Firewall

    DBA->>CVPN: TCP SYN → 10.100.1.100:22
    CVPN->>TGW: Forward (src: 10.200.1.3)
    TGW->>NFW: Route to firewall endpoint
    Note over NFW: Suricata Rule Evaluation:<br/>SID 1001: src 10.200.0.0/24? ❌ NO<br/>SID 2001: dst port 5432? ❌ NO<br/>SID 9001: DROP tcp any → any<br/>❌ DROPPED
    NFW--xDBA: Connection times out
    Note over NFW: Alert logged to<br/>CloudWatch
```

## Network Topology (CIDR Allocation)

```mermaid
graph LR
    subgraph ClientVPN["Client VPN Pool<br/>10.200.0.0/16"]
        DevPool["Developers<br/>10.200.0.0/24"]
        DBAPool["DBAdmins<br/>10.200.1.0/24"]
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

## Access Control Matrix

| Source (User Group) | SSH (22) | HTTP (80) | HTTPS (443) | PostgreSQL (5432) | MySQL (3306) | RDP (3389) | Other |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Developers** (10.200.0.0/24) | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **DBAdmins** (10.200.1.0/24) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| **Any other** (10.200.x.x) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

## PKI Certificate Chain

```mermaid
graph TD
    RootCA["🔐 ACM Private CA (Root)<br/>CN: POC-ClientVPN-RootCA<br/>Validity: 10 years"]
    ServerCert["📄 Server Certificate<br/>CN: server.poc-clientvpn.internal<br/>Used by: Client VPN Endpoint"]
    ClientCert["📄 Client Certificate<br/>CN: client.poc-clientvpn.internal<br/>Used by: VPN Clients"]

    RootCA -->|"Issues"| ServerCert
    RootCA -->|"Issues"| ClientCert

    ServerCert -.->|"Stored in"| ACM["ACM"]
    ClientCert -.->|"Stored in"| SM["Secrets Manager"]
```

## Dynamic Rule Provisioning (Production Design)

```mermaid
sequenceDiagram
    participant User as VPN User
    participant CVPN as Client VPN
    participant CH as Connect Handler<br/>(Lambda)
    participant DDB as DynamoDB
    participant SQS as SQS Queue
    participant RW as Rule Writer<br/>(Lambda, concurrency=1)
    participant NFW as Network Firewall

    User->>CVPN: Connect (SAML + Cert)
    CVPN->>CH: Invoke (groups, IP, connection_id)
    CH->>DDB: Lookup GroupPermissions
    DDB-->>CH: Return permissions for groups
    CH->>DDB: Store ActiveSession
    CH->>SQS: Send ADD message
    CH-->>CVPN: {allow: true}
    CVPN-->>User: Connected ✅

    SQS->>RW: Process message
    RW->>NFW: DescribeRuleGroup (get current rules)
    NFW-->>RW: Current Suricata rules
    RW->>DDB: Get next SID (atomic increment)
    RW->>NFW: UpdateRuleGroup (add PASS rules)
    Note over NFW: Rules propagate<br/>(15-60 seconds)

    Note over User: Access available ~60s after connect
```
