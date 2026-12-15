# 🚀 DevOps & Cloud Learning Journey

> QA Engineer → DevOps / Cloud Engineer | Started May 2026 | Target: June 2027

---

## 👨‍💻 Who am I?

Soham | QA Engineer @ Accelya India
Background: 1.5 years API testing (SoapUI), test automation with Windsurf.
Goal: DevOps Engineer or Cloud Engineer role, backed by AWS Solutions Architect Associate.

---

## 🎯 End Goal

- 💼 DevOps / Cloud Engineer role by June 2027
- 🏆 AWS Certified Solutions Architect – Associate by January 2027
- 🐳 Portfolio: Docker + CI/CD + AWS + Terraform + Kubernetes, all built and documented here

---

## 🗺️ Roadmap (Updated December 2026)

| Phase | Topic | Dates | Status |
|-------|-------|-------|--------|
| 1 | Linux + Git | May - Jun 2026 | ✅ Done |
| 2 | Bash scripting | Jun - Jul 2026 | ✅ Done |
| 3 | Docker + Compose | Jul - Aug 2026 | ✅ Done (LinkedIn cert, 82%) |
| 4 | GitHub Actions (CI) | Oct 2026 | ✅ CI done, CD moves into AWS phase |
| 5 | **AWS deep dive + SAA exam** | **Dec 2, 2026 - Jan 31, 2027** | 🔥 In Progress |
| 6 | Terraform | Feb 1 - Feb 14, 2027 | ⏳ Upcoming |
| 7 | Kubernetes + Helm + EKS | Feb 15 - Mar 14, 2027 | ⏳ Upcoming |
| 8 | Hero project | Mar 15 - Apr 10, 2027 | ⏳ Upcoming |
| 9 | Resume + applications | Apr 11, 2027 onward | 🎯 Target |
| 10 | Interviews + offer | May - Jun 2027 | 🎯 Goal |

---

## ☁️ Phase 5: AWS Deep Dive (8 weeks)

**Daily:** 1hr Stephane Maarek SAA-C03 course + 1.5hr hands-on in console/CLI.
**Weekends:** 4-5hr, finish the week's build.

| Week | Dates | Topics | Build |
|------|-------|--------|-------|
| 1 | Dec 2 - 8 | Account setup, billing alerts, IAM (users, groups, roles, policies, MFA), AWS CLI, EC2 basics, Security Groups | Launch EC2, SSH in, run my Docker app on it |
| 2 | Dec 9 - 15 | EBS, EFS, AMI, instance store, ELB (ALB/NLB), Auto Scaling Groups | ALB + ASG with 2 instances serving the app |
| 3 | Dec 16 - 22 | VPC deep dive (subnets, IGW, NAT, route tables, SG vs NACL, peering, endpoints), Route 53 | Custom VPC: public + private subnets, bastion host |
| 4 | Dec 23 - 29 | S3 (classes, lifecycle, versioning, policies, replication), CloudFront, RDS, Aurora, ElastiCache | Static site on S3 + CloudFront; app connected to RDS |
| 5 | Dec 30 - Jan 5 | ECR, ECS + Fargate, EKS intro, Lambda, API Gateway | **GitHub Actions CD: push → build → ECR → deploy to ECS** |
| 6 | Jan 6 - 12 | SQS, SNS, EventBridge, Kinesis, CloudWatch, CloudTrail, Config, KMS, Secrets Manager, WAF, DR strategies | CloudWatch alarms + SNS email alert on the app |
| 7 | Jan 13 - 19 | Well-Architected Framework, practice exams 1-3, revise weak areas | Fix gaps |
| 8 | Jan 20 - 31 | Practice exams 4-6, book and take SAA | 🏆 Certified |

> 📅 **Reschedule (Dec 15, 2026):** following Maarek course order instead of the week topics above. Section 8 (ELB + ASG) = Dec 15–16, then S9 RDS (Dec 17), S10 Route 53 (Dec 18), S11 Classic SA (Dec 21), S12 S3 (Dec 22), S13–16 S3 / CloudFront / Storage (Dec 30 – Jan 2), S17+ from Jan 4. No study Dec 19–20 + Dec 23–29 (trips). Day-by-day plan: [PROGRESS.md](PROGRESS.md).

**Exam rule:** book only after scoring 80%+ consistently on practice tests. If not ready by Jan 20 → push to mid-Feb.

### 💸 Bill protection
- Billing alert set on day 1
- Delete NAT Gateways, RDS, ALBs and EKS the same day I finish with them
- Stop EC2 instances when not practicing

---

## 📅 After AWS

### Phase 6: Terraform (Feb 1 - 14)
- [ ] HCL syntax: resources, variables, outputs, locals
- [ ] State management, remote S3 backend
- [ ] Rebuild the Week 3 VPC and Week 2 ALB + ASG as code

### Phase 7: Kubernetes + Helm + EKS (Feb 15 - Mar 14)
- [ ] Pods, deployments, services, ConfigMaps, Secrets
- [ ] kubectl, minikube
- [ ] Ingress, persistent volumes
- [ ] Helm charts
- [ ] Deploy the app to EKS

### Phase 8: Hero Project (Mar 15 - Apr 10)
- [ ] 3-tier app (frontend + Node backend + database)
- [ ] Dockerized, multi-stage builds
- [ ] Infrastructure on AWS provisioned with Terraform
- [ ] Deployed on EKS
- [ ] CI/CD with GitHub Actions
- [ ] Monitoring with CloudWatch / Prometheus + Grafana
- [ ] Architecture diagram + full README

