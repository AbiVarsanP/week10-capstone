# AWS Cloud Deployment & CI/CD Automation Capstone

An end-to-end Cloud and DevOps project demonstrating containerization, CI/CD automation, Infrastructure as Code, AWS deployment, and monitoring.

## Architecture

GitHub → GitHub Actions → Docker → Amazon ECR → AWS EC2 → CloudWatch

Infrastructure is provisioned using Terraform.

## Technologies Used

- **Cloud:** AWS (EC2, VPC, IAM, ECR, CloudWatch)
- **Containers:** Docker
- **Infrastructure as Code:** Terraform
- **CI/CD:** GitHub Actions
- **Authentication:** AWS IAM OIDC
- **Application:** Python, Flask

## Project Implementation

1. Developed a Flask application with home and health-check endpoints.
2. Created a Docker image and tested it locally.
3. Configured GitHub Actions to build and push Docker images to Amazon ECR.
4. Implemented secure AWS authentication using GitHub Actions OIDC.
5. Provisioned AWS infrastructure using Terraform.
6. Deployed the containerized application on an EC2 instance.
7. Configured CloudWatch CPU utilization and EC2 status-check alarms.
8. Practiced CI/CD troubleshooting by intentionally introducing and fixing a Docker build failure.

## Verification

- Application health endpoint returned `healthy`.
- Main application endpoint returned the expected response.
- GitHub Actions successfully built and pushed Docker images to ECR.
- CloudWatch alarms were verified in the OK state.

## Cleanup

Temporary Terraform-managed infrastructure was destroyed after testing to avoid unnecessary AWS costs. The ECR repository and IAM resources were retained.

## Key Learnings

- Automating infrastructure provisioning with Terraform.
- Building CI/CD pipelines using GitHub Actions.
- Secure AWS authentication using OIDC.
- Deploying Docker containers on EC2.
- Monitoring AWS resources with CloudWatch.
- Troubleshooting real CI/CD pipeline failures.

## Author

**AbiVarsan**

[GitHub Profile](https://github.com/AbiVarsanP)
