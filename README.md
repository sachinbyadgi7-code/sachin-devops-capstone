# End-to-End Cloud & DevOps Automation Capstone

**Author:** Sachin Byadgi | **Location:** Pune, India  
**Tech Stack:** AWS (EC2, VPC, Security Groups, S3) | Terraform | Ansible | Jenkins | Docker | Kubernetes | Git & GitHub

---

## Project Overview
This repository demonstrates an end-to-end production-style DevOps workflow—from provisioning cloud infrastructure with Infrastructure as Code (IaC) to automated CI/CD container builds and zero-downtime Kubernetes deployments.

## Architecture Flow
1. **Source Control (Git & GitHub):** Feature branching, commit tracking, and webhook-driven CI triggers.
2. **Infrastructure as Code (Terraform):** Automated provisioning of AWS EC2 instances, custom Security Groups, and remote state management.
3. **Configuration Management (Ansible):** Idempotent server setup installing Docker runtimes, dependencies, and directory structures.
4. **Containerization (Docker):** Packaging applications into lightweight, portable container images.
5. **CI/CD Automation (Jenkins):** Automated `Jenkinsfile` pipeline handling Git checkout, Docker image build/push, and deployment rollout.
6. **Container Orchestration (Kubernetes):**
   - Multi-replica `Deployment` with self-healing and zero-downtime rolling updates/rollbacks (`kubectl rollout undo`).
   - `ClusterIP`, `NodePort`, and path-based `Ingress` routing across microservices (`/orders`, `/payments`).
   - Externalized configuration via `ConfigMaps` and `Secrets`.
   - Stateful storage persistence using `PersistentVolumes (PV)` and `PersistentVolumeClaims (PVC)`.

## Repository Structure
- `terraform/` — AWS EC2 & Security Group infrastructure definitions
- `ansible/` — Server provisioning playbooks and inventory
- `docker/` — Application `Dockerfile` and container build configs
- `jenkins/` — Declarative `Jenkinsfile` CI/CD pipeline
- `k8s/` — Kubernetes manifests (`app-deploy.yaml`, `ingress-demo.yaml`, `storage-demo.yaml`, `troubleshoot-demo.yaml`)
