# 🐳 Terraform + Docker + Nginx — IaC Container Deployment

> Provision, run, and manage a production-ready Nginx container
> using pure Infrastructure as Code — zero manual steps.

---

## 🚀 What This Project Does

This project demonstrates real-world **Infrastructure as Code (IaC)**
using Terraform to fully automate the lifecycle of a Dockerized Nginx
web server — from image pull to container teardown — with a single command.

No manual Docker commands. No clicking. Just code.

---

## ⚡ Key Highlights

- ✅ **100% IaC** — entire infrastructure defined in Terraform
- 🐳 **Auto-pulls** `nginx:latest` from Docker Hub on apply
- 🌐 **Port mapped** — `localhost:8080` → container port `80`
- 🔄 **Full lifecycle management** — `terraform apply` spins up,
                                      `terraform destroy` tears down
- 🛡️ **Reproducible** — same result every time, any machine
- ⚙️ **Provider** — `kreuzwerker/docker` Terraform provider

---

## 📂 Project Structure
```
terraform-docker-nginx/
├── main.tf              # Core IaC — provider, image, container config
├── README.md            # You are here
├── .terraform/          # Auto-generated — provider binaries (git ignored)
└── terraform.tfstate    # Auto-generated — live infrastructure state
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Terraform** | Infrastructure provisioning & lifecycle |
| **Docker** | Container runtime |
| **Nginx** | Web server inside container |
| **kreuzwerker/docker** | Terraform provider for Docker API |

---

## ▶️ Quick Start
```bash
# Clone the repo
git clone https://github.com/Erharshita-cloud/terraform-docker-nginx
cd terraform-docker-nginx

# Initialize Terraform & download provider
terraform init

# Preview what will be created
terraform plan

# Deploy — pulls image + starts container
terraform apply

# Visit your Nginx server
open http://localhost:8080

# Tear everything down
terraform destroy
```

---

## 💡 What I Learned

- Writing real Terraform configurations from scratch
- Using community providers (`kreuzwerker/docker`)
- Managing container state with `terraform.tfstate`
- IaC best practices — declarative, reproducible, version-controlled

---

## 🔗 Connect

**Harshita Goel** — Cloud & DevOps Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Harshita_Goel-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/harshita-goel-b06407286/)
[![GitHub](https://img.shields.io/badge/GitHub-Erharshita--cloud-181717?style=flat&logo=github)](https://github.com/Erharshita-cloud)
