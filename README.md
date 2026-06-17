# ☕ Cloud Café - AWS Application Load Balancer Project

## 📌 Project Overview

Cloud Café is a mini AWS project designed to demonstrate how an Application Load Balancer (ALB) distributes traffic across multiple EC2 instances and ensures high availability.

This project simulates a real-world web application where users access a website through an Application Load Balancer instead of connecting directly to EC2 instances.

---

## 🏗 Architecture

Users
↓
Application Load Balancer (ALB)
↓ ↓
EC2 Server 1 EC2 Server 2
(Nginx) (Nginx)

---

## 🚀 Technologies Used

* AWS EC2
* Application Load Balancer (ALB)
* Target Groups
* Health Checks
* Security Groups
* Ubuntu Linux
* Nginx Web Server
* HTML & CSS

---

## ⚙️ Features

* Load balancing across multiple servers
* Health monitoring using Target Groups
* Automatic failover
* High availability architecture
* Nginx hosted web pages
* AWS networking and security configuration

---

## 🧪 Testing Performed

### Server Verification

* Verified both EC2 instances individually.
* Confirmed Nginx was running successfully.

### Load Balancer Testing

* Accessed the application using the ALB DNS name.
* Verified traffic distribution across both servers.

### Failure Simulation

* Stopped Nginx on Server 2.
* ALB marked Server 2 as unhealthy.
* Traffic automatically routed to Server 1.

### Recovery Testing

* Restarted Nginx on Server 2.
* Health checks passed.
* Load balancing resumed automatically.

---

## 📷 Project Screenshots

* EC2 Instances Running
* Nginx Website on Server 1
* Nginx Website on Server 2
* Target Group Health Checks
* ALB Configuration
* Traffic Distribution
* Failure Simulation
* Recovery Testing

---

## 🎯 Learning Outcomes

* Understanding Application Load Balancer
* Working with Target Groups
* Configuring Health Checks
* Managing EC2 Instances
* Deploying Nginx Applications
* Designing Highly Available Architectures

---

## 👨‍💻 Author

Yash Devdhe

AWS | Python | Cloud Enthusiast
