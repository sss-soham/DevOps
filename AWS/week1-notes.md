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
