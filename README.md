# Cloud Infrastructure & CI/CD Automation Lab



Hands-on infrastructure automation, containerization, and CI/CD lab demonstrating how a multi-tier Python (Flask) + PostgreSQL application moves from local Docker containers to an automated, observable deployment on **AWS EKS** using **Terraform**, **Docker**, **Ansible**, **Jenkins**, **GitHub Actions**, and **Prometheus/Grafana**.





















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

| [.github/workflows/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F.github%2Fworkflows) | Automated CI checks & Telegram build notifications | `my-first-ci.yml`, `telegram-notify.yml` |

| [01-Linux-Bash-Scripting/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F01-Linux-Bash-Scripting) | Linux shell scripting & automated log analysis | `log-analyzer/project.sh`, `check.sh` |

| [02-Docker-Containers/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F02-Docker-Containers) | Containerization fundamentals & static web serving | `index.html` |

| [03-AWS-Terraform-Basics/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F03-AWS-Terraform-Basics) | AWS VPC, subnets, IAM roles, security groups & EKS IaC | `main.tf`, `variables.tf`, `output.tf` |

| [04-CI-CD-Jenkins/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F04-CI-CD-Jenkins) | Custom Jenkins container setup & pipeline foundation | `Dockerfile`, `index.html` |

| [05-Ansible-Configuration/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F05-Ansible-Configuration) | Configuration management & Nginx provisioning playbooks | `inventory.ini`, `first-playbook.yml`, `nginx-playbook.yml` |

| [06-Kubernetes-Basics/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F06-Kubernetes-Basics) | Kubernetes core manifests & service exposure | `nginx-app.yaml` |

| [07-Monitoring-Grafana/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F07-Monitoring-Grafana) | Cluster observability setup with Prometheus & Grafana | `README.md` |

| [08-Final-Project/](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F08-Final-Project) | Multi-tier Flask + PostgreSQL app, EKS manifests & troubleshooting notes | `app/app.py`, `Dockerfile`, `docker-compose.yml`, `kubernetes-manifests/`, `TROUBLESHOOTING.md` |

| [Jenkinsfile](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Fblob%2Fmain%2FJenkinsfile) | Declarative CI/CD pipeline (Checkout → Build → Push → Deploy) | Root pipeline definition |



---



## End-to-End Implementation Phases



### Phase 1 — Containerization (Docker & Docker Compose)

- Packaged the Python Flask application (`08-Final-Project/app/app.py`) with a custom `Dockerfile` and defined a multi-container stack (`docker-compose.yml`) connecting the Flask app and PostgreSQL on a shared Docker bridge network.

- Verified local database connectivity and end-to-end application behavior before cloud deployment.







### Phase 2 — Infrastructure as Code (AWS & Terraform)

- Provisioned AWS networking and compute resources via Terraform (`03-AWS-Terraform-Basics/main.tf`, `variables.tf`, `output.tf`): multi-AZ VPC with public/private subnets, IAM roles and trust policies, security groups, and an Amazon EKS cluster with worker nodes.

- Verified cluster readiness and node health via `kubectl get nodes`.







### Phase 3 — Kubernetes Deployment on AWS EKS

- Published the versioned container image to DockerHub (`musstapha1/nanobanana-app`).

- Deployed `Deployment` and `Service` manifests (`08-Final-Project/kubernetes-manifests/app-deploy.yaml` and `db-deploy.yaml`), injecting database configuration via environment variables and exposing the Flask frontend through an AWS LoadBalancer (ELB).











### Phase 4 — CI/CD Automation (Jenkins & GitHub Actions)

- Built a declarative [Jenkinsfile](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Fblob%2Fmain%2FJenkinsfile) automating GitHub checkout, Docker image build/tagging, DockerHub push, and `kubectl` rollout to EKS.

- Configured Docker-out-of-Docker (DooD) by mounting `/var/run/docker.sock` inside the Jenkins container and granting the `jenkins` user membership in the host `docker` group.

- Added [GitHub Actions workflows](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Ftree%2Fmain%2F.github%2Fworkflows) for CI validation (`my-first-ci.yml`) and Telegram deployment notifications (`telegram-notify.yml`).







### Phase 5 — Observability (Prometheus & Grafana)

- Deployed `kube-prometheus-stack` via Helm (`07-Monitoring-Grafana/`) to monitor cluster node health, pod CPU/memory utilization, and container restart rates.

- *(Note: AWS EKS resources were torn down via `terraform destroy` after validation to avoid ongoing cloud billing.)*



---



## Troubleshooting & Operational Lessons Learned



Detailed incident notes are documented in [08-Final-Project/TROUBLESHOOTING.md](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FMusstaphaa%2FDevOps-journey%2Fblob%2Fmain%2F08-Final-Project%2FTROUBLESHOOTING.md). Key production-style issues resolved during this lab:



| Area | Issue Encountered | Root Cause & Resolution |

| :--- | :--- | :--- |

| **Container Networking** | Flask app failed to reach PostgreSQL inside Docker Compose | Replaced `localhost` with the Compose service name on the shared bridge network and verified startup ordering |

| **CI/CD Runtime Permissions** | Jenkins container could not execute `docker build` | Mounted host `/var/run/docker.sock` (DooD) and aligned `jenkins` user permissions with the `docker` group |

| **EKS Resource Constraints** | Pods stuck in `Pending` state after adding monitoring stack | Upgraded worker nodes from `t3.micro` to `t3.medium` to satisfy memory requests and switched test deployment strategy to `Recreate` |

| **Kubernetes IAM Auth** | `kubectl` returned unauthorized errors against EKS | Fixed AWS IAM role trust policies and updated `aws-auth` ConfigMap mapping for cluster access |

| **Database Connectivity** | Application returned connection errors during rollout | Verified environment variables, service DNS resolution, and pod readiness probes (screenshot below) |







---



## Author



**Mostafa Mohamed Ahmed** — *IT Infrastructure & Systems Administrator*  

Cairo, Egypt | [Live Resume](https://musstaphaa.github.io/Resume/) · [LinkedIn](https://www.google.com/search?q=https%3A%2F%2Fwww.linkedin.com%2Fin%2Fmostafa-muhamed) · [GitHub](https://github.com/Musstaphaa)

