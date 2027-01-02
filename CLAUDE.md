# Project 1: job-search-portal on AWS with Terraform

Part of Idriss's S2 semester. **Hub: `~/s2-journey`** (private repo `idrissrb/s2-journey`).
At the start of each session, read `~/s2-journey/CLAUDE.md` and this project's row in `~/s2-journey/projects.md`.

## What this project is
Production-grade deployment of the job-search-portal (an RT4 ML mini-project built with Fares) on AWS, with all
infrastructure written as code. Goal: the main CV project for February 2027 internship applications, and hands-on
prep for the AWS Solutions Architect – Associate exam. **Deadline: working and documented by 2027-02-01** (started 2027-01-02; light during S1 exams until Jan 11, full time after). Essential scope first, bonuses only if ahead.

## The app being deployed (lives elsewhere)
- Code: `~/Documents/machine_learning/job-search-portal` → GitHub `idrissrb/job-search-portal`. Co-owned with **Fares**
  (he owns scraping, DB, scheduler, portal; Idriss owns the ML part). Don't change app code without asking Idriss,
  and anything in Fares's area needs Fares's OK.
- One Docker image (`deploy/Dockerfile`): React (Vite) built in stage 1, served by FastAPI (`src.app.api:app`, port 8000)
  in stage 2. Health check: `/api/health`.
- Two processes from the same image: `portal` (uvicorn) and `scheduler` (`python -m src.scheduler`, scrapes several times a day).
- Storage today: **SQLite** file `data/jobs.db` + model file `models/classifier.joblib`.
- Currently runs on a home server via Docker Compose behind Tailscale (`deploy/compose.yaml`).

## Target architecture (draft, to be decided step by step in `docs/decisions/`)
- **Network:** VPC, public + private subnets in 2 AZs, ALB in public, tasks in private.
- **Compute:** ECS Fargate service for the portal; the scheduler as an ECS scheduled task (EventBridge).
- **Data:** open question, SQLite → RDS PostgreSQL (needs a change in `src/db.py`, Fares's area) vs keeping SQLite on EFS for v1.
- **Artifacts:** ECR for the image, S3 for the model file.
- **Security:** Secrets Manager, least-privilege IAM, GitHub Actions → AWS via **OIDC** (no stored keys), Trivy + Checkov in CI.
- **Ops:** CloudWatch logs, metrics and alarms; AWS Budgets alert; Terraform state in S3 with locking.
- **Optional:** frontend on S3 + CloudFront, custom domain + ACM certificate.

## How to work here
- **Teach before doing.** Idriss is learning Terraform and AWS: explain each new tool or AWS service simply before using it,
  tie it to the SAA exam when relevant, and make sure he can explain every file.
- **Small steps, each one leaves something that works** (and is destroyed with `terraform destroy` when not in use, to save money).
- **Cost first:** stay in the free tier where possible, set a budget alert before creating anything billable, and say the
  cost of a resource before creating it (NAT gateway, ALB and RDS cost money).
- After meaningful progress or a decision, update the hub: `projects.md` (status), `decisions.md` (why), the current
  `weekly/` note, and `learning/<tool>.md`. Commit and push the hub too.

## Status / next steps
1. AWS account basics: billing alert, IAM user/SSO, CLI profile, no root usage.
2. Terraform basics + remote state (S3 backend).
3. VPC module.
4. ECR + push the app image.
5. ECS Fargate + ALB, then the scheduler task.
6. Data decision (RDS vs EFS) and implementation.
7. CI/CD with GitHub Actions OIDC, then monitoring, then README + architecture diagram + demo video.
