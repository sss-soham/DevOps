# 📈 Weekly Progress Tracker

> Auto-updated every Sunday from this repo's commits + the plan in [README.md](README.md).
> Plan lives in README. This file = reality check against the plan.

**Last updated:** Dec 20, 2026 (Sun, weekly auto-update 20:07 IST)
**Current phase:** 5 — AWS deep dive + SAA exam (Dec 2, 2026 – Jan 31, 2027)
**Current week:** AWS Week 3 (Dec 16 – 22), day 5 of 7. Week 2 ⚠️ closed unfinished: Sections 6–7 done, Section 8 half done, ALB + ASG build 0%. No commits since Dec 16 01:17 IST
**Job target:** June 2027

---

## 🚦 Status at a glance

| Item | Status |
|------|--------|
| Phase on track? | 🔴 Behind. ~3 study days behind the Dec 15 reschedule: Section 8 part 2 (Dec 16), ALB + ASG build + Section 9 (Dec 17), Section 10 (Dec 18) all have no commit. 2 study days left (Dec 21–22) before family trip Dec 23–29 |
| Commits this week (Dec 14 – 20) | 4 (+6 merge commits), not counting last Sunday's auto-update. Days with a commit: 3 / 7 (Mon Dec 14, Tue Dec 15, Wed Dec 16 at ~1 AM) |
| Longest gap this week | ~4 days 19h and counting: last commit Wed Dec 16 01:17 IST → nothing as of Sun Dec 20 20:07 IST |
| Longest gap overall | 37 days (Oct 26 → Dec 2, 2026) |
| Daily-commit rule | 🟡 3 days. ⚠️ **Alarm rule hit:** Thu Dec 17 + Fri Dec 18 = 2 missed study days in a row. Sat–Sun Dec 19–20 = planned village trip (tentative), no study expected |
| AWS SAA exam | ⚠️ Target Jan 20 – 31, 2027 at risk. Not 80%+ by Jan 20 → push to mid-Feb |
| Practice exam best score | — (starts Week 7, need 80%+) |
| Revision quiz | Sections 3–4: **10/10** (Dec 6) |
| Bandit levels | 12 / 34 |
| Maarek SAA course | Sections 1–7 done. Section 8 part 1 done Dec 15 (HA, ELB, ALB, NLB). Next: Section 8 part 2 (GWLB onward, ASG + quiz), no commit yet. Total course 27.5h |
| Study guides (PDF + md) | Sections 3–7 done in `AWS/guides/` + `AWS/01`–`04` notes. Section 8 guide + `AWS/05-*.md` pending (section not finished) |
| CloudShell | ⚠️ Hands-on blocked: account verification pending since Dec 5. AWS Support case opened Dec 8. No update in repo |
| 💸 Cleanup check | ⚠️ No log that ALB / NLB / target groups from the Dec 15 hands-on were deleted. Check first thing |
| AWS account | Free plan, opened Dec 3, 2026. $100 credits (+$100 earnable) |
| ⚠️ Free plan expires | **Feb 24, 2027** (or when credits run out) |
| 📌 Upgrade to paid plan | **~Feb 20, 2027**: leftover credits stay valid until ~Dec 2027 |

---

## ☁️ Phase 5: AWS week-by-week

| Week | Dates | Build goal | Status |
|------|-------|------------|--------|
| 1 | Dec 2 – 8 | Billing alert, IAM user + MFA, AWS CLI, launch EC2, SSH in, run Docker app on it | ✅ Done |
| 2 | Dec 9 – 15 | ALB + ASG with 2 instances serving the app | ⚠️ Behind (Sections 6–7 done, Section 8 half, build 0%) → carry to Mon Dec 21 |
| 3 | Dec 16 – 22 | Custom VPC: public + private subnets, bastion host | 🔥 Current. Week 2 carry-overs first. VPC build moves with course order (see Reschedule) |
| 4 | Dec 23 – 29 | Static site on S3 + CloudFront; app connected to RDS | 🚫 Family trip, no study. S3 + CloudFront moved to Dec 30 – Jan 2 |
| 5 | Dec 30 – Jan 5 | GitHub Actions CD: push → build → ECR → deploy to ECS | ⏳ |
| 6 | Jan 6 – 12 | CloudWatch alarms + SNS email alert | ⏳ |
| 7 | Jan 13 – 19 | Practice exams 1–3, fix weak areas | ⏳ |
| 8 | Jan 20 – 31 | Practice exams 4–6, book + take SAA | ⏳ |

