# Secure Custom 3-Tier VPC Architecture on AWS

## 🚀 Project Overview
This project demonstrates enterprise-grade cloud networking fundamentals by building a custom Virtual Private Cloud (VPC) completely from scratch on AWS. Instead of relying on default configurations, this setup isolates workloads across public and private subnets, implements strict routing control, and validates traffic flow using live EC2 instances and Nginx.

---

## 🏗️ Architecture & Network Design
- **VPC CIDR:** `10.0.0.0/16`
- **Public Subnets:** Deployed across multiple Availability Zones (`10.0.1.0/24`, `10.0.2.0/24`) for public-facing components.
- **Private Subnets:** Isolated backend subnets (`10.0.10.0/24`, `10.0.20.0/24`) with no direct internet route.
- **Internet Gateway (IGW):** Attached to the VPC to enable inbound/outbound internet access for public subnets.
- **Route Tables:** 
  - *Public Route Table:* Mapped to the Internet Gateway (`0.0.0.0/0`).
  - *Private Route Table:* Restricted local routing to maintain strict backend security.
- **Security Groups:** Acted as virtual firewalls allowing only necessary ingress traffic (SSH, HTTP on Port 80).

---

## 🧪 Validation & Testing
1. **Public Tier Test:** Launched an Amazon Linux EC2 instance inside the public subnet, assigned an Elastic/Public IP, installed **Nginx**, and verified external accessibility via HTTP browser requests.
2. **Private Tier Test:** Launched a secondary test instance inside the private subnet, verifying total isolation and absence of public IP routing.

---

## 🛠️ Skills Demonstrated
- Cloud Networking & Subnetting (CIDR blocks, AZ distribution)
- Internet Gateway & Route Table configuration
- Security Group firewall enforcement
- EC2 Linux server deployment & validation
