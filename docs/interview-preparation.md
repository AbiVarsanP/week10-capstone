# Week 10 Capstone - Cloud and DevOps Interview Preparation

## Part 1: 30 Common Cloud and DevOps Interview Questions

### Cloud Computing and AWS

**1. What is cloud computing?**

Cloud computing provides computing resources such as servers, storage, databases, and networking over the internet on demand.

**2. What are the main cloud service models?**

- IaaS: Infrastructure as a Service.
- PaaS: Platform as a Service.
- SaaS: Software as a Service.

**3. What are the cloud deployment models?**

Public cloud, private cloud, hybrid cloud, and community cloud.

**4. What is AWS?**

Amazon Web Services is a cloud platform that provides services for computing, storage, networking, databases, security, and monitoring.

**5. What is Amazon EC2?**

EC2 provides virtual servers in AWS that can run applications and workloads.

**6. What is Amazon S3?**

S3 is an object storage service used to store files, images, backups, logs, and other data.

**7. What is a VPC?**

A Virtual Private Cloud is an isolated virtual network in AWS where we launch and manage cloud resources.

**8. What is the difference between a public and private subnet?**

A public subnet has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

**9. What is IAM?**

Identity and Access Management controls authentication and authorization for AWS resources using users, groups, roles, and policies.

**10. What is Auto Scaling?**

AWS Auto Scaling automatically adjusts the number of EC2 instances based on demand or configured scaling policies.

### Docker and Containers

**11. What is Docker?**

Docker is a platform used to package applications and their dependencies into portable containers.

**12. What is a Docker image?**

A Docker image is a read-only template used to create containers.

**13. What is a Docker container?**

A container is a running instance of a Docker image.

**14. What is a Dockerfile?**

A Dockerfile contains instructions for building a Docker image, such as the base image, dependencies, application files, and startup command.

**15. What is the difference between an image and a container?**

An image is the application template, while a container is the running instance created from that image.

### CI/CD and DevOps

**16. What is DevOps?**

DevOps is a culture and set of practices that bring development and operations teams together to deliver software faster and more reliably.

**17. What is CI/CD?**

Continuous Integration frequently integrates and tests code changes. Continuous Delivery or Deployment automates preparing or releasing software.

**18. What is GitHub Actions?**

GitHub Actions is an automation platform used to run workflows for building, testing, and deploying applications.

**19. What is a CI/CD pipeline?**

A CI/CD pipeline is an automated sequence of steps such as code checkout, testing, building, image publishing, and deployment.

**20. What is Amazon ECR?**

Elastic Container Registry is an AWS managed container image registry used to store and manage Docker images.

### Terraform and Kubernetes

**21. What is Infrastructure as Code (IaC)?**

IaC means managing and provisioning infrastructure using configuration files instead of manually creating resources.

**22. What is Terraform?**

Terraform is an Infrastructure as Code tool used to provision and manage infrastructure across cloud providers.

**23. What are the main Terraform commands?**

- `terraform init`: Initializes the working directory.
- `terraform validate`: Validates configuration.
- `terraform plan`: Previews infrastructure changes.
- `terraform apply`: Applies changes.
- `terraform destroy`: Removes managed infrastructure.

**24. What is Terraform state?**

Terraform state records the resources managed by Terraform and maps configuration to real infrastructure.

**25. What is Kubernetes?**

Kubernetes is a container orchestration platform used to deploy, scale, and manage containerized applications.

**26. What is a Kubernetes Pod?**

A Pod is the smallest deployable unit in Kubernetes and can contain one or more containers.

### Monitoring, Security, and Networking

**27. What is Amazon CloudWatch?**

CloudWatch is an AWS monitoring service used to collect metrics, logs, and events and create alarms.

**28. What is the difference between a Security Group and a Network ACL?**

A Security Group is a stateful firewall associated with network interfaces. A Network ACL is a stateless firewall applied at the subnet level.

**29. What is high availability?**

High availability means designing systems to remain accessible with minimal downtime, even when some components fail.

**30. How do you troubleshoot a failed CI/CD pipeline?**

I inspect workflow logs, identify the failed step, find the root cause, apply a fix, rerun the pipeline, and verify successful deployment.

---

## Part 2: System Design Walkthrough 1

# Highly Available AWS Web Application

### Requirement

