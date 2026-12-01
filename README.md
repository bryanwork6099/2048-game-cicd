# 2048 Game — Automated CI/CD Deployment on AWS

A cloud deployment and DevOps portfolio project demonstrating how to containerize a web application and automate its build and deployment using AWS CI/CD services.

The project deploys a customized 2048 puzzle game using Docker, Amazon ECR, AWS CodeBuild, AWS CodePipeline, and Amazon ECS with AWS Fargate.

## Project Overview

This project demonstrates an end-to-end CI/CD workflow in which changes pushed to GitHub automatically trigger a pipeline that builds a Docker image, publishes it to Amazon ECR, and deploys the updated application to Amazon ECS.

The application uses a customized 2048 game interface featuring dark and light themes, score tracking, undo functionality, restart controls, keyboard navigation, and mobile swipe support.

**Project Status:** Successfully deployed and tested.

## Architecture

### AWS Architecture Diagram

```mermaid
flowchart TD
    A[Developer] -->|Push source code| B[GitHub Repository]
    B -->|Source integration| C[AWS CodePipeline]
    C --> D[AWS CodeBuild]
    D -->|Build Docker image| E[Amazon ECR]
    D -->|Build artifact| F[Amazon S3]
    C -->|Deploy image| G[Amazon ECS]
    G --> H[AWS Fargate]
    H --> I[2048 Game Container]
    I --> J[Amazon VPC]
    J --> K[Public Internet Access]
    L[AWS CloudWatch Logs] -.-> D
    L -.-> G
```

### Deployment Workflow

1. Developer updates the application source code.
2. Changes are committed and pushed to the GitHub repository.
3. AWS CodePipeline retrieves the latest source code.
4. AWS CodeBuild builds the Docker image.
5. The Docker image is tagged using the Git commit SHA.
6. The image is pushed to Amazon Elastic Container Registry (ECR).
7. CodeBuild generates an `imagedefinitions.json` deployment artifact.
8. CodePipeline deploys the new image to Amazon ECS.
9. Amazon ECS replaces the running application container using AWS Fargate.
10. The updated application becomes accessible through the ECS task's public IP address.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon ECS | Container orchestration |
| AWS Fargate | Serverless container compute |
| Amazon ECR | Docker image repository |
| AWS CodePipeline | Automated CI/CD orchestration |
| AWS CodeBuild | Docker image build and publishing |
| Amazon S3 | Pipeline artifact storage |
| AWS IAM | Roles and permissions management |
| Amazon VPC | Network isolation and connectivity |
| Amazon EC2 Security Groups | Network traffic control |
| Amazon CloudWatch | Build and container logging |

**External Services and Technologies**

- GitHub — Source code management
- Docker — Application containerization
- Nginx — Web server
- HTML, CSS, and JavaScript — Application development

## Application Features

- Modern responsive 2048 game interface.
- Dark and light theme support.
- Keyboard arrow-key controls.
- Mobile swipe controls.
- Score tracking.
- Best-score persistence using browser local storage.
- Undo functionality.
- New game and restart controls.
- Win and game-over notifications.
- Optional sound effects.

## Repository Structure

```text
2048-game-cicd/
│
├── Dockerfile
├── index.html
├── buildspec.yml
├── README.md
├── task-definition-template.json
│
└── infrastructure/
    ├── codebuild/
    │   ├── codebuild-policy.json
    │   ├── codebuild-project.json
    │   ├── codebuild-s3-policy.json
    │   └── codebuild-trust-policy.json
    │
    ├── codepipeline/
    │   ├── codepipeline-policy.json
    │   ├── codepipeline-trust-policy.json
    │   └── pipeline.json
    │
    └── ecs/
        └── task-definition.json
```

## CI/CD Configuration

### Source Stage

- Provider: GitHub through AWS CodeConnections
- Repository: `bryanwork6099/2048-game-cicd`
- Branch: `main`
- Change detection: Enabled

### Build Stage

AWS CodeBuild performs the following operations:

