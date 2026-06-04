# cloud-engineering-portfolio# Cloud Engineering Portfolio

Welcome to my Cloud Engineering portfolio. This repository contains five production-ready, modular cloud architectures designed using industry-standard **Infrastructure as Code (IaC)** and **DevSecOps** best practices. 

Every resource in this repository is fully automated via code—**zero configurations were made using manual cloud consoles.**

## 🛠️ Core Skills Demonstrated
*   **Infrastructure as Code:** Terraform
*   **CI/CD Automation:** GitHub Actions
*   **Scripting & Automation:** Python (Boto3 / Azure SDK)
*   **Networking & Security:** Custom VPCs, isolated subnets, Least-Privilege IAM, CDNs with SSL/TLS
*   **Containerization:** Docker, Container Registries

---

## 📂 Repository Projects

### 1. Serverless Cloud Resume (Frontend & CDN)
*   **Cloud Provider:** AWS
*   **Core Services:** S3, CloudFront, Route 53, ACM, GitHub Actions
*   **Description:** A globally distributed, highly available static website secured via SSL/TLS and automated via a continuous deployment pipeline.
*   *Link to Project Folder:* [./project1-static-website](./project1-static-website)

### 2. Automated Cloud Janitor (Python & Serverless)
*   **Cloud Provider:** Azure
*   **Core Services:** Azure Functions, Azure Monitor, Storage Accounts, Azure SDK for Python
*   **Description:** An event-driven Python script running on a cron schedule to audit, clean up unattached resources, and optimize cloud spending.
*   *Link to Project Folder:* [./project2-automated-backups](./project2-automated-backups)

### 3. Secure High-Availability Three-Tier Network
*   **Cloud Provider:** AWS
*   **Core Services:** VPC, EC2, Application Load Balancer (ALB), RDS, Security Groups
*   **Description:** A highly secure network blueprint that completely isolates application backends and databases from public web access.
*   *Link to Project Folder:* [./project3-three-tier-vpc](./project3-three-tier-vpc)

### 4. Containerized App with Automated CI/CD
*   **Cloud Provider:** AWS / Azure
*   **Core Services:** Docker, ECR/ACR, ECS/Container Instances, GitHub Actions
*   **Description:** A containerized microservice automatically built, tested, and deployed to a managed container runtime environment.
*   *Link to Project Folder:* [./project4-containerized-app](./project4-containerized-app)

### 5. Enterprise IAM Governance & Drift Detection
*   **Cloud Provider:** AWS / Azure
*   **Core Services:** AWS Organizations, SCPs / Azure Blueprints, Custom Policies
*   **Description:** Policy-as-Code governance templates enforcing multi-factor authentication (MFA) and data encryption guardrails.
*   *Link to Project Folder:* [./project5-iam-governance](./project5-iam-governance)

---

## 🚀 How to Use This Repo
1. Install **Terraform** and the **AWS/Azure CLI**.
2. Configure your local cloud credentials.
3. Navigate to any project folder and run:
   ```bash
   terraform init
   terraform apply
   ```
# Project 1: Serverless Cloud Resume

## 🌐 Live Verification
* **Live Demo URL:** [https://cloudfront.net](https://cloudfront.net)

## 🏗️ Architecture Diagram
![Project 1 Blueprint](./architecture-diagram.png)

## 🛠️ Verification Steps
1. The S3 bucket permissions explicitly block 100% of public internet access.
2. Attempting to access the S3 bucket directly results in a `403 Access Denied` error.
3. Accessing the CloudFront CDN URL successfully establishes a secure HTTPS connection and renders the frontend resume asset.

