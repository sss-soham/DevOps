# AWS Basics + IAM (Maarek SAA-C03, Sections 3–4)

> Covered: Dec 3–4, 2026. Hands-on done on my own account (ap-south-1).

---

## 1. AWS Global Infrastructure (Section 3)

| Term | What it is | Example |
|------|-----------|---------|
| **Region** | A cluster of data centers in one geographic area | `ap-south-1` (Mumbai), `us-east-1` (N. Virginia) |
| **Availability Zone (AZ)** | One or more separate data centers inside a region, own power + networking, connected with low-latency links | `ap-south-1a`, `ap-south-1b`, `ap-south-1c` |
| **Edge Location / PoP** | Small sites close to users, used by CloudFront for caching | 400+ worldwide |

- Most regions have **3 AZs** (min 3, max 6).
- AZs are isolated from each other → one AZ failing doesn't take down the others. This is why we spread apps across AZs (high availability).
- Most services are **region-scoped**: an EC2 in Mumbai is not visible when the console is set to Virginia.
- Some services are **global**: IAM, Route 53, CloudFront, WAF.

### How to choose a region
1. **Compliance**: data must stay in a country (legal rules)
2. **Latency**: close to your users
3. **Service availability**: not every service exists in every region
4. **Pricing**: varies by region

> Exam trap: "Data must never leave country X" → pick the region in country X. Compliance beats everything.

---

## 2. Root vs IAM User

| | Root user | IAM user |
|--|-----------|----------|
| Created | Automatically, with the account (email login) | By you, inside IAM |
| Permissions | Everything, **cannot be restricted** | Only what policies allow |
| If hacked | Attacker owns the account. No higher account to fix it | Root/admin disables user or deletes keys in 1 minute |
| Use for | Rare account tasks only: change account email/password, payment, support plan, close account | All daily work |

**Root best practices (exam favorite):**
- Enable **MFA** on root
- **Never create access keys** for root
- Use root only for tasks that require it
- Create an IAM admin user for daily work

My setup: root = MFA on, locked away. Daily login = `soham-admin`.

---

## 3. IAM: Users, Groups, Policies

**IAM = Identity and Access Management. Global service.**

- **User** = one person or one application. Has its own credentials.
- **Group** = collection of users. **Groups contain only users, not other groups** (no nesting).
- A user can belong to **multiple groups**, or to none (possible, not recommended).
- **Policy** = JSON document defining permissions. Attached to users, groups or roles.

**Best practice: attach policies to groups, then add users to groups.** Changing permissions for 10 developers = edit one group, not 10 users.

### Least privilege principle
Give only the permissions needed for the job. Nothing extra.
Example: a user who only reads S3 gets `AmazonS3ReadOnlyAccess`, not `AdministratorAccess`.

### Policy types
| Type | What | Use |
|------|------|-----|
| **AWS managed** | Pre-made by AWS (e.g. `AdministratorAccess`, `AmazonS3ReadOnlyAccess`) | Quick start |
| **Customer managed** | Your own JSON, reusable across users/groups | Real-world, fine-grained |
| **Inline** | Written directly into one user/group/role, not reusable | Avoid, hard to manage |

### Permission inheritance
User permissions = everything from **all their groups** + anything attached directly to them.

### Policy JSON structure
```json
{
  "Version": "2012-10-17",
  "Id": "S3-Account-Permissions",
  "Statement": [
    {
      "Sid": "1",
      "Effect": "Allow",
      "Principal": { "AWS": ["arn:aws:iam::123456789012:root"] },
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": ["arn:aws:s3:::mybucket/*"],
      "Condition": {}
    }
  ]
}
```