### Week 1 checklist (Dec 2 – 8) ✅ complete
- [x] AWS account created (Dec 3), region ap-south-1
- [x] Budgets set (Dec 3): zero-spend + $5 monthly excluding Credit, alert at 80%
- [x] Maarek Sections 1–3: Getting Started (Dec 3)
- [x] Root MFA on, IAM admin user for daily use (Dec 4: group `admins`, user `soham-admin` + MFA, password policy)
- [x] AWS CLI v2 installed + configured (Dec 4–5: `iam list-users`, `s3 ls`, `ec2 describe-regions` work)
- [x] Maarek Section 4: IAM & CLI + quiz (Dec 5)
- [x] IAM role `DemoRoleForEC2` (EC2 trust, IAMReadOnlyAccess); Credentials Report + Access Advisor (Dec 5)
- [x] `AWS/01-AWS-Basics-and-IAM.md` study notes (Dec 5)
- [x] Maarek Section 5: EC2 Fundamentals (lectures + hands-on Dec 7, quiz Dec 8)
- [x] Security Groups hands-on (Dec 7: removed/re-added port 80 → timeout = SG)
- [x] Launch EC2, SSH in, run Docker app (Dec 7: user-data httpd, SSH + Instance Connect, `Docker_Practice_Project` + Mongo on :3000)
- [x] `AWS/` folder created with week-1 notes, pushed (Dec 3)

