# EC2 Website Hosting & Monitoring using CloudWatch

## 📌 Overview
This project demonstrates how to host a static website on AWS EC2
and monitor its performance using Amazon CloudWatch.

---

## 🚀 Architecture
User → EC2 Instance (Nginx Web Server)  
CloudWatch → CPU Monitoring & Alarm

---

## 🛠️ Services Used
- AWS EC2
- Amazon CloudWatch
- Nginx
- Linux
- GitHub

---

## 🔧 Step 1: Launch EC2 Instance
- Login to AWS Console
- Launch EC2
- OS: Amazon Linux 2
- Instance Type: t2.micro
- Allow inbound:
  - SSH (22)
  - HTTP (80)

---

## 🔧 Step 2: Connect to EC2
```bash
ssh -i key.pem ec2-user@<public-ip>
