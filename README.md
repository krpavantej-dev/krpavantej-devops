# DevOps Placement Survival Roadmap (4-Month Sprint) 🚀

> **Strategy:** The **C.L.O.U.D. Framework** (Certify, Live Projects, Outreach, Uncommon Skills, Document).

This roadmap is a focused, action-oriented guide designed for **Final Year Students** and **Freshers** aiming to crack a DevOps interview within **3-4 months**.

It is specifically tailored for candidates who already have Cloud Certifications (**AZ-104 / GCP ACE**) but need to master the **coding & practical** side to get hired.

---

## 🛠️ Technologies & Languages to Learn

We focus only on the tools that get you hired.

| Category | Language/Tool | Purpose |
| :--- | :--- | :--- |
| **Scripting** | **Python** 🐍 | The #1 language for automation & cloud SDKs. |
| **OS Automation** | **Shell/Bash** 🐚 | Essential for Linux server management. |
| **Configuration** | **YAML** 📄 | Used for Kubernetes manifests & CI/CD workflows. |
| **IaC** | **HCL** 🏗️ | HashiCorp Configuration Language for **Terraform**. |
| **Containerization**| **Dockerfiles** 🐳 | Instructions to build Docker images. |

---

## 🗺️ Execution Plan

1. [Prerequisites: Linux & Bash](#1-prerequisites-linux--bash)
2. [Coding: Python for DevOps](#2-coding-python-for-devops)
3. [Containerization: Docker (Dockerfiles)](#3-containerization-docker-dockerfiles)
4. [Infrastructure as Code: Terraform (HCL)](#4-infrastructure-as-code-terraform-hcl)
5. [Orchestration: Kubernetes (YAML)](#5-orchestration-kubernetes-yaml)
6. [**The "Hirable" Project (Live)**](#6-the-hirable-project-live)
7. [Automation: CI/CD](#7-automation-cicd)
8. [Uncommon Skills & Outreach](#8-uncommon-skills--outreach)

---

## 1. Prerequisites: Linux & Bash

**Goal:** Speak the language of the servers.
* **Focus:** File Permissions, Process Management, Networking (`ssh`, `curl`), Text Manipulation (`grep`).

**✅ Action Items:**
- [ ] Install Ubuntu (WSL2/VM).
- [ ] Write a **Bash Script** that updates the system, installs Nginx, and starts the server.
- [ ] Write a script to monitor if a process is running and restart it if it crashes.

---

## 2. Coding: Python for DevOps

**Goal:** Automate cloud tasks using the "Most Important Scripting Language."
* **Focus:** Variables, Loops, Functions, `requests` module, Cloud SDKs (`boto3` / `azure-sdk`).

**✅ Action Items:**
- [ ] Write a Python script to fetch data from an API and save it to a JSON file.
- [ ] Write a Python script that connects to your Azure/GCP account and **lists all running VMs**.

---

## 3. Containerization: Docker (Dockerfiles)

**Goal:** Solve "It works on my machine."
* **Focus:** Writing **Dockerfiles**, Building Images, Volume Mapping, Port Mapping.

**✅ Action Items:**
- [ ] Create a simple Python "Hello World" app.
- [ ] Write a `Dockerfile` to containerize it.
- [ ] Run the container locally and access it on `localhost`.

---

## 4. Infrastructure as Code: Terraform (HCL)

**Goal:** Stop clicking buttons in the Portal. Use **HCL** (HashiCorp Configuration Language).
* **Focus:** Providers, Resources, Variables, State Files.

**✅ Action Items:**
- [ ] Write a Terraform script to launch a **Virtual Machine** and **Storage Bucket** on Azure/GCP.
- [ ] Run `terraform apply` to create resources and `terraform destroy` to clean up.

---

## 5. Orchestration: Kubernetes (YAML)

**Goal:** Manage containers at scale using **YAML** configuration.
* **Focus:** Pods, Deployments, Services (LoadBalancer), Ingress.

**✅ Action Items:**
- [ ] Spin up a managed cluster (AKS or GKE).
- [ ] Write **YAML Manifests** to deploy your Dockerized app.
- [ ] Expose the app to the internet using a Service.

---

## 6. The "Hirable" Project (Live)

**Goal:** Leverage a Live Project (The 'L' in C.L.O.U.D).
* **Architecture:** React Frontend + Python Backend + Managed SQL Database.

**✅ Action Items:**
- [ ] Provision the Cluster + DB using **Terraform (HCL)**.
- [ ] Containerize apps using **Dockerfiles**.
- [ ] Deploy everything using **Kubernetes (YAML)**.
- [ ] **Document** the architecture with a diagram in this repo.

---

## 7. Automation: CI/CD

**Goal:** Automate the pipeline.
* **Focus:** GitHub Actions (YAML based workflows).

**✅ Action Items:**
- [ ] Create a `.github/workflows/deploy.yml` file.
- [ ] Pipeline steps: `Push Code` -> `Build Image` -> `Push to Registry` -> `Deploy to K8s`.

---

## 8. Uncommon Skills & Outreach

**Goal:** The 'U' and 'O' in C.L.O.U.D.

**FinOps (Uncommon Skill):**
- [ ] Calculate the cost of your 3-Tier project.
- [ ] Implement a cost-saving measure (e.g., Spot Instances) and document it.

**Outreach:**
- [ ] Update LinkedIn with your project architecture diagram.
- [ ] Message 3 Alumni/DevOps Engineers asking for a review of your project.

---

### 🌟 Progress Tracker
- [ ] Phase 1: Scripting (Python/Bash)
- [ ] Phase 2: Containers & Cloud
- [ ] Phase 3: The Project
- [ ] Phase 4: Outreach

**Star ⭐ this repo to save your career!**