### Week 2 checklist (Dec 9 – 15) ⚠️ behind
- [x] ~~Carry-over: EC2 + Docker app running~~ done Dec 7, no carry-over
- [x] Maarek Section 6: EC2 SAA level (private/public/Elastic IP, placement groups, ENI, hibernate) + all hands-on + quiz. Done Dec 9–10. Notes + PDF guide merged (PR #19)
- [x] Maarek Section 7 part 1: EBS, EBS snapshots, AMI, each with hands-on. Done Thu Dec 10
- [x] Maarek Section 7 part 2: instance store, EBS volume types, EBS Multi-Attach, EBS encryption, EFS + hands-on, EFS vs EBS, EBS/EFS cleanup, Section 7 quiz. Done Fri Dec 11 → Section 7 complete
- [ ] Maarek Section 8: ELB (ALB/NLB/GWLB) + Auto Scaling Groups. ~~Sat Dec 12~~ ~~Mon Dec 14~~ → **Tue–Wed Dec 15–16** (spills into Week 3)
  - [x] Part 1 (Tue Dec 15 night, done ~1 AM IST Dec 16): High availability + scalability, ELB overview, ALB, ALB hands-on part 1 + 2, NLB, NLB hands-on
  - [ ] Part 2 (~~Wed Dec 16 morning~~ ⚠️ no commit → **Mon Dec 21**): rest of Section 8 (GWLB onward, ASG) + quiz
- [ ] Build: launch template from AMI → ASG (2 instances) → ALB serving the app. ~~Thu Dec 17~~ ⚠️ no commit → **Mon Dec 21 (WFH)**
- [ ] Delete ALB + ASG same day + check Billing → Credits. ~~Thu Dec 17~~ → **Mon Dec 21**, same day as build
- [ ] Maarek Section 9: RDS + Aurora + ElastiCache. ~~Sun Dec 13~~ ~~Thu Dec 17~~ ⚠️ no commit → carry-over
- [ ] Maarek Section 10: Route 53. ~~Fri Dec 18~~ ⚠️ no commit → carry-over
- [ ] Maarek Section 11: Classic Solutions Architecture. Planned Mon Dec 21, sits behind the carry-overs
- [x] Section 7 notes: `AWS/04-EC2-Instance-Storage.md` + `AWS/guides/Section-07-EC2-Instance-Storage.pdf` (PR #26, Dec 14)
- [x] Notes: `AWS/week2-notes.md` pushed Dec 9, 10, 11, 14, 15. ⚠️ Dec 12–13 missing

### Week 3 checklist (Dec 16 – 22): carry-overs first
- [ ] Confirm ALB / NLB / target groups from Dec 15 hands-on are deleted
- [ ] Section 8 part 2 (GWLB onward, ASG) + quiz
- [ ] ALB + ASG build, delete same day, Billing → Credits check (= Week 2 build)
- [ ] Section 9 RDS + Aurora + ElastiCache
- [ ] Section 10 Route 53
- [ ] Section 11 Classic Solutions Architecture
- [ ] Section 12 S3 intro
- [ ] Quick revision of Section 8 (missed Sunday, trip)
- [ ] `AWS/week3-notes.md` started
- [ ] Before Dec 23 trip: nothing left running (EC2, ALB, ASG, RDS, unattached Elastic IPs)
- ℹ️ README Week 3 build (custom VPC + bastion) follows course order, done at the VPC section

### Week 4 checklist (Dec 23 – 29): from README, shifted by trip
- 🚫 Family trip Dec 23–29. No study, no new items due
- [ ] S3: classes, lifecycle, versioning, policies, replication → Dec 30 – Jan 2
- [ ] CloudFront + static site on S3 build → Jan 1
- [ ] RDS, Aurora, ElastiCache = Section 9 carry-over
- [ ] Build: app connected to RDS (no date yet, set in the Jan 3 replan)

### 📅 Reschedule (set Dec 15): course order, no sections skipped
| Date | Day | Plan |
|------|-----|------|
| Dec 15 | Tue (office) | ✅ Section 8 part 1: HA + scalability, ELB, ALB (+ hands-on 1 + 2), NLB (+ hands-on). Done ~1 AM IST Dec 16 |
| Dec 16 | Wed (office) | ⚠️ No commit. **Morning:** Section 8 part 2: rest of section (GWLB onward, ASG) + quiz + notes |
| Dec 17 | Thu (WFH) | ⚠️ No commit. ALB + ASG build → delete same day + Billing → Credits. Then Section 9 RDS + Aurora + ElastiCache |
| Dec 18 | Fri (WFH) | ⚠️ No commit. Section 10 Route 53 (+ hands-on). Billing/cleanup check (moved from Sat: away) |
| Dec 19–20 | Sat–Sun | 🚫 Village trip (tentative). No study. If trip is off: Sat = Section 11, Sun = revision |
| Dec 21 | Mon (WFH) | Quick revision of Sections 8–10 (missed Sunday) + Section 11 Classic Solutions Architecture |
| Dec 22 | Tue (office) | Section 12 S3 intro (lectures + notes) |
| Dec 23–29 | Wed–Tue | 🚫 Family trip. No study |
| Dec 30 | Wed (office) | Section 13 Advanced S3 (lectures + notes) |
| Dec 31 | Thu (WFH) | Section 14 S3 Security (+ hands-on) |
| Jan 1 | Fri (WFH) | Section 15 CloudFront + Global Accelerator (+ S3 static site + CloudFront build) |
| Jan 2 | Sat (WFH) | Section 16 Storage Extras + billing/cleanup check |
| Jan 3 | Sun | Revision: Sections 8–16. No new topics |
| Jan 4 → | | Continue course order from Section 17 (decoupling: SQS/SNS/Kinesis …). Replan on Sun Jan 3 |

- **Carry-over order (proposed by Dec 20 auto-update, Soham decides):** Mon Dec 21 = Section 8 part 2 + ALB/ASG build + delete. Tue Dec 22 = Section 9 lectures + notes. Sections 10, 11, 12 → from Dec 30, before Section 13. Pushes the Dec 30 – Jan 2 rows back ~3 days
- Stop EC2 / delete ALB, ASG, RDS same day. Nothing left running before Dec 23 trip.
- ⚠️ ~8 study days lost to trips → SAA exam target Jan 20–31 is at risk. Rule: if not 80%+ on practice tests by Jan 20 → push exam to mid-Feb.
- VPC section (late in course) + custom VPC/bastion build follow course order, not README Week 3.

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

### 🔄 Sunday update: Dec 20, 2026 (AWS Week 3, day 5 of 7)
**Commits (Dec 14 – 20, IST):** 4 + 6 PR merges (#24–#29)
- Mon Dec 14 (00:08): Section 7 PDF guide + `AWS/04-EC2-Instance-Storage.md` (#26). Also merged: `CLAUDE.md` work stack (#24), last Sunday's tracker (#25)
- Mon Dec 14 (23:48): daily log, no new section that day; trip dates noted (#27)
- Tue Dec 15: README + tracker reschedule to course order (#28)
- Wed Dec 16 (01:12): Section 8 part 1: HA, ELB, ALB + hands-on, NLB + hands-on (#29)
- Wed Dec 16 (daytime) → Fri Dec 18: ❌ nothing
- Sat–Sun Dec 19–20: nothing. Planned village trip (tentative)

**Done:** Section 7 fully closed, notes + PDF in repo. Section 8 half done with ALB + NLB hands-on. Plan reset to course order.

**Missing vs plan:**
- Wed Dec 16: Section 8 part 2 (GWLB, ASG) + quiz. 0 evidence
- Thu Dec 17 (WFH): ALB + ASG build + Section 9. 0 evidence. Week 2 build still 0%, slipped 3 times (Dec 12, 14, 17)
- Fri Dec 18 (WFH): Section 10 + billing/cleanup check. 0 evidence
- ALB / NLB cleanup from Dec 15 hands-on never logged. Load balancers bill by the hour
- No `AWS/week3-notes.md`
- Work may be done but not pushed. Tracker only sees commits. If so, push the log

**Next week focus (Dec 21 – 27):**
- **Mon Dec 21 (WFH):** check leftover load balancers first. Then Section 8 part 2 + quiz → launch template → ASG (2) → ALB serving app. Delete same day. Billing → Credits
- **Tue Dec 22 (office):** Section 9 lectures + notes. Final check: nothing running before trip
- **Wed–Sun Dec 23–27:** 🚫 family trip (till Dec 29). Back Wed Dec 30

### ✅ Dec 15, 2026 (Tue, office): Section 8 part 1 (done ~1 AM IST Dec 16)
- High availability + scalability: lecture
- Elastic Load Balancing (ELB) overview: lecture
- Application Load Balancer (ALB): lecture + hands-on part 1 + part 2
- Network Load Balancer (NLB): lecture + hands-on
- ⚠️ Check ALB/NLB/target groups from the hands-on are deleted (load balancers bill by the hour)
- **Next:** Wed Dec 16 morning: rest of Section 8 (GWLB onward, ASG) + quiz. Thu Dec 17 build stays as planned

### 🔄 Sunday update: Dec 13, 2026 (AWS Week 2, day 5 of 7)
**Commits (Dec 7 – 13, IST):** 16 + 10 PR merges (#10–#23)
- Mon Dec 7: `AWS/02-EC2.md` (EC2 basics, user data, types, SGs); `CLAUDE.md` added + two-format notes rule; PDF guides Sections 3–4; Docker practice project fixes (index.html into `app/`, relative API URLs); week1 notes: EC2 + Docker app on EC2
- Tue Dec 8: Section 5 PDF guide + full EC2 notes (#15/#16); Section 5 quiz, CloudShell support case, Week 2 plan
- Wed Dec 9: Section 6 done (Elastic IP, placement groups, ENI, Hibernate + quiz) (#18); `AWS/03-EC2-SAA-Level.md` + Section 6 PDF (#19); Week 1 marked ✅ (#20); Sunday = full-week revision, billing check → Sat (#21)
- Thu Dec 10: EBS, snapshots, AMI hands-on + Dec 11–15 reshuffle (#22)
- Fri Dec 11: Section 7 done: instance store, EBS types, Multi-Attach, encryption, EFS, cleanup, quiz (#23)
- Sat Dec 12: ❌ nothing
- Sun Dec 13: ❌ nothing as of 20:07 IST

**Done:** Week 1 closed (Docker app on EC2, Section 5 quiz). Sections 6 + 7 fully done with every hands-on, EBS/EFS cleaned up. Notes in 3 places (md + PDF + daily log). PR-per-change flow solid. Mon–Fri streak intact.

**Missing vs plan:**
- Sat Dec 12 (WFH, heavy day): Section 8 ELB + ASG, ALB + ASG build, delete + Billing → Credits. **0 evidence.** Week 2 build = 0% with Mon + Tue left (Tue = office)
- Sun Dec 13: Section 9 (RDS) + week revision: no commit yet. Push the revision log tonight or Sat+Sun = 2 missed days = alarm
- Section 7: no `AWS/04-*.md` notes / Section 7 PDF guide yet
- Commits land after midnight (00:16–01:50 IST) most nights. Target = before midnight
- CloudShell support case (Dec 8): no update in repo
- README "Last updated" still Dec 2; README Projects row "App on EC2 behind ALB + ASG" still 🔥

**Next week focus (Dec 14 – 20):**
- **Mon Dec 14 (WFH):** Section 8 ELB + ASG lectures + build: launch template from AMI → ASG (2) → ALB serving app. Delete ALB + ASG same day. Billing → Credits check. = Week 2 build ✅
- **Tue Dec 15 (office):** Section 9 RDS/Aurora/ElastiCache lectures + notes (if not done Sun)
- **Wed Dec 16 (office):** Section 10 Route 53 lectures + notes. Week 3 starts
- **Thu–Sat Dec 17–19 (WFH):** Section 11 + VPC + custom VPC / bastion build (see Week 3 checklist). NAT GW delete same day. Sat = billing/cleanup
- **Sun Dec 20:** full-week revision only

### ✅ Dec 11, 2026 (Fri, WFH): Section 7 done
- 🟢 EC2 instance store: lecture + hands-on
- 🟢 EBS volume types: lecture + hands-on
- 🟢 EBS Multi-Attach: lecture + hands-on
- 🟢 EBS encryption: lecture + hands-on
- 🟢 Amazon EFS: lecture + hands-on
- 🟢 EFS vs EBS: lecture + hands-on
- 🟢 Section 7 cleanup (EBS/EFS resources deleted)
- Section 7 quiz done → **Section 7 (EC2 instance storage) complete**
- Next: Section 8 ELB + ASG + build, Sat Dec 12

### ✅ Dec 10, 2026 (Thu, WFH): Section 7 part 1
- 🟢 EBS: lecture + hands-on
- 🟢 EBS snapshots: lecture + hands-on
- 🟢 AMI: lecture + hands-on
- **Plan reshuffled:** Fri Dec 11 rest of Section 7 (instance store, volume types, Multi-Attach, encryption, EFS + hands-on, EFS vs EBS, cleanup, quiz) · Sat Dec 12 Section 8 ELB + ASG + build, delete same day, Billing → Credits · Sun Dec 13 morning Section 9 RDS/Aurora/ElastiCache, evening full-week revision · Mon Dec 14 Section 10 Route 53 · Tue Dec 15 Section 11 · later sections shift forward one day

### ✅ Dec 9–10, 2026: Section 6 done, Week 2 day 1
- Maarek Section 6 (EC2 SAA level) complete: private vs public vs Elastic IP, placement groups, ENI, EC2 Hibernate, each with hands-on + Section 6 quiz
- Daily log moved to `AWS/week2-notes.md`
- **Next:** Thu Dec 10 (WFH) Section 7 EBS/AMI/EFS lectures + EBS snapshot, custom AMI, EFS hands-on

### ✅ Dec 8, 2026 (Tue, office): Section 5 done, Week 1 closed
- Maarek Section 5 quiz done → Section 5 EC2 Fundamentals complete
- CloudShell still blocked ("account verification in progress" since Dec 5). AWS Support case opened (Account / verification)
- **Next 5 days:** Wed Dec 9 Section 6 + start Section 7 · Thu Dec 10 (WFH) finish Section 7 + EBS snapshot, custom AMI, EFS hands-on · Fri Dec 11 Section 8 ELB + ASG · Sat Dec 12 ALB + ASG build, delete same day, Billing → Credits check · Sun Dec 13 revision of the whole week

### ✅ Dec 7, 2026 (Mon, WFH): Week 1 build done
- Maarek Section 5 lectures: EC2 basics, user data, instance types, Security Groups, purchasing options
- 🟢 EC2 launched with user-data httpd; SG test (port 80 off → timeout, on → loads)
- 🟢 SSH from Windows with `EC2Tutorial.pem` + EC2 Instance Connect
- 🟢 Instance role demo: `aws iam list-users` inside EC2 via `DemoRoleForEC2` (no keys on the box)
- 🟢 **Week 1 build:** Docker on EC2 (Amazon Linux 2023), `Docker_Practice_Project` + Mongo, profile app loads on `http://<public-ip>:3000`. Instance stopped
- Debugged 3 bugs (see `AWS/week1-notes.md`); repo fixes in PR #15
- **Dec 8 (Tue, office):** Section 5 quiz, CloudShell verification check. **Dec 9 (Wed):** Week 2 starts (EBS/AMI/EFS lectures)

### 🔄 Sunday update: Dec 6, 2026 (AWS Week 1, day 5 of 7)
**Commits (Nov 29 – Dec 6, IST):** 11 + 5 PR merges
- Dec 2: README roadmap reset, AWS phase
- Dec 3: tracker added; repo cleanup + `.gitignore`; `AWS/week1-notes.md` (account + budgets)
- Dec 4: tracker updates (account rules, schedule rules); week1 notes: IAM users/groups/policies/MFA + CLI installed
- Dec 5: `AWS/01-AWS-Basics-and-IAM.md` (+280 lines: basics, IAM, roles, security tools, CLI, best practices); week1 notes: Section 4 done
- Dec 6 00:01: fix role name → `DemoRoleForEC2`

**Done:** account, 2 budgets, root + admin MFA, IAM group/user/role, CLI working, Maarek Sections 1–4 + quiz. Good notes. Daily-commit streak 5 days. PR-per-change workflow in use.

**Missing vs plan:**
- EC2 Fundamentals (Maarek Section 5) not started. Was planned Dec 6
- Security Groups, EC2 launch, SSH, Docker app on EC2 = Week 1 build, still 0%
- CloudShell hands-on blocked (account verification pending)
- ~~Sunday revision of old notes: no commit evidence~~ ✅ Done 21:01: reread IAM notes, notebook set up, quiz 10/10
- README "Last updated" still Dec 2

**Rest of Week 1:**
- **Dec 6 (Sun):** ✅ Revision day: reread notes, notebook (README + index + Sections 3–4 page), quiz 10/10. EC2 lectures moved to Mon
- **Dec 7 (Mon, WFH, heavy):** Maarek Section 5 EC2 lectures + launch t2/t3.micro EC2 (free tier), SG for 22 + app port, SSH in, install Docker, run `Docker/Docker_Practice_Project`. Screenshot + notes. Stop instance after
- **Dec 8 (Tue, office):** light. Finish EC2 lectures/quiz, write build notes. Check verification status for CloudShell

**Next week focus (Week 2, Dec 9 – 15):** EBS/EFS/AMI → ALB + ASG with 2 instances serving the app. Don't start Week 2 until EC2 + Docker app runs.

### Week of Dec 2 – 8, 2026 (AWS Week 1)
- **Dec 2:** README roadmap reset to June 2027, AWS 8-week plan
- **Dec 3:** Progress tracker added; repo cleaned (2,290 → 53 files: course files, node_modules, OS junk removed; `.gitignore` hardened); AWS account created; 2 budgets set; Maarek Sections 1–3; `AWS/week1-notes.md` pushed 23:54 → streak day 1
- **Next (Dec 4):** Maarek Section 4 IAM. Root MFA, IAM user `soham-admin` + MFA, switch to IAM login
- **Next (Dec 5):** AWS CLI in WSL, `aws configure`
- **Next (Dec 6):** EC2 Fundamentals + launch EC2, run Docker app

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
- Check Billing → Credits every Saturday (moved from Sunday, Dec 10)
- Earn the extra $100 via the Free Tier activities
- No new free accounts: not eligible after a previous account
- SAA exam: book only at 80%+ on practice tests; if not ready by Jan 20, push to mid-Feb

---

## 🗓️ Schedule rules (set Dec 4, 2026)
- **Never cut a day's planned tasks.** Daily plan stays full; office work gets adjusted around it.
- **Mon, Thu, Fri, Sat, Sun = work from home** → full plan, extra buffer available.
- **Tue + Wed = office days, tight** → plan the lightest-but-complete items there (lectures, notes, revision); put heavy hands-on builds on WFH days.
- Anything not finished on a day carries to the next WFH day, not dropped.

---

## ⚠️ Rules (from README)
- One commit every day. Two missed days = alarm.
- Build something every week.
- No switching tracks.
- Sunday: revision day. Revise everything learnt that week (notes + notebook red traps), no new topics.
