# job-portal-aws

Infrastructure as code (Terraform) to run the [job-search-portal](https://github.com/idrissrb/job-search-portal),
a portal of Tunisian job offers classified by machine learning, on AWS in a production-grade way.

> 🚧 Work in progress (January–February 2027).

## Planned architecture
- **Networking:** VPC across 2 availability zones, public and private subnets, Application Load Balancer
- **Compute:** ECS Fargate (portal service + scheduled scraping task via EventBridge)
- **Storage:** Amazon ECR (images), S3 (ML model), database to be decided (RDS PostgreSQL or EFS)
- **Security:** IAM least privilege, Secrets Manager, GitHub Actions → AWS with OIDC (no long-lived keys), Trivy & Checkov scans
- **Observability:** CloudWatch logs, metrics, alarms; AWS Budgets
- **State:** Terraform remote state in S3

An architecture diagram, setup guide and cost breakdown will be added as the project progresses.
