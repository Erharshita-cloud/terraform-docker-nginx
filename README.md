# Terraform Docker Nginx

This project demonstrates **Infrastructure as Code (IaC)** using Terraform to provision and manage a Docker container running Nginx.  
The setup uses the **kreuzwerker/docker** Terraform provider to pull the `nginx:latest` image from Docker Hub, run the container, map it to a local port, and manage its lifecycle.

---

## 📌 Features
- Infrastructure provisioning using **Terraform**
- Pulls `nginx:latest` image from Docker Hub
- Creates and runs an Nginx container
- Port mapping: Localhost `8080` → Container `80`
- Fully automated setup and teardown

---

## 📂 Project Structure
terraform-docker-nginx/
│-- main.tf # Terraform configuration file
│-- README.md # Documentation
│-- .terraform/ # Terraform provider & state (auto-generated)
│-- terraform.tfstate # Terraform state file (auto-generated)