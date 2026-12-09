# EC2 – SAA Level (Maarek SAA-C03, Section 6)

> Section 6 complete: Dec 9–10, 2026. Hands-on on my own account (ap-south-1).
> 📕 Detailed PDF with diagrams + 15 exam questions: [`guides/Section-06-EC2-SAA-Level.pdf`](guides/Section-06-EC2-SAA-Level.pdf)

---

## 1. Private vs Public IP

| | Public IP | Private IP |
|--|-----------|------------|
| Reachable from | Whole internet | Only inside its private network |
| Unique | Across the whole web | Inside one network (companies reuse the same ranges) |
| Internet access | Direct | Via NAT + internet gateway |

- Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (default VPC = `172.31.0.0/16`)
- SSH from home → use the **public IP** (laptop isn't in the VPC)

| Event | Private IP | Auto public IP | Elastic IP |
|-------|-----------|----------------|------------|
| Stop → start | same ✅ | **changes** ❌ | same ✅ |
| Terminate | released | released | stays in account (until released) |

## 2. Elastic IP

- **Static public IPv4** you own until you release it; one instance/ENI at a time
- Failover: remap the EIP to a healthy instance in seconds
- **5 per Region** by default
- 🔴 Avoid when possible → use a **DNS name** or a **Load Balancer** (no public IP on instances)
- Beyond the course: every public IPv4 costs ~$0.005/hour (since Feb 2024). **Release EIPs after labs.**

## 3. Placement Groups

```mermaid
flowchart LR
    Q{What matters most?} --> C["Cluster<br/>low latency, 1 AZ"]
    Q --> S["Spread<br/>isolated hardware, max 7/AZ"]
    Q --> P["Partition<br/>racks, 7 partitions/AZ, 100s of EC2"]
    Q --> T["Precision time<br/>PTP hardware clock"]
```

| | Cluster | Spread | Partition |
|--|---------|--------|-----------|
| Where | Same AZ, close together | Different hardware, can span AZs | Partitions on separate racks, can span AZs |
| Limit | — | **7 instances per AZ** per group | **7 partitions per AZ**, 100s of instances |
| Pro | Lowest latency, highest throughput | Lowest risk of simultaneous failure | Rack failure hits one partition only |
| Con | **AZ fails → all fail** | Small groups | App must be partition-aware |
| Use case | Big data job, HPC | Few critical instances | HDFS, HBase, Cassandra, Kafka |

- **Precision time** (new): direct access to a PTP hardware clock + enhanced Amazon Time Sync → distributed DBs, financial timestamps

## 4. ENI (Elastic Network Interface)

```mermaid
flowchart LR
    subgraph AZ["One AZ (ENI can't leave it)"]
        A["EC2 A<br/>eth0 primary"] --- E1["eth1 secondary ENI<br/>10.0.1.42 + EIP + SG"]
        B["EC2 B standby<br/>eth0 primary"]
    end
    E1 -. "A fails → move eth1" .-> B
```

- **Virtual network card** in a VPC: primary + secondary private IPv4s, 1 EIP per private IPv4, 1 public IPv4, 1+ Security Groups, a MAC address
- Create independently, attach/move on the fly → **failover**
- **Bound to one AZ**
- ENI = card holding the IPs · SG = firewall on that card
- Beyond the course: ENI count depends on instance type; Lambda/RDS/ELB/EKS create ENIs in your VPC; MAC-bound licenses survive instance replacement

## 5. Stop vs Hibernate vs Terminate

| | Stop | Hibernate | Terminate |
|--|------|-----------|-----------|
| RAM | Lost | **Saved to root EBS** | Lost |
| Root EBS | Kept | Kept (**encrypted**) | Deleted by default |
| Next start | Full boot, caches warm up | RAM restored, **fast** | — |

## 6. EC2 Hibernate

```mermaid
flowchart LR
    R["running<br/>RAM in use"] -- hibernate --> H["RAM → file on<br/>encrypted root EBS"]
    H -- start --> R2["running<br/>RAM restored, app continues"]
```

- Use cases: long-running processing, keep RAM state, slow-to-initialize services
- RAM **< 150 GB** · not bare metal · root = **EBS, encrypted**, big enough · On-Demand / Reserved / Spot
- Max **60 days** hibernated
- Beyond the course: must be **enabled at launch**; while hibernated pay EBS (+ EIP) only; `uptime` keeps counting

---

## 🟢 Hands-on done (Dec 9–10)
- Private vs public IP; public IP changed after stop/start; allocated → associated → released an Elastic IP
- Created cluster, spread and partition placement groups; launched an instance into one
- Created a secondary ENI, attached it, moved it to another instance
- Launched an instance with hibernation enabled (encrypted root), hibernated and started it
- Section 6 quiz done

## 🎯 Exam Traps
- Stop/start → new public IP; Elastic IP stays
- Elastic IP = static public IP, 5/Region; prefer DNS or Load Balancer
- Lowest latency/throughput → **Cluster** · isolate critical instances → **Spread (7/AZ)** · Hadoop/Cassandra/Kafka → **Partition**
- Cluster con: whole AZ fails together
- ENI = network card, bound to an AZ, movable for failover
- Keep RAM state / faster restart → **Hibernate** (encrypted EBS root, <150 GB RAM, ≤60 days)
