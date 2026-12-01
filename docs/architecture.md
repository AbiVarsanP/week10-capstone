
# Capstone Architecture

## Deployment Workflow

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions CI]
    C --> D[Run Tests]
    D --> E[Build Docker Image]
    E --> F[Push Image to Amazon ECR]
    F --> G[Deploy Application]

    H[Terraform] --> I[AWS Infrastructure]
    I --> J[VPC and Subnets]
    I --> K[EC2 Auto Scaling Group]
    I --> L[Application Load Balancer]
    I --> M[Security Groups and IAM]

    G --> K
    F --> K
    K --> N[Running Application]
    L --> N
    N --> O[CloudWatch Monitoring]
    O --> P[Metrics, Logs and Alarms]
```
![Architecture](architecture.png)

## Architecture Components

- **GitHub:** Source code management.
- **GitHub Actions:** Continuous Integration.
- **Docker:** Application containerization.
- **Amazon ECR:** Container image storage.
- **Terraform:** AWS infrastructure provisioning.
- **Amazon VPC:** Network isolation.
- **EC2 Auto Scaling:** Application compute and scaling.
- **Application Load Balancer:** Incoming traffic distribution.
- **CloudWatch:** Monitoring and alerting.

## Expected Outcome

Build an automated cloud deployment workflow that tests application code, creates a Docker image, provisions AWS infrastructure using Terraform, deploys the application, and monitors its health using CloudWatch.