### Phase 9-10: Job Search (Apr - Jun 2027)
- [ ] Resume with projects + AWS cert
- [ ] LinkedIn optimization
- [ ] DevOps + Cloud interview prep, system design basics
- [ ] Apply to 30+ DevOps and Cloud Engineer roles
- [ ] Interviews, negotiation, offer 🎉

---

## ✅ Completed Work

### 🐧 Linux
- [x] WSL2 setup on Windows
- [x] OverTheWire Bandit levels 0-12
- [x] Navigation, file operations, permissions (chmod, chown)
- [x] grep, find, sort, uniq, strings, base64, tr
- [x] Piping and redirection
- [ ] Bandit 13+ (fortnightly practice)

### 🔀 Git & GitHub
- [x] init, clone, add, commit, push, pull
- [x] Branching, merging, resolving conflicts
- [x] .gitignore, PAT authentication, remotes
- [x] Restructured repo folders without losing history

### 📜 Bash
- [x] Variables, loops, conditionals, arrays
- [x] Command substitution, redirection
- [x] Built: `Bash/analyse-logs.sh`, a log analyzer that finds recent logs, counts ERROR/FATAL/CRITICAL, writes a report and flags thresholds
- [ ] More functions, awk, sed (folding into EC2 user-data scripts)

### 🐳 Docker + Compose
- [x] Images vs containers, Dockerfile instructions, layers and caching
- [x] build, run, exec, logs, port mapping, volumes, bind mounts
- [x] buildx, labels, env vars
- [x] Docker networks: Node app + MongoDB + mongo-express
- [x] Docker Compose: multi-service apps, env files, named volumes, depends_on
- [x] LinkedIn Learning Docker learning path + professional certificate exam (82%)
- [ ] Multi-stage builds (Week 5, building image for ECR)

### 🔄 GitHub Actions
- [x] Workflow syntax, triggers (push, pull_request), jobs, steps, runners
- [x] Java + Gradle CI: checkout, setup-java, build and test
- [x] Matrix builds across operating systems
- [x] Job dependencies with `needs`
- [x] Build and push Docker image to Docker Hub using repository secrets
- [ ] CD to AWS (Week 5)
- [ ] Caching, environments and approvals, workflow_dispatch

---

## 📁 Repository Structure

```
DevOps/
├── Bash/              # bash notes + log analyzer script
├── Docker/            # Docker + Compose notes, course projects, practice project
├── GitHub_Actions/    # Java/Gradle CI pipeline + Docker Hub publish
├── Linux/             # Linux notes
├── linux_for_devops/  # Linux practice files
├── AWS/               # coming Dec 2026
├── Terraform/         # coming Feb 2027
├── Kubernetes/        # coming Feb 2027
└── Projects/          # hero project, Mar 2027
```

---

## 🛠️ Projects

| Project | Tech | Status |
|---------|------|--------|
| Log analyzer | Bash | ✅ Done |
| Custom Docker images | Docker | ✅ Done |
| User profile app | Node + MongoDB + mongo-express, Docker network | ✅ Done |
| Multi-container app | Docker Compose | ✅ Done |
| CI pipeline | GitHub Actions + Gradle + Docker Hub | ✅ Done |
| App on EC2 behind ALB + ASG | AWS | 🔥 Dec 2026 |
| CD pipeline to ECS | GitHub Actions + ECR + ECS | ⏳ Jan 2027 |
| Infra as code | Terraform | ⏳ Feb 2027 |
| K8s deployment | Kubernetes + Helm + EKS | ⏳ Feb-Mar 2027 |
| Hero project | Full stack + everything above | ⏳ Mar-Apr 2027 |

---

## 📚 Resources

- [DevOps Roadmap](https://roadmap.sh/devops)
- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
- TechWorld with Nana (YouTube): Linux, Bash, Docker, GitHub Actions
- LinkedIn Learning: Learning Docker, Docker: Your First Project, Learning Docker Compose
- Udemy: Ultimate AWS Certified Solutions Architect Associate (Stephane Maarek) ✅ purchased
- Udemy: SAA Practice Exams (Stephane Maarek) ✅ purchased
- [HashiCorp Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [Kubernetes docs](https://kubernetes.io/docs)

---

## ⚠️ Rules

- One commit every day, even a single line of notes. Two missed days = alarm.
- Build something every week.
- No switching tracks.
- Sunday: revision day. Revise everything learnt that week (notes + notebook red traps), no new topics.

---

## 💡 Lessons Learned

- Build > watch. Watch once, build twice.
- Consistency beats intensity. A smaller plan that happens beats a big one that doesn't.
- Containers are ephemeral. Use volumes for anything that must persist.
- Container name = hostname on a Docker network. Names must match exactly.
- Read error messages fully. They usually name the fix.
- QA background + DevOps = rare combo. Testing mindset makes better pipelines.

---

## 📊 Stats

- Started: May 11, 2026
- Last updated: December 15, 2026
- Certs: LinkedIn Docker professional certificate ✅ | AWS SAA ⏳ (target Jan 2027)
- Bandit levels: 12
- Job target: June 2027

---

*"Stop scrolling. Open the terminal."*
