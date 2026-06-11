# Docker Compose Multi-Container Application on AWS

## Project Overview

This project demonstrates a complete DevOps deployment pipeline using Docker Compose, AWS, and GitHub Actions.

The application consists of multiple containerized services deployed on Amazon EC2 and managed using Docker Compose. CI/CD automation is implemented through GitHub Actions, with Docker images stored in Amazon ECR.

---

## Architecture

![Architecture Diagram](screenshots/architecture-diagram.png)

### Architecture Flow

```text
GitHub
    │
    ▼
GitHub Actions
    ├── Push Docker Image
    ▼
Amazon ECR
    │
    ▼
EC2 Docker Host
    │
    ▼
Docker Compose Stack
    │
 ┌──┼─────────┬─────────┬──────────┐
 ▼  ▼         ▼         ▼          ▼
Nginx Flask  Redis    MySQL   Monitoring
                      │
                      ▼
               Docker Volume

Prometheus
     │
     ▼
Grafana
```

---

## Technologies Used

* AWS EC2
* Amazon ECR
* Docker
* Docker Compose
* GitHub Actions
* Nginx
* Flask
* MySQL
* Redis
* Prometheus
* Grafana
* Linux (Ubuntu)

---

## Architecture Components

### Nginx

Acts as a reverse proxy and routes incoming HTTP requests to the Flask application.

### Flask Application

Provides the backend application service.

### MySQL

Stores application data using persistent Docker volumes.

### Redis

Provides caching capabilities and fast in-memory data storage.

### Prometheus

Collects infrastructure and application metrics.

### Grafana

Visualizes metrics through dashboards and monitoring alerts.

---

## CI/CD Workflow

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── Build Docker Image
    ├── Push Image to Amazon ECR
    └── SSH Deploy to EC2
            │
            ▼
     Docker Compose Update
```

---

## Deployment Workflow

1. Developer pushes code to GitHub
2. GitHub Actions pipeline starts automatically
3. Docker image is built
4. Docker image is pushed to Amazon ECR
5. GitHub Actions connects to EC2 through SSH
6. EC2 pulls the latest image from ECR
7. Docker Compose redeploys the application
8. Application becomes available through Nginx

---

## Screenshots

### Architecture Diagram

![Architecture Diagram](screenshots/architecture-diagram.png)

### EC2 Instance

![EC2 Instance](screenshots/ec2-instance.png)

### Docker Compose Services

![Docker Compose](screenshots/docker-compose-ps.png)

### Flask Application

![Application](screenshots/flask-app.png)

### Amazon ECR Repository

![Amazon ECR](screenshots/ecr-repository.png)

### GitHub Actions Successful Deployment

![GitHub Actions](screenshots/github-actions-success.png)

### Prometheus Monitoring Dashboard

![Prometheus](screenshots/prometheus-dashboard.png)

### Grafana Dashboard

![Grafana](screenshots/grafana-dashboard.png)

---

## Project Structure

```text
docker-compose-project/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── nginx/
│   └── default.conf
│
├── prometheus/
│   └── prometheus.yml
│
├── screenshots/
│   ├── architecture-diagram.png
│   ├── ec2-instance.png
│   ├── docker-compose-ps.png
│   ├── flask-app.png
│   ├── ecr-repository.png
│   ├── github-actions-success.png
│   ├── prometheus-dashboard.png
│   └── grafana-dashboard.png
│
├── app.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

---

## Skills Demonstrated

* Docker Containerization
* Docker Compose Orchestration
* AWS EC2 Administration
* Amazon ECR Image Management
* GitHub Actions CI/CD
* Linux System Administration
* AWS Security Groups
* AWS Networking Fundamentals
* Route Tables and Internet Gateways
* Nginx Reverse Proxy Configuration
* MySQL Persistent Storage
* Redis Caching
* Monitoring and Observability
* Infrastructure Troubleshooting
* SSH-based Automated Deployments

---

## Challenges Solved During This Project

### AWS Route Table Blackhole

Encountered an SSH connectivity issue caused by a blackhole route in the VPC route table.

Solution:

* Created and attached an Internet Gateway
* Updated route table
* Restored public connectivity to EC2

### Docker Permission Issues

Encountered Docker socket permission errors.

Solution:

```bash
sudo usermod -aG docker ubuntu
```

### GitHub Actions SSH Deployment Timeout

Encountered SSH timeout from GitHub Actions.

Solution:

* Updated Security Group inbound rules
* Allowed SSH access for CI/CD testing
* Verified successful deployment workflow

---

## Future Improvements

* HTTPS with Let's Encrypt
* Custom Domain Name
* AWS Application Load Balancer (ALB)
* AWS ECS Migration
* Kubernetes Deployment (EKS)
* Terraform Infrastructure as Code
* CloudWatch Integration
* Blue/Green Deployments
* Multi-Environment Deployments (DEV/STAGING/PROD)

---

## Author

Kalkidan
