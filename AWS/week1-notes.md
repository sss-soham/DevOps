# AWS Week 1

## Dec 3, 2026
- AWS account created (free plan, $100 credits, expires Feb 24 2027)
- Region: ap-south-1 (Mumbai)
- Budget 1: zero-spend (alerts on any real charge > $0.01)
- Budget 2: $5 monthly, excludes Credit, alert at 80% ($4) - catches credit burn

## Dec 4, 2026 - Section 4: IAM (lectures + hands-on)
- IAM = global service. Root = account owner, use only for account/billing tasks
- Users = people/apps. Groups = collections of users (only users, no nested groups)
- Policies = JSON docs: Version, Statement -> Effect (Allow/Deny), Action, Resource (+ Principal, Condition)
- Attach policies to groups, not individual users. Least privilege principle
- Inline policy = attached directly to one user (avoid)
- MFA = password + device code. Enabled on root + soham-admin
- Password policy set
- Hands-on: group `admins` (AdministratorAccess), user `soham-admin` + MFA, tested policy changes
- AWS CLI v2 installed on Windows
- Exam traps: user vs group vs role | managed vs inline policy | root vs IAM user
- Cost tools: Budgets = my fixed limit alert | Cost Explorer = spend graphs | Cost Anomaly Detection = ML finds unusual spend (auto-enabled, free)

## Dec 5, 2026 - Section 4 complete
- CLI hands-on: iam list-users, s3 ls, ec2 describe-regions
- CloudShell: lecture done, hands-on blocked (account verification pending)
- IAM Roles: created DemoRoleForEC2 (trusted entity EC2, IAMReadOnlyAccess)
- Security tools: Credentials Report downloaded, Access Advisor checked
- IAM best practices + summary, Section 4 quiz done

## Dec 6, 2026 - Sunday revision
- Reread 01-AWS-Basics-and-IAM.md
- Notebook set up: README, index, Sections 3-4 page (blue/red/green)
- Revision quiz (10 Qs, Sections 3-4): 10/10
- EC2 (Section 5 + launch) moved to Mon Dec 7

## Dec 7, 2026 - Section 5: EC2 + Week 1 build ✅
- Lectures: EC2 basics, user data, instance types, Security Groups, purchasing options
- Launched EC2 with user data installing httpd -> page loads on public IP
- SG test: removed port 80 -> timeout, added back -> loads (SG changes apply live)
- SSH from Windows (Git Bash) with EC2Tutorial.pem + EC2 Instance Connect
- Instance role: `aws iam list-users` inside EC2 works via DemoRoleForEC2 (no access keys on the instance)
- Week 1 build: installed Docker + git on Amazon Linux 2023, cloned repo, ran Mongo container + built `my-app:1.0` from Docker_Practice_Project, `--network host`, SG port 3000 from My IP -> profile app works in browser
- Instance stopped after

### Debugging lessons (red notebook)
1. `ENOENT /home/app/index.html` -> Dockerfile only does `COPY ./app`, index.html was outside app/. COPY only sees the path you give it; missing file shows up only at runtime
2. `EADDRINUSE :3000` -> old container `app` (profile-app image) still held port 3000. Check `docker ps -a` before blaming code
3. Blank page -> browser JS called `fetch('http://localhost:3000/...')`. Frontend JS runs in the browser, so localhost = my laptop. Fix: relative URLs (`/get-profile`)
- Repo fixes for 1 + 3: PR #15

## Dec 8, 2026 - Section 5 complete (office day)
- Maarek Section 5 (EC2 Fundamentals) quiz done -> Section 5 fully complete
- CloudShell still blocked: "account verification in progress" (since Dec 5). Retried, then opened AWS Support case (Account / verification): "Account verification pending for over 3 days, CloudShell blocked"
- Week 1 closed. Week 2 starts Wed Dec 9 with Section 6 (EC2 SAA level)
