# 🚀 Flask Web App on AWS EKS (Docker + Kubernetes)

A simple Flask-based web application that is containerized using Docker and deployed on an Amazon EKS (Elastic Kubernetes Service) cluster.  
This project demonstrates a complete CI/CD-ready workflow: **Web App → Docker Image → Docker Hub → Kubernetes → EKS LoadBalancer Service**.

---

## ✨ Features
- Lightweight **Flask** application  
- Fully **Dockerized**  
- Image pushed to **Docker Hub**  
- Deployed on **AWS EKS** using `eksctl` and `kubectl`  
- Exposed using a **LoadBalancer Service**  
- Highly available with **replicas = 2**

---

## 📁 Project Structure
```bash
.
├── app.py
├── requirements.txt
├── Dockerfile
├── deployment.yaml
└── service.yaml

