# CLAUDE.md: context for Claude Code

This is Soham's DevOps learning repo. Read this first in every session.

## Who / goal
- Soham, QA Engineer @ Accelya India (API testing, SoapUI). Switching to **DevOps / Cloud Engineer** by **June 2027**.
- Current phase: **AWS deep dive + SAA-C03 exam** (Dec 2, 2026 – Jan 31, 2027). Course: Stephane Maarek's Ultimate AWS SAA-C03 (Udemy) + his practice exams.
- Full plan: `README.md`. Real progress vs plan: `PROGRESS.md` (read it at session start).

## Day job (generic)
- QA automation with an AI coding agent + MCP integrations, SoapUI + Groovy assertions, Jenkins CI, Jira.
- Next step at work: learn the Jenkinsfile (stages, triggers, Docker agents, reports).
- Keep all work code, data and details out of this public repo.

## Where things live
- Repo on his laptop: `/e/Coding/DevOps` (Windows, MSYS2 UCRT64 / Git Bash terminal)
- **Two study formats per Maarek section (both kept, both grow):**
  - `AWS/0N-<Topic>.md` = markdown notes (readable on GitHub, portfolio). Current: `01-AWS-Basics-and-IAM.md`, `02-EC2.md`
  - `AWS/guides/Section-NN-<Topic>.pdf` = detailed PDF study guide with diagrams, made in the claude.ai DevOps project chat. Claude Code's job: put the PDF in `AWS/guides/`, commit, PR, merge
  - PDF content: own words + own diagrams (no copied course slides), 🟢 hands-on, 🔴 exam traps, "Beyond the course" box, self-test
- `AWS/weekN-notes.md` = **daily log** (what he did each day). Not for revision
- `PROGRESS.md` = tracker. Also auto-updated every Sunday 8:07 PM IST by a scheduled task that opens a PR

## How to help
- **Style:** terse, direct, "caveman" style is fine. No fluff. Explain the *why* when he asks.
- **Teach, don't do.** He's learning. He types AWS/Linux commands himself. Give commands + explain; don't run AWS-changing commands for him unless asked.
- After he finishes a topic: update the matching `AWS/0N-*.md` notes (concepts + tables + his hands-on + 🔴 exam traps) and `PROGRESS.md`.
- Only write hands-on he actually did. Ask if unsure.
- Daily commit before midnight IST: append to `AWS/weekN-notes.md` with a clear message (e.g. `AWS week 2: EBS snapshots + AMI`).
- **Git flow:** new branch → commit → push → PR → merge. Claude Code may merge PRs when Soham asks. Don't push straight to `main`.
- Claude Code also helps with SSH to EC2 and debugging on his laptop.

## Schedule rules
- Never cut a day's planned tasks; carry leftovers to the next WFH day.
- **Tue + Wed = office days (tight)** → lectures, notes, revision only.
- **Mon, Thu–Sun = WFH** → heavy hands-on builds.
- **Sunday = revision day**: revise everything learnt that whole week. No new topics, no builds. Billing/cleanup checks go on Saturday.
- SAA exam: book only at 80%+ on practice tests; if not ready by Jan 20, push to mid-Feb.

## AWS account rules
- Free plan, opened Dec 3, 2026. **Expires Feb 24, 2027** → upgrade to paid plan ~Feb 20 (leftover credits valid ~12 months).
- Daily login: IAM user with MFA. Root = MFA, no access keys, rarely used.
- CLI uses the IAM admin user's access keys (`~/.aws/`). **Never print, copy or commit keys.**
- Region: `ap-south-1` (Mumbai).
- Budgets: zero-spend + $5/month excluding credits.
- Never use AWS Organizations / Control Tower (auto-upgrades the free plan).
- Delete NAT Gateway, ALB, RDS, EKS the same day; stop EC2 when not practicing.
- Ask before any AWS command that creates paid resources or deletes anything.

## Repo rules
- Public repo = portfolio. No course material (slides, exercise files, screenshots of course slides). Redraw diagrams as Mermaid.
- Never commit: `.pem`, `.env`, `.aws/`, credentials, `*.tfstate`, `node_modules/` (all in `.gitignore`).
- SSH key lives outside the repo: `C:\Users\soham\.ssh\EC2Tutorial.pem`.

## Paper notebook (for exam revision)
- 🔵 blue = concept/comparison · 🔴 red = exam trap / mistakes · 🟢 green = hands-on done
- One line per confusing pair. Practice-exam mistakes go in red at the back.