Design a web application that remains available even if an individual server or Availability Zone experiences a failure.

### Architecture Components

- Route 53: DNS management.
- Application Load Balancer: Distributes incoming traffic.
- VPC: Provides network isolation.
- Public subnets: Host the load balancer.
- Private subnets: Host application servers.
- EC2 Auto Scaling Group: Maintains and scales application instances across multiple Availability Zones.
- Amazon RDS Multi-AZ: Provides database availability.
- CloudWatch: Monitors infrastructure and creates alarms.
- IAM: Controls access to AWS resources.

### Request Flow

1. Users access the application through its domain name.
2. Route 53 resolves the domain.
3. Traffic reaches the Application Load Balancer.
4. The load balancer forwards requests to healthy EC2 instances.
5. EC2 instances process requests and communicate with RDS.
6. CloudWatch monitors the application infrastructure.
7. Auto Scaling replaces unhealthy instances and adjusts capacity when required.

### Architecture Diagram

```text
             Users
               |
           Route 53
               |
       Application Load Balancer
          /             \
     AZ - 1             AZ - 2
        |                  |
    EC2 Instance       EC2 Instance
        |                  |
        +--------+---------+
                 |
            RDS Multi-AZ
                 |
          CloudWatch
```

### Security Considerations

- Use private subnets for application servers and databases.
- Allow HTTP/HTTPS traffic through appropriate security groups.
- Allow database access only from application servers.
- Use IAM roles instead of hardcoded AWS credentials.
- Enable encryption and backups.

### Interview Explanation

"I would design a highly available AWS application using an Application Load Balancer and an EC2 Auto Scaling Group across multiple Availability Zones. I would use RDS Multi-AZ for database availability and CloudWatch for monitoring. Security Groups, private subnets, and IAM roles would help secure the infrastructure."

---

## Part 3: System Design Walkthrough 2

# End-to-End Docker CI/CD Deployment

### Requirement

Design an automated pipeline that tests application code, builds a Docker image, stores it in Amazon ECR, and deploys it to AWS EC2.

### Architecture Components

- GitHub: Source code repository.
- GitHub Actions: CI/CD automation.
- Python and Flask: Application.
- Docker: Application containerization.
- Amazon ECR: Container image registry.
- Terraform: AWS infrastructure provisioning.
- AWS IAM OIDC: Secure authentication from GitHub Actions.
- Amazon EC2: Application hosting.
- Amazon CloudWatch: Monitoring and alarms.

### Pipeline Flow

1. Developer pushes code to GitHub.
2. GitHub Actions starts the workflow.
3. The workflow checks out the source code.
4. Automated tests are executed.
5. Docker builds the application image.
6. GitHub Actions authenticates to AWS using OIDC.
7. The Docker image is pushed to Amazon ECR with version tags.
8. EC2 pulls the image from ECR.
9. The container starts and serves application traffic.
10. CloudWatch monitors the EC2 instance.

### Architecture Diagram

```text
        Developer
            |
         GitHub
            |
      GitHub Actions
            |
       Run Tests
            |
      Docker Build
            |
        AWS OIDC
            |
        Amazon ECR
            |
        Amazon EC2
            |
      Docker Container
            |
       Application
            |
        CloudWatch
```

### Security Considerations

- Use OIDC instead of long-lived AWS access keys.
- Follow least-privilege IAM permissions.
- Store application secrets securely.
- Use ECR image scanning.
- Restrict EC2 security group access.
- Avoid committing Terraform state and credentials to GitHub.

### Troubleshooting Example

During my capstone project, I intentionally used an invalid Docker base image tag. The GitHub Actions pipeline failed because the image could not be found on Docker Hub. I inspected the workflow logs, identified the invalid tag, corrected the Dockerfile, and verified that the pipeline completed successfully.

### Interview Explanation

"I built an automated CI/CD pipeline using GitHub Actions and Docker. The workflow tests the application, builds a container image, and pushes it to Amazon ECR using secure AWS OIDC authentication. EC2 retrieves and runs the container, while CloudWatch monitors infrastructure health and performance."

---

## Final Key Learning

Cloud and DevOps engineers need to understand cloud infrastructure, networking, containers, CI/CD automation, Infrastructure as Code, security, monitoring, and troubleshooting. System design connects these concepts into complete, reliable deployment solutions.
