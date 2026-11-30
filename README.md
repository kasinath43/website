
cd ~/Capstone-Project-2/website

cat > README.md <<'EOF'
# Intellipaat DevOps Capstone Project – Project 2

## 1. Project Overview

This project demonstrates a DevOps workflow for building, testing, deploying, and managing a website using DevOps tools and AWS services.

## 2. Technologies Used

- Git and GitHub – Version control
- Docker – Containerization
- Docker Hub – Container image repository
- Jenkins – CI/CD automation
- Kubernetes (Kind) – Container orchestration
- AWS CodeBuild – Automated builds
- Terraform – Infrastructure as Code
- Ansible – Configuration management
- AWS EC2 – Cloud hosting

## 3. Git and GitHub

- Maintained project source code in GitHub.
- Used the master branch.
- Configured monthly release automation for the 25th of each month.

## 4. Docker

- Created a Dockerfile for the website.
- Built a custom Docker image.
- Published the image to Docker Hub.

Docker Hub image: `kasinath46/intellipaat-website:v1`

## 5. Jenkins

- Configured Jenkins using Docker.
- Created a pipeline with Build, Test, and Production stages.
- Verified successful pipeline execution.

## 6. Kubernetes

- Created a local Kubernetes cluster using Kind.
- Deployed the website with two replicas.
- Exposed the website through NodePort 30008.

Local website: http://localhost:30008

## 7. AWS CodeBuild

- Created an AWS CodeBuild project.
- Connected the GitHub repository.
- Configured a GitHub webhook to trigger builds after pushes.
- Verified successful build execution.

Note: CodeBuild builds the Docker image. Automatic publishing from CodeBuild to Docker Hub is not configured yet.

## 8. Terraform

- Created an AWS VPC and public subnet.
- Configured an Internet Gateway and route table.
- Created a security group.
- Provisioned an EC2 instance.
- Configured Terraform outputs for the instance ID and public IP.

## 9. Ansible

- Created playbooks to install and configure Apache.
- Connected Ansible to AWS EC2 using SSH.
- Installed and started Apache remotely.
- Deployed the website homepage.
- Verified successful HTTP 200 OK response.

## 10. AWS EC2 Website

The website is hosted on the provisioned AWS EC2 instance. Its public IP is available from the Terraform output `instance_public_ip`.

## 11. Repository Structure

```text
website/
├── .github/
│   └── workflows/
├── ansible/
│   ├── inventory.ini.example
│   ├── setup.yml
│   └── setup-ec2.yml
├── terraform/
├── Dockerfile
├── Jenkinsfile
├── Jenkinsfile-build
├── Jenkinsfile-prod
├── buildspec.yml
├── deployment.yaml
├── service.yaml
├── kind-config.yaml
└── README.md
```

## 12. Conclusion

This project demonstrates practical implementation of source control, CI/CD, containerization, Kubernetes orchestration, AWS infrastructure provisioning, and configuration management.