| Field | Meaning | Required? |
|-------|---------|-----------|
| `Version` | Policy language version, always `"2012-10-17"` | Yes |
| `Id` | Name for the policy | Optional |
| `Statement` | List of rules | Yes |
| `Sid` | Statement ID | Optional |
| `Effect` | `Allow` or `Deny` | Yes |
| `Principal` | Who it applies to (account/user/role). Used in resource policies like S3 bucket policies | Depends |
| `Action` | API calls allowed/denied, e.g. `ec2:StartInstances`, `s3:*` | Yes |
| `Resource` | Which resources (ARNs), `*` = all | Yes |
| `Condition` | When it applies (IP range, MFA present, time…) | Optional |

**Evaluation rule: explicit `Deny` always wins over `Allow`.** No Allow anywhere = denied by default.

### Hands-on done
- Created group `admins` → attached `AdministratorAccess`
- Created user `soham-admin` → added to `admins`
- Policies hands-on (Maarek lecture): changed group/policy attachments and checked what the user could and couldn't do
- Explored policy JSON in the visual editor + JSON tab

---

## 4. Protecting Users: Password Policy + MFA

### Password policy (IAM → Account settings)
- Minimum length, require uppercase/lowercase/numbers/symbols
- Allow users to change their own password
- Password expiry (e.g. 90 days), prevent reuse of old passwords

### MFA = Multi-Factor Authentication
**Password (something you know) + device code (something you have).**
If the password is stolen, the attacker still can't log in without the device.

| MFA device | Notes |
|-----------|-------|
| **Virtual MFA** | Authenticator app (Google Authenticator, Microsoft Authenticator, Authy). Multiple tokens on one phone |
| **U2F / FIDO security key** | Physical key (e.g. YubiKey). One key, many users |
| **Hardware key fob** | Gemalto device |
| **Hardware key fob for GovCloud** | SurePassID (US GovCloud only) |

### Hands-on done
- MFA on **root** (authenticator app)
- MFA on **soham-admin**
- Password policy: <!-- tick if done: [ ] set -->

---

## 5. How to Access AWS: 3 Ways

| Method | Protected by | Use |
|--------|-------------|-----|
| **Management Console** (website) | Password + MFA | Clicking around, learning |
| **CLI** (terminal) | **Access keys** | Scripts, automation |
| **SDK** (code: Python boto3, JS, Java…) | **Access keys** | Apps calling AWS from code |

### Access keys
- **Access Key ID** ≈ username, **Secret Access Key** ≈ password
- Generated in IAM → user → Security credentials. **Secret shown only once.**
- Max **2 active keys per user** → allows rotation (make new → switch → delete old)
- Keys don't expire on their own. Rotate ~every 90 days, or **immediately if leaked**
- **Never share, never commit to git, never create for root**

> Exam trap: "App on EC2 needs to access S3. Best practice?" → **IAM Role attached to the EC2 instance.** NOT access keys stored on the server.

---

## 6. AWS CLI Setup (done Dec 4)

- Installed **AWS CLI v2** on Windows (`AWSCLIV2.msi`)
- `aws --version` → confirms install
- `aws configure`:
  ```
  AWS Access Key ID:     <soham-admin key>
  AWS Secret Access Key: <secret>
  Default region name:   ap-south-1
  Default output format: json
  ```
- Stored in `~/.aws/credentials` (keys) and `~/.aws/config` (region, output). Outside the repo; `.aws/` is in `.gitignore`.
- `aws configure list` → shows what's set (keys masked)
- `aws sts get-caller-identity` → confirms **who** the CLI is acting as (should be `user/soham-admin`)
- Said **no** to the "configure AWS MCP server for AI agents" prompt: don't give AI tools admin keys while learning

---

## 7. Cost Management Tools (seen while setting up budgets)

| Tool | What it does |
|------|-------------|
| **AWS Budgets** | Alert when spend crosses a limit **I set**. My setup: zero-spend ($0.01) + $5/month excluding credits, alert at 80% |
| **Cost Explorer** | Graphs and reports of past/current spend, forecasts |
| **Cost Anomaly Detection** | ML spots **unusual** spend automatically, no limit set by me. Auto-enabled, free. Default alert: anomaly > $100 and > 40% of expected |

