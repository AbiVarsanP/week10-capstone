# Cloud Learning Capstone - Architecture

## 1. Project Overview

This project demonstrates an automated cloud deployment pipeline using Flask, Docker, GitHub Actions, Amazon ECR, Terraform and AWS EC2.

The application is packaged as a Docker image, published to Amazon ECR through GitHub Actions, and deployed on an EC2 instance inside a custom VPC.

## 2. Application Deployment Workflow

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Configure AWS Credentials using OIDC]
    D --> E[Login to Amazon ECR]
    E --> F[Build Docker Image]
    F --> G[Tag with Commit SHA and latest]
    G --> H[Push Image to Amazon ECR]
    H --> I[EC2 pulls Docker Image]
    I --> J[Run Flask Container]
    J --> K[Running Application]
```

## 3. AWS Infrastructure Architecture

```mermaid
flowchart TD
    U[Internet Users] -->|HTTP Port 80| IGW[Internet Gateway]
    IGW --> RT[Public Route Table]
    RT --> PS[Public Subnet 10.0.1.0/24]

    subgraph VPC[AWS VPC 10.0.0.0/16]
        PS --> SG[Application Security Group]
        SG --> EC2[EC2 t3.micro]
        EC2 --> Docker[Docker Engine]
        Docker --> App[Flask Application]
        IAM[EC2 IAM Instance Profile] --> EC2
        ECR[Amazon ECR] -->|Image Pull| EC2
    end

    GH[GitHub Actions] -->|OIDC Authentication| AWSIAM[AWS IAM Role]
    AWSIAM -->|Push Permission| ECR
    CW[CloudWatch] -.->|Monitoring| EC2
```

## 4. Architecture Components

| Component | Purpose |
|---|---|
| GitHub | Source code management |
| GitHub Actions | Automates Docker image publishing |
| OIDC | Secure GitHub-to-AWS authentication |
| Docker | Application containerization |
| Amazon ECR | Stores Docker images |
| Terraform | Infrastructure as Code |
| Amazon VPC | Network isolation |
| Public Subnet | Hosts the EC2 instance |
| Internet Gateway | Provides internet connectivity |
| Security Group | Controls inbound and outbound traffic |
| Amazon EC2 | Runs the containerized application |
| IAM Instance Profile | Allows EC2 to access ECR and SSM |
| CloudWatch | Monitoring and alarms |

## 5. Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns application information |
| `/health` | Returns application health status |

## 6. Security Decisions

- GitHub Actions authenticates to AWS using OIDC instead of storing long-lived AWS access keys.
- EC2 uses an IAM instance profile to access ECR and Systems Manager.
- Security groups control application network access.
- Terraform state files and environment secrets must not be committed to GitHub.
- HTTPS should be configured before treating the public application as production-ready.

## 7. Deployment Considerations

- The current Terraform configuration provisions one EC2 instance, not an Auto Scaling Group.
- The current application security group permits HTTP traffic on port 80.
- The GitHub Actions workflow publishes both commit-SHA and `latest` image tags.
- EC2 user data pulls the `latest` image during instance initialization.
- A new ECR image does not automatically update an already-running EC2 container unless a deployment step is executed.
- CloudWatch monitoring and alarm resources should be verified separately before claiming they are managed by Terraform.

## 8. Expected Outcome

The project demonstrates an automated Docker image publishing workflow and an AWS-based application deployment architecture. It combines application development, containerization, infrastructure provisioning, identity management, deployment automation and monitoring concepts.