- Authenticates with Amazon ECR.
- Builds the Docker image.
- Tags the image using the source commit SHA.
- Pushes the image to the ECR repository.
- Generates `imagedefinitions.json` for the ECS deployment stage.

### Deploy Stage

AWS CodePipeline uses the Amazon ECS deployment provider to update the ECS service with the newly built container image.

The ECS service runs the application using AWS Fargate.

## Deployment Environment

| Configuration | Value |
|---|---|
| AWS Region | ap-southeast-1 |
| ECS Cluster | 2048-game-cluster |
| ECS Service | 2048-game-service |
| Task Definition Family | 2048-game-task |
| ECR Repository | 2048-game |
| CodeBuild Project | 2048-game-build |
| CodePipeline | 2048-game-pipeline |
| Container Name | game-container |
| Container Port | 80 |
| Container Runtime | AWS Fargate |
| Task CPU | 256 |
| Task Memory | 512 MiB |
| Desired Task Count | 1 |

## Deployment Validation

The project was successfully deployed and validated through the following checks:

| Validation | Result |
|---|---|
| GitHub source integration | Successful |
| CodePipeline source stage | Successful |
| CodeBuild Docker image build | Successful |
| ECR image publishing | Successful |
| ECS deployment stage | Successful |
| ECS task status | RUNNING |
| Updated container image | `fab487d` |
| Web application accessibility | Successful |
| Keyboard controls | Passed |
| Undo functionality | Passed |
| Light/dark theme toggle | Passed |
| Score tracking | Passed |

The final deployment used the Docker image tagged with Git commit `fab487d`.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Containerizing a web application using Docker.
- Managing and publishing container images with Amazon ECR.
- Building automated CI/CD workflows with AWS CodePipeline and CodeBuild.
- Integrating GitHub source control with AWS CodeConnections.
- Deploying containerized applications using Amazon ECS and AWS Fargate.
- Configuring IAM roles and least-privilege permissions for CI/CD operations.
- Managing pipeline artifacts using Amazon S3.
- Troubleshooting deployment and container image version issues.
- Validating application deployments through AWS CLI and browser testing.

## Future Improvements

Potential enhancements include:

- Deploying the application behind an Application Load Balancer.
- Configuring a custom domain and HTTPS using AWS Certificate Manager.
- Implementing Amazon CloudFront for content delivery.
- Adding automated application testing to the CI/CD pipeline.
- Implementing blue/green deployment strategies.
- Integrating security scanning for container images.

## Repository

GitHub: https://github.com/bryanwork6099/2048-game-cicd

---

**Disclaimer:** This project is intended for educational and portfolio demonstration purposes. The current deployment uses a publicly accessible ECS task IP address and HTTP. Additional networking, availability, and security controls would be recommended before production use.

## Project Screenshots

The following screenshots provide visual evidence of the deployed application, source code repository, CI/CD pipeline, container image publishing, and ECS deployment.

### 1. Application and Gameplay

**Deployed 2048 Application**

![Deployed 2048 Application](screenshots/01-application.png)

**Gameplay and Features**

![2048 Gameplay](screenshots/02-gameplay.png)

### 2. Source Code Repository

**GitHub Repository**

![GitHub Repository](screenshots/03-github-repository.png)

### 3. CI/CD Pipeline

**AWS CodePipeline — Source, Build, and Deploy**

![AWS CodePipeline](screenshots/04-codepipeline.png)

**AWS CodeBuild — Docker Image Build**

![AWS CodeBuild](screenshots/05-codebuild.png)

### 4. Container Image Management

**Amazon ECR — Published Docker Image**

![Amazon ECR Image](screenshots/06-ecr-image.png)

### 5. Container Deployment

**Amazon ECS Cluster**

![Amazon ECS Cluster](screenshots/07-ecs-cluster.png)

**Amazon ECS Service**

![Amazon ECS Service](screenshots/08-ecs-service.png)

**Amazon ECS Running Task**

![Amazon ECS Running Task](screenshots/09-ecs-running-task.png)