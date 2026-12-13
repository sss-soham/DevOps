# EC2 Instance Storage (Maarek SAA-C03, Section 7)

> Section 7 complete: Dec 10–11, 2026. Hands-on on my own account (ap-south-1), all resources cleaned up.
> 📕 Detailed PDF with diagrams + 15 exam questions: [`guides/Section-07-EC2-Instance-Storage.pdf`](guides/Section-07-EC2-Instance-Storage.pdf)

---

## 1. EBS (Elastic Block Store)

**Network drive** ("network USB stick") attached to an instance.

- Persists after instance termination
- **One instance at a time** (except Multi-Attach)
- **Locked to one AZ** → move via snapshot
- Provision size (GiB) + IOPS; billed for all of it; can grow later

```mermaid
flowchart LR
    subgraph A["AZ ap-south-1a"]
        E1["EC2 A"] --- V1["EBS 10 GiB"]
    end
    subgraph B["AZ ap-south-1b"]
        E2["EC2 B"] --- V2["EBS restored"]
    end
    V1 -- "1. snapshot" --> S[("EBS Snapshot<br/>regional")]
    S -- "2. restore in 1b" --> V2
```

**Delete on Termination:** root volume **ON** (deleted) · extra volumes **OFF** (kept). Turn off for root to keep its data.

> Beyond the course: Elastic Volumes = grow size / change type / IOPS live (never shrink), then extend the file system (`growpart` + `xfs_growfs`/`resize2fs`). New volumes need `mkfs` + mount (+ `/etc/fstab`).

## 2. EBS Snapshots

- Point-in-time backup; detach recommended, not required
- Copy across **AZs or Regions**
- **Snapshot Archive:** 75% cheaper, restore 24–72 h
- **Recycle Bin:** keep deleted snapshots 1 day – 1 year (undo accidents)
- **Fast Snapshot Restore (FSR):** no first-read latency, $$$

> Beyond the course: snapshots are **incremental** (only changed blocks), stored in AWS-managed S3. Automate with Data Lifecycle Manager / AWS Backup. Archive has a 90-day minimum.

## 3. AMI (Amazon Machine Image)

```mermaid
flowchart LR
    A["1. Launch + customize"] --> B["2. Stop"] --> C["3. Create AMI<br/>(+ EBS snapshots)"] --> D["4. Launch from AMI<br/>any AZ · copy to other Regions"]
```

- Template with OS + software pre-installed → faster boot
- **Region-specific** (copy to use elsewhere)
- Sources: public (AWS), your own, Marketplace

> Beyond the course: deregistering an AMI does **not** delete its snapshots (still billed). EC2 Image Builder automates golden images.

## 4. EC2 Instance Store

- **Local physical disk** → highest IOPS
- **Ephemeral:** lost on stop / hibernate / terminate / hardware failure (survives reboot)
- Use: buffer, cache, scratch, temp data · backups are your job

## 5. EBS Volume Types

| Type | Kind | Key facts | Use |
|------|------|-----------|-----|
| **gp3** | SSD | 3,000 IOPS + 125 MiB/s baseline; IOPS/throughput set **independently**; 1 GiB–64 TiB | Default, most workloads |
| **gp2** | SSD | 3 IOPS/GiB (max 16,000), small volumes burst to 3,000; **IOPS tied to size** | Older general purpose |
| **io1** | SSD | up to 64,000 IOPS (Nitro), 50:1 IOPS:GiB | Databases, sustained IOPS |
| **io2 Block Express** | SSD | up to 256,000 IOPS, sub-ms latency, 4 GiB–64 TiB, Multi-Attach | Critical DBs, > 80k IOPS |
| **st1** | HDD | 500 MiB/s, 500 IOPS, not bootable | Big data, warehouses, logs |
| **sc1** | HDD | 250 MiB/s, 250 IOPS, not bootable | Infrequent access, lowest cost |

