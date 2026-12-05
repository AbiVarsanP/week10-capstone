
# Cloud-Based Application Deployment Using AWS, Docker, Terraform and GitHub Actions

A practical Cloud and DevOps project demonstrating application containerization, automated testing, CI/CD, Infrastructure as Code, AWS integration and container monitoring.

## Project Overview

This project deploys a Python Flask application using Docker and AWS infrastructure. GitHub Actions automates application testing, Docker image creation and publishing to Amazon Elastic Container Registry (ECR).

Terraform is used to define the AWS infrastructure, while Docker health checks help monitor application availability.

## Objectives

- Develop and containerize a Flask application.
- Automate application testing using Python unittest.
- Build a CI/CD pipeline using GitHub Actions.
- Configure secure AWS authentication using OpenID Connect (OIDC).
- Define AWS infrastructure using Terraform.
- Publish Docker images to Amazon ECR.
- Deploy containers on Amazon EC2.
- Apply container security and health monitoring practices.

## Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   +--> Install Dependencies
   |
   +--> Run Automated Tests
   |
   +--> Authenticate with AWS using OIDC
   |
   +--> Build Docker Image
   |
   v
Amazon ECR
   |
   v
Amazon EC2
   |
   v
Flask Application
   |
   v
Docker Health Check

Terraform --> AWS Infrastructure
CloudWatch --> EC2 Monitoring and Alarms
```

**Deployment note:** The CI/CD workflow builds and pushes images to ECR. The current Terraform EC2 user-data configuration pulls the image during instance initialization. Automatic redeployment of an already-running EC2 container after a new image push is not implemented.

## Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Compute | Amazon EC2 |
| Networking | Amazon VPC, Subnets, Internet Gateway |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Authentication | AWS IAM OIDC |
| Monitoring | Amazon CloudWatch |
| Application | Python, Flask |
| Testing | Python unittest |

## Project Features

- Flask application with home, health and readiness endpoints.
- Docker container running as a non-root user.
- Docker health checks for application monitoring.
- Automated endpoint tests integrated into GitHub Actions.
- AWS authentication through OIDC instead of long-lived AWS access keys.
- Docker image tagging using Git commit SHA and `latest`.
- Terraform configuration for AWS infrastructure.
- CloudWatch monitoring configuration.
- Docker build-context optimization using `.dockerignore`.
- CI/CD failure simulation and troubleshooting documentation.

## Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Returns application information and version |
| `/health` | Reports application health |
| `/ready` | Reports application readiness |

## Repository Structure

```text
week10-capstone/
├── .github/
│   └── workflows/
│       └── docker-ecr.yml
├── docs/
│   ├── architecture.md
│   ├── architecture.png
│   ├── interview-preparation.md
│   ├── testing-and-validation.md
│   └── troubleshooting.md
├── screenshot/
├── terraform/
│   ├── main.tf
│   └── .terraform.lock.hcl
├── tests/
│   └── test_app.py
├── app.py
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
python app.py
```

Open these endpoints:

```text
http://127.0.0.1:5000/
http://127.0.0.1:5000/health
http://127.0.0.1:5000/ready
```

## Run Automated Tests

```bash
python -m unittest discover -s tests -v
```

**Verified result:** 3 application tests passed.

## Build and Run with Docker

Build the image:

```bash
docker build -t week10-capstone:v1.2 .
```

Run the container:

```bash
docker run -d --name week10-capstone-test -p 5000:5000 week10-capstone:v1.2
```

Check container health:

```bash
docker ps
docker inspect --format='{{.State.Health.Status}}' week10-capstone-test
```

Stop and remove the test container:

```bash
docker stop week10-capstone-test
docker rm week10-capstone-test
```

## Testing and Validation

The project was tested through:

- Three automated Flask endpoint tests.
- Docker container startup and health checks.
- Application failure and recovery testing.
- Non-root user verification.
- Docker resource monitoring.
- Docker build-context optimization.
- GitHub Actions CI/CD execution.

The v1.2 Docker image was tested locally. The build context measured 591 bytes, while the image disk usage remained 198 MB.

Detailed results are available in [Testing and Validation](docs/testing-and-validation.md).

## Troubleshooting

A CI/CD Docker build failure was intentionally simulated using an invalid Python base image tag. The issue was identified from GitHub Actions logs, corrected and successfully verified.

See [Troubleshooting Report](docs/troubleshooting.md).

## Security Practices

- AWS authentication through GitHub Actions OIDC.
- No long-lived AWS access keys stored in the workflow.
- Docker application runs as a non-root user.
- Terraform state and plan files excluded from Git.
- Docker build context excludes unnecessary files.
- EC2 access is designed around AWS Systems Manager rather than public SSH access.

**Production improvements:** HTTPS/TLS, tighter network egress rules, centralized secrets management and automated deployment updates should be considered before production use.

## Infrastructure and Cost Management

Terraform configuration was formatted and validated, and an infrastructure plan was reviewed without applying it during this project phase.

Previously created temporary AWS infrastructure was destroyed after testing to avoid unnecessary costs. No Terraform-managed infrastructure is currently deployed by this project.

## Project Limitations

- No load or stress testing was performed.
- Docker resource measurements represent idle-state observations.
- CI/CD publishes images to ECR but does not automatically redeploy existing EC2 containers.
- HTTPS/TLS is not configured in the current deployment design.

## Architecture and Implementation Evidence

### Architecture Diagram

![Project Architecture](docs/architecture.png)

### AWS and CI/CD Screenshots

The following screenshots document the AWS configuration and implementation:

| Evidence | Screenshot |
|---|---|
| AWS OIDC role ARN variable | [View screenshot](screenshot/AWS-ARN-variable.png) |
| IAM OIDC configuration | [View screenshot](screenshot/iam-oidc-configuration.png) |
| GitHub identity provider | [View screenshot](screenshot/identity-provider-to-connect-github-aws.png) |
| IAM ECR policy | [View screenshot](screenshot/iam-policy-for-ecr.png) |
| IAM roles | [View screenshot](screenshot/iam-roles-for-ecr.png) |
| Amazon ECR repository | [View screenshot](screenshot/ecr-repository.png) |
| EC2 application instance | [View screenshot](screenshot/ec2-instance-for-app.png) |
| CloudWatch alarms | [View screenshot](screenshot/cloudwatch-alarms.png) |
| OIDC troubleshooting | [View screenshot](screenshot/OIDC-connection-error.png) |
| Docker build troubleshooting | [View screenshot](screenshot/troubleshoot-build.png) |

## Key Learnings

- Building and testing containerized applications.
- Automating CI/CD workflows.
- Integrating GitHub Actions with AWS using OIDC.
- Defining cloud infrastructure using Terraform.
- Monitoring Docker containers and AWS resources.
- Troubleshooting build failures and validating recovery.
- Applying security and cost-management practices.

## Author

**Abi Varsan P**

GitHub: https://github.com/AbiVarsanP

## Project Repository

https://github.com/AbiVarsanP/week10-capstone
