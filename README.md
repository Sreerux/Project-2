# CI/CD Pipeline for a Dockerized Java Web App on Amazon EKS (Jenkins → Docker → Kubernetes)

An automated CI/CD pipeline that builds a Java web application, containerizes it with Docker, publishes the image to Docker Hub, and deploys it to a Kubernetes cluster on Amazon EKS behind an AWS Load Balancer.

## Overview

A single Jenkins pipeline drives the full lifecycle:

1. Pull source code from GitHub
2. Build and package the app with Maven
3. Containerize the app with Docker
4. Push the image to Docker Hub
5. Deploy to Kubernetes (Amazon EKS), exposed via an AWS Elastic Load Balancer

## Architecture

```
GitHub (Sreerux/my-project-1, branch: main)
        │
        ▼
   Jenkins Server (EC2, c7i-flex.large)
   Git · Maven · Docker · AWS CLI · kubectl
        │
        ├─► Maven build (WAR)
        ├─► Docker build (Tomcat base + WAR)
        │
        ▼
   Docker Hub (docker.io/sreerx/maven-web-app)
        │
        ▼
   Amazon EKS Cluster (ap-south-1)
   2x worker nodes │ 2/2 pods Running
        │
        ▼
   AWS Elastic Load Balancer ── public access
```

## Infrastructure

| Component | Type | Role | Details |
|-----------|------|------|---------|
| Jenkins Server | EC2 (c7i-flex.large) | CI/CD orchestration | Git, Maven, Docker, AWS CLI, kubectl |
| Amazon EKS Cluster | Managed Kubernetes | Container orchestration | Region `ap-south-1`, Kubernetes v1.34.9-eks |
| EKS Worker Nodes | 2x EC2 (c7i-flex.large) | Run application pods | `mavenwebappdeployment`: 2/2 pods Running |
| Docker Hub | Container registry | Stores built images | `docker.io/sreerx/maven-web-app` |

## Tech Stack

- **CI/CD:** Jenkins (Declarative Pipeline)
- **Build:** Apache Maven — `org.scopeindia:01-maven-web-app:3.0-RELEASE` (WAR)
- **Container:** Docker, base image `tomcat:latest`
- **Registry:** Docker Hub
- **Orchestration:** Kubernetes on Amazon EKS
- **Exposure:** Kubernetes `LoadBalancer` Service → AWS ELB

## Pipeline Stages

| # | Stage | Description |
|---|-------|-------------|
| 1 | Tool Install | Resolves JDK21 and Maven3 |
| 2 | Clean Workspace | `cleanWs()` |
| 3 | Clone GitHub Repository | Checks out `main` branch |
| 4 | Verify Source Code | `pwd`, `ls -la` sanity check |
| 5 | Maven Build | `mvn clean package` |
| 6 | Verify WAR File | Confirms `target/maven-web-app.war` |
| 7 | Archive WAR | Archives with fingerprint |
| 8 | Build Docker Image | Tags with build number and `latest` |
| 9 | Docker Login | Authenticates via `withCredentials` (password via stdin) |
| 10 | Push Docker Image | Pushes both tags to Docker Hub |
| 11 | Deploy to Kubernetes | `kubectl apply` + rollout status check |

## Dockerfile

```dockerfile
FROM tomcat:latest
EXPOSE 8080
COPY target/maven-web-app.war /usr/local/tomcat/webapps/maven-web-app.war
```

## Kubernetes Resources

- **Deployment** `mavenwebappdeployment` — 2 replicas, image `sreerx/maven-web-app:latest`, container port `8080`
- **Service** `mavenwebappsvc` — type `LoadBalancer`, port `80` → target port `8080`

## Jenkins Configuration

**Credentials:**
| ID | Purpose |
|----|---------|
| `dockerhub-creds` | Docker Hub username/token, used in Docker Login stage |
| `aws-creds` | AWS access key/secret, used in Deploy to Kubernetes stage |

**Prerequisites:**
- kubeconfig for the EKS cluster placed at `/var/lib/jenkins/.kube/config`
- IAM permissions for the Jenkins AWS credentials to interact with the EKS cluster

## Getting Started

1. Provision an EC2 instance for Jenkins with Git, Maven, Docker, AWS CLI, and kubectl installed.
2. Create the Amazon EKS cluster and point the Jenkins server's kubeconfig at it.
3. Add `dockerhub-creds` and `aws-creds` credentials in Jenkins.
4. Ensure the repo root contains a `pom.xml`, `Dockerfile`, and `k8s-deploy.yml`.
5. Create a Jenkins Pipeline job pointing at this repository.
6. Run the build — the app deploys to EKS and becomes reachable via the ELB URL.

## Verified Result

Build #22 finished with `Finished: SUCCESS`. Console output confirmed:
```
deployment "mavenwebappdeployment" successfully rolled out
```
2/2 pods Running, service reachable at:
```
http://<elb-address>.ap-south-1.elb.amazonaws.com/maven-web-app/
```

## Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Docker Hub authentication failure | Incorrect/expired token | Regenerated token, updated Jenkins credential |
| kubectl can't reach cluster | `KUBECONFIG` not exported / kubeconfig not generated | Re-ran `aws eks update-kubeconfig` |
| IAM permission gaps | AWS credentials lacked EKS access | Attached correct IAM policy / cluster access entry |

## References

- [Jenkins](https://www.jenkins.io/download/) · [Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Apache Maven](https://maven.apache.org/download.cgi)
- [Docker Engine](https://docs.docker.com/engine/install/)
- [Amazon EKS](https://aws.amazon.com/eks/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
- [AWS CLI](https://aws.amazon.com/cli/)

---
*Internship project — Scope India, Thiruvananthapuram (Jan – Jul 2026)*