> Exam trap: "Alert when spending crosses $X" → **Budgets**. "Detect unusual spending patterns automatically" → **Cost Anomaly Detection**.

---

## 🎯 Exam Traps Summary

- Root user → MFA, no access keys, rarely used
- Groups contain users only, no nested groups
- Attach policies to groups, follow least privilege
- Explicit **Deny** beats Allow
- IAM is **global**; most other services are **regional**
- EC2 needs AWS access → **IAM Role**, never stored keys
- All users' credential status → **Credentials Report** | unused permissions of one user → **Access Advisor**
- IAM security = **your** responsibility in the Shared Responsibility Model
- Fixed spend alert → Budgets | unusual spend → Cost Anomaly Detection
- Region choice: compliance > latency > service availability > pricing

---

## 8. IAM Roles (Dec 5)

**Problem:** an AWS service (EC2, Lambda) needs permissions. It can't type a password, and storing access keys on it is risky (stolen if hacked, never expire).
**Solution:** an **IAM role** = a set of permissions with no permanent owner, which a trusted entity temporarily "assumes".

Analogy: a hotel key card at the front desk. Whoever is allowed picks it up, uses it, and it expires.

| | IAM User | IAM Role |
|--|---------|---------|
| For | People | AWS services, other accounts, temporary access |
| Credentials | Permanent (password, access keys) | **Temporary, auto-rotated** |
| Login | Console + CLI | No login, it's **assumed** |

A role has 2 parts:
- **Trust policy**: WHO can assume it (e.g. EC2 service)
- **Permission policy**: WHAT it can do (e.g. IAMReadOnlyAccess)

Common roles: EC2 instance role, Lambda execution role, CloudFormation role, GitHub Actions role via OIDC (CI/CD without stored keys).

**Hands-on:** created `DemoRoleForEC2` → trusted entity **EC2** → `IAMReadOnlyAccess`. Will attach to EC2 in Section 5 and run `aws iam list-users` inside it with no `aws configure`.

---

## 9. IAM Security Tools (Dec 5)

| Tool | Level | Shows |
|------|-------|-------|
| **IAM Credentials Report** | **Account** | CSV of all users + status of their passwords, access keys, MFA, last used |
| **IAM Access Advisor** | **User** | Which services a user has permission for + **when they last used them** → remove unused permissions (least privilege) |

**Hands-on:** downloaded the Credentials Report; checked Access Advisor on `soham-admin`.

> Exam trap: "List all users and their credential status" → **Credentials Report**. "Find permissions a user never uses" → **Access Advisor**.

---

## 10. CLI + CloudShell (Dec 5)

CLI commands run (as `soham-admin`):
```bash
aws iam list-users                     # lists IAM users
aws s3 ls                              # lists S3 buckets (empty for now)
aws ec2 describe-regions --output table
```

**CloudShell** = browser terminal inside the AWS console, AWS CLI pre-installed, uses your console login (no access keys), 1 GB persistent storage per region, can upload/download files.
Hands-on blocked: "account verification is in progress" (new account, up to 2 days). Account-level issue, not a permissions issue. Retry: Actions → Delete → reopen.

---

## 11. IAM Best Practices

- Don't use root except for account setup / root-only tasks
- One physical user = one IAM user. Never share credentials
- Assign users to groups, attach permissions to groups
- Strong password policy
- Enforce MFA
- Use **roles** for AWS services
- Access keys only for CLI/SDK, never share
- Audit with Credentials Report + Access Advisor

### Shared Responsibility Model for IAM
| AWS is responsible for | You are responsible for |
|------------------------|-------------------------|
| Infrastructure (global network security) | Users, groups, roles, policies: creating and monitoring them |
| Configuration and vulnerability analysis | Enabling MFA on all accounts |
| Compliance validation | Rotating keys often |
| | Using IAM tools to apply the right permissions |
| | Analyzing access patterns and reviewing permissions |

---

## ✅ Section 4 complete (Dec 5): lectures, hands-on and quiz
