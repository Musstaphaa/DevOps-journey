# Cloud Infrastructure & CI/CD Automation Lab

Hands-on infrastructure automation, containerization, and CI/CD lab demonstrating how a multi-tier Python (Flask) + PostgreSQL application moves from local Docker containers to an automated, observable deployment on **AWS EKS** using **Terraform**, **Docker**, **Ansible**, **Jenkins**, **GitHub Actions**, and **Prometheus/Grafana**.

![AWS](https://img.shields.io/badge/AWS-VPC_%26_EKS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Config_Mgmt-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Workflows-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus_%26_Grafana-Observability-E6522C?style=flat-square&logo=prometheus&logoColor=white)

---

## Architecture & Pipeline Overview

```mermaid
flowchart LR
    Dev[Git Push] --> GH[GitHub Repo]
    GH --> GHA[GitHub Actions\nCI & Telegram Notify]
    GH --> J[Jenkins Pipeline\nCheckout · Build · Push · Deploy]
    J --> DH[DockerHub\nmusstapha1/nanobanana-app]
    TF[Terraform IaC\nVPC · Subnets · IAM · EKS] --> EKS
    DH --> EKS[AWS EKS Cluster]
    subgraph EKS [AWS EKS Production Namespace]
        ELB[AWS LoadBalancer / ELB] --> App[Flask App Pod]
        App --> DB[PostgreSQL Pod]
        DB --> PVC[EBS Persistent Volume]
        Prom[Prometheus & Grafana\nkube-prometheus-stack] -.-> App
        Prom -.-> DB
    end
```

---

## Repository Structure

This repository is organized into progressive infrastructure modules culminating in the end-to-end EKS deployment in `08-Final-Project/`:

| Path | Scope | Key Files |
| :--- | :--- | :--- |
| [`.github/workflows/`](.github/workflows) | Automated CI checks & Telegram build notifications | `my-first-ci.yml`, `telegram-notify.yml` |
| [`01-Linux-Bash-Scripting/`](01-Linux-Bash-Scripting) | Linux shell scripting & automated log analysis | `log-analyzer/project.sh`, `check.sh` |
| [`02-Docker-Containers/`](02-Docker-Containers) | Containerization fundamentals & static web serving | `index.html` |
| [`03-AWS-Terraform-Basics/`](03-AWS-Terraform-Basics) | AWS VPC, subnets, IAM roles, security groups & EKS IaC | `main.tf`, `variables.tf`, `output.tf` |
| [`04-CI-CD-Jenkins/`](04-CI-CD-Jenkins) | Custom Jenkins container setup & pipeline foundation | `Dockerfile`, `index.html` |
| [`05-Ansible-Configuration/`](05-Ansible-Configuration) | Configuration management & Nginx provisioning playbooks | `inventory.ini`, `first-playbook.yml`, `nginx-playbook.yml` |
| [`06-Kubernetes-Basics/`](06-Kubernetes-Basics) | Kubernetes core manifests & service exposure | `nginx-app.yaml` |
| [`07-Monitoring-Grafana/`](07-Monitoring-Grafana) | Cluster observability setup with Prometheus & Grafana | `README.md` |
| [`08-Final-Project/`](08-Final-Project) | Multi-tier Flask + PostgreSQL app, EKS manifests & troubleshooting notes | `app/app.py`, `Dockerfile`, `docker-compose.yml`, `kubernetes-manifests/`, `TROUBLESHOOTING.md` |
| [`Jenkinsfile`](Jenkinsfile) | Declarative CI/CD pipeline (Checkout → Build → Push → Deploy) | Root pipeline definition |

---

## End-to-End Implementation Phases

### Phase 1 — Containerization (Docker & Docker Compose)
- Packaged the Python Flask application (`08-Final-Project/app/app.py`) with a custom `Dockerfile` and defined a multi-container stack (`docker-compose.yml`) connecting the Flask app and PostgreSQL on a shared Docker bridge network.
- Verified local database connectivity and end-to-end application behavior before cloud deployment.

![Local Docker Compose Verification](images/Live-local-app.png)

### Phase 2 — Infrastructure as Code (AWS & Terraform)
- Provisioned AWS networking and compute resources via Terraform (`03-AWS-Terraform-Basics/main.tf`, `variables.tf`, `output.tf`): multi-AZ VPC with public/private subnets, IAM roles and trust policies, security groups, and an Amazon EKS cluster with worker nodes.
- Verified cluster readiness and node health via `kubectl get nodes`.

![Terraform Apply and EKS Nodes Ready](images/terraform-applying-kubernetes-over-aws-succ.png)

### Phase 3 — Kubernetes Deployment on AWS EKS
- Published the versioned container image to DockerHub (`musstapha1/nanobanana-app`).
- Deployed `Deployment` and `Service` manifests (`08-Final-Project/kubernetes-manifests/app-deploy.yaml` and `db-deploy.yaml`), injecting database configuration via environment variables and exposing the Flask frontend through an AWS LoadBalancer (ELB).

![DockerHub Container Image](images/Dockerhub-app.png)
![Kubernetes Manifest Deployment on EKS](images/project-kubernetes-from-dockerhub.png)
![Live Application Running on AWS ELB Connected to PostgreSQL](images/app-working-on-AWS-talking-to-DB.png)

### Phase 4 — CI/CD Automation (Jenkins & GitHub Actions)
- Built a declarative [`Jenkinsfile`](Jenkinsfile) automating GitHub checkout, Docker image build/tagging, DockerHub push, and `kubectl` rollout to EKS.
- Added [GitHub Actions workflows](.github/workflows) for CI validation (`my-first-ci.yml`) and Telegram deployment notifications (`telegram-notify.yml`).

![Successful Jenkins CI/CD Pipeline Execution](images/jenkins-Successfully-pipeline.png)

### Phase 5 — Observability (Prometheus & Grafana)
- Deployed `kube-prometheus-stack` via Helm (`07-Monitoring-Grafana/`) to monitor cluster node health, pod CPU/memory utilization, and container restart rates.
- *(Note: AWS EKS resources were torn down via `terraform destroy` after validation to avoid ongoing cloud billing.)*

---

## Troubleshooting & Operational Lessons Learned

Detailed incident notes are documented in [`08-Final-Project/TROUBLESHOOTING.md`](08-Final-Project/TROUBLESHOOTING.md). Key production-style issues resolved during this lab:

| Area | Issue Encountered | Root Cause & Resolution |
| :--- | :--- | :--- |
| **Container Networking** | Flask app failed to reach PostgreSQL inside Docker Compose | Replaced `localhost` with the Compose service name on the shared bridge network and verified startup ordering |
| **EKS Node Sizing** | Terraform failed with `InvalidParameterCombination` on `t3.medium` nodes | `t3.medium` is not covered by the Free Tier on this account; switched the node group to `t3.micro` and re-applied, so Terraform replaced only the failed resource and left the VPC intact |
| **Pod Scheduling on Small Nodes** | New pod stuck in `Pending` during a rolling update | The default rolling update needs spare CPU/memory that `t3.micro` nodes lack; set replicas to 1 and force-deleted the old pod so the new one could schedule |
| **Stale kubeconfig** | `kubectl apply` failed with a "no such host" error | The kubeconfig still pointed at the destroyed cluster; refreshed it with `aws eks update-kubeconfig` |
| **Database Connectivity** | App showed "CANNOT talk to DB" after deployment | The cluster had no database pod and the app had no connection variables; deployed `postgres:15` and injected `PGHOST`, `PGUSER`, `PGPASSWORD` and `PGDATABASE` (screenshot below) |

![Database Connection Troubleshooting Evidence](images/error.png)

---

## Author

**Mostafa Mohamed Ahmed** — *IT Infrastructure & Systems Administrator*  
Cairo, Egypt | [Live Resume](https://musstaphaa.github.io/Resume/) · [LinkedIn](https://www.linkedin.com/in/mostafa-muhamed) · [GitHub](https://github.com/Musstaphaa)