- 🔴 Boot volume = **gp2/gp3 or io1/io2 only**
- Beyond the course: gp3 ~20% cheaper than gp2, console default; switch gp2 → gp3 live

## 6. EBS Multi-Attach

- **io1/io2 only**, **same AZ**, up to **16** instances, all read + write
- Needs a **cluster-aware file system** (not ext4/XFS); app handles concurrent writes

## 7. EBS Encryption

- Encrypted volume → data at rest, data in flight (instance ↔ volume), snapshots, volumes from those snapshots: all encrypted
- KMS keys (AES-256), transparent, minimal latency

```mermaid
flowchart LR
    U["Unencrypted volume"] --> S1["Snapshot"] --> S2["Copy snapshot<br/>+ encrypt (KMS)"] --> V["New encrypted volume"] --> I["Attach to instance"]
```

> Beyond the course: "encryption by default" = per-Region account setting. Encryption can't be removed. Hibernate needs an encrypted root.

## 8. Amazon EFS (Elastic File System)

```mermaid
flowchart TB
    subgraph R["Region"]
        A1["EC2s in AZ 1a"] --> M1["mount target 1a"]
        A2["EC2s in AZ 1b"] --> M2["mount target 1b"]
        A3["EC2s in AZ 1c"] --> M3["mount target 1c"]
        M1 & M2 & M3 --> EFS[("EFS file system<br/>shared NFS")]
    end
```

- Managed **NFS** (v4.1), mounted by **many instances across AZs**
- **Linux only** (POSIX), access via **Security Group** (NFS port 2049)
- Auto-scales, pay per use, ~3× gp2 price, KMS encryption at rest
- Use: CMS, web serving, shared data, **WordPress**
- **Performance mode** (at creation): General Purpose (default, low latency) · Max I/O (parallel, big data)
- **Throughput mode:** Bursting (grows with size) · Provisioned (fixed) · **Elastic** (auto, unpredictable workloads)
- **Storage tiers** + lifecycle policy: Standard → Infrequent Access → Archive
- **Standard** = Multi-AZ (prod) · **One Zone** = 1 AZ (dev), One Zone-IA = 90%+ savings

## 9. EBS vs EFS vs Instance Store

| | EBS | EFS | Instance Store |
|--|-----|-----|----------------|
| Type | Network block disk | Network file system | Local physical disk |
| Attach | 1 instance (Multi-Attach io1/io2) | 100s of instances | 1 instance |
| Scope | 1 AZ | Multi-AZ | The host |
| Persistence | Yes (root deleted by default) | Yes | **No** (stop/terminate) |
| OS | Linux + Windows | Linux only | Any |
| Best for | Boot, databases, most apps | Shared files | Cache, scratch, temp |

---

## 🟢 Hands-on done (Dec 10–11)
- EBS: created + attached a volume, AZ restriction, Delete on Termination
- Snapshots: create, copy, Archive, Recycle Bin, restore a volume
- AMI: custom AMI from a configured instance → launched from it
- Instance store, volume types, Multi-Attach: explored in the console
- Encryption: encrypted volume + snapshot → encrypted copy → new volume
- EFS: created, mounted on instances in different AZs, shared files
- Cleanup: EBS, snapshots, AMIs, EFS deleted · Section 7 quiz done

## 🎯 Exam Traps
- EBS = 1 AZ; move via snapshot
- Root volume deleted on terminate by default
- Archive = cheap, slow restore · Recycle Bin = undo deletes · FSR = no first-read latency
- AMI = pre-configured, Region-specific
- Instance Store = fastest but ephemeral
- Increase IOPS without size → gp3 / io1/io2 · > 80k IOPS → io2 Block Express
- st1/sc1 can't boot · lowest cost cold → sc1 · throughput logs/big data → st1
- Multi-Attach = io1/io2, same AZ, ≤ 16
- Encrypt existing volume = snapshot → encrypted copy → new volume
- Shared Linux files across AZs = EFS · Windows shared files ≠ EFS (FSx)
- EFS cold files → lifecycle to IA / Archive
