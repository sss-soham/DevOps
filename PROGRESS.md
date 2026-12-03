# 📈 Weekly Progress Tracker

> Auto-updated every Sunday from this repo's commits + the plan in [README.md](README.md).
> Plan lives in README. This file = reality check against the plan.

**Last updated:** Dec 3, 2026
**Current phase:** 5 — AWS deep dive + SAA exam (Dec 2, 2026 – Jan 31, 2027)
**Current week:** AWS Week 1 (Dec 2 – 8)
**Job target:** June 2027

---

## 🚦 Status at a glance

| Item | Status |
|------|--------|
| Phase on track? | 🟡 Just started. Week 1 in progress |
| Commits this week (Dec 2 – 8) | 1 (README roadmap update) |
| Longest gap so far | 37 days (Oct 26 → Dec 2, 2026) |
| Daily-commit rule | 🔴 Broken. Restart streak this week |
| AWS SAA exam | ⏳ Target: Jan 20 – 31, 2027 |
| Practice exam best score | — (starts Week 7, need 80%+) |
| Bandit levels | 12 / 34 |
| AWS account | Free plan, opened Dec 3, 2026. $100 credits (+$100 earnable) |
| ⚠️ Free plan expires | **Feb 24, 2027** (or when credits run out) |
| 📌 Upgrade to paid plan | **~Feb 20, 2027**: leftover credits stay valid until ~Dec 2027 |

---

## ☁️ Phase 5: AWS week-by-week

| Week | Dates | Build goal | Status |
|------|-------|------------|--------|
| 1 | Dec 2 – 8 | Billing alert, IAM user + MFA, AWS CLI, launch EC2, SSH in, run Docker app on it | 🔥 In progress |
| 2 | Dec 9 – 15 | ALB + ASG with 2 instances serving the app | ⏳ |
| 3 | Dec 16 – 22 | Custom VPC: public + private subnets, bastion host | ⏳ |
| 4 | Dec 23 – 29 | Static site on S3 + CloudFront; app connected to RDS | ⏳ |
| 5 | Dec 30 – Jan 5 | GitHub Actions CD: push → build → ECR → deploy to ECS | ⏳ |
| 6 | Jan 6 – 12 | CloudWatch alarms + SNS email alert | ⏳ |
| 7 | Jan 13 – 19 | Practice exams 1–3, fix weak areas | ⏳ |
| 8 | Jan 20 – 31 | Practice exams 4–6, book + take SAA | ⏳ |

### Week 1 checklist (Dec 2 – 8)
- [x] AWS account created (Dec 3)
- [ ] **Billing alert / budget set (do this first)**
- [ ] Root MFA on, IAM admin user for daily use
- [ ] AWS CLI installed + `aws configure`
- [ ] Maarek course: IAM + EC2 fundamentals sections
- [ ] Launch EC2, SSH in, run Docker app
- [ ] `AWS/` folder created with week-1 notes, pushed

---

## 🗺️ All phases

| Phase | Topic | Dates | Status |
|-------|-------|-------|--------|
| 1 | Linux + Git | May – Jun 2026 | ✅ Done |
| 2 | Bash scripting | Jun – Jul 2026 | ✅ Done |
| 3 | Docker + Compose | Jul – Aug 2026 | ✅ Done (LinkedIn cert, 82%) |
| 4 | GitHub Actions (CI) | Oct 2026 | ✅ CI done, CD moved to AWS Week 5 |
| 5 | AWS + SAA exam | Dec 2, 2026 – Jan 31, 2027 | 🔥 In progress |
| 6 | Terraform | Feb 1 – 14, 2027 | ⏳ |
| 7 | Kubernetes + Helm + EKS | Feb 15 – Mar 14, 2027 | ⏳ |
| 8 | Hero project | Mar 15 – Apr 10, 2027 | ⏳ |
| 9 | Resume + applications | Apr 11, 2027 → | 🎯 |
| 10 | Interviews + offer | May – Jun 2027 | 🎯 |

---

## 📓 Weekly log

Newest first. One entry per week, written from commits pushed that week.

### Week of Dec 2 – 8, 2026 (AWS Week 1)
- **Commits:** 1 so far — `Update README - Dec 2026 roadmap, AWS phase` (Dec 2)
- **Done:** Roadmap reset to June 2027 target; AWS 8-week plan written
- **Not yet in repo:** `AWS/` folder, any AWS notes or builds
- **Next:** Billing alert → IAM → EC2. Push notes daily.

### Catch-up: history before tracker started
| Period | What got pushed |
|--------|-----------------|
| Feb – Mar 2026 | Linux week 1–2 notes (commands, permissions, networking, awk/sed, EBS volumes) |
| May 11, 2026 | Linux done, Bandit level 12 |
| Jun 26 – 30, 2026 | Git notes, README, Bash log analyzer + notes |
| Aug 15 – 25, 2026 | Repo restructure, Docker notes, Docker Your First Project, Docker Compose, Docker practice project |
| Oct 26, 2026 | GitHub Actions CI/CD practice project (Gradle + Docker Hub) |
| Oct 27 – Dec 1, 2026 | ⚠️ No commits (37-day gap) |
| Dec 2, 2026 | README: new roadmap, AWS phase |

---

## 💳 AWS account rules
- Never use AWS Organizations or Control Tower on this account: it auto-upgrades to paid and kills the credits
- Delete NAT Gateway, ALB, RDS, EKS the same day; stop EC2 when not practicing
- Check Billing → Credits every Sunday
- Earn the extra $100 via the Free Tier activities
- No new free accounts: not eligible after a previous account

---

## ⚠️ Rules (from README)
- One commit every day. Two missed days = alarm.
- Build something every week.
- No switching tracks.
- Sunday: 30 min revision of one old notes file.
