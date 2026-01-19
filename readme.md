# Automated MERN App Deployment with Terraform & Ansible

This project demonstrates the automated deployment of a MERN (MongoDB, Express.js, React, Node.js) application using Infrastructure as Code (IaC) tools - Terraform for infrastructure provisioning and Ansible for configuration management.

## Project Overview

Creating an automated MERN app with help of automation tools like **TERRAFORM** & **ANSIBLE**

### Folder Structure
![Folder Structure](screenshots/image1.png)

---

## Part 1: Infrastructure Setup with Terraform

### 1. AWS Setup and Terraform Initialization
- Configure AWS CLI and authenticate with your AWS account
- Initialize a new Terraform project targeting AWS

![AWS Setup](screenshots/image2.png)
![Terraform Init](screenshots/image3.png)
![Terraform Configuration](screenshots/image4.png)

### 2. VPC and Network Configuration
- Create an AWS VPC with two subnets: one public and one private
- Set up an Internet Gateway and a NAT Gateway
- Configure route tables for both subnets

![VPC Configuration](screenshots/image5.png)
![Network Setup](screenshots/image6.png)
![Subnet Configuration](screenshots/image7.png)

### 3. EC2 Instance Provisioning
- Launch two EC2 instances: one in the public subnet (for the web server) and another in the private subnet (for the database)
- Ensure both instances are accessible via SSH (public instance only accessible from your IP)

![EC2 Instance Setup](screenshots/image8.png)
![Instance Configuration](screenshots/image9.png)
![Security Configuration](screenshots/image10.png)

### 4. Security Groups and IAM Roles
- Create necessary security groups for web and database servers
- Set up IAM roles for EC2 instances with required permissions

![Security Groups](screenshots/image11.png)
![IAM Roles](screenshots/image12.png)
![Permissions Setup](screenshots/image13.png)

### 5. Terraform Plan and Apply
For this we applied terraform plan and terraform apply

![Terraform Plan 1](screenshots/image14.png)
![Terraform Plan 2](screenshots/image15.png)
![Terraform Plan 3](screenshots/image16.png)
![Terraform Plan 4](screenshots/image17.png)
![Terraform Plan 5](screenshots/image18.png)
![Terraform Plan 6](screenshots/image19.png)
![Terraform Plan 7](screenshots/image20.png)
![Terraform Plan 8](screenshots/image21.png)

Once plan was done now we applied the terraform apply

![Terraform Apply 1](screenshots/image22.png)
![Terraform Apply 2](screenshots/image23.png)
![Terraform Apply 3](screenshots/image24.png)
![Terraform Apply 4](screenshots/image25.png)
![Terraform Apply 5](screenshots/image26.png)
![Terraform Apply 6](screenshots/image27.png)
![Terraform Apply 7](screenshots/image28.png)
![Terraform Apply 8](screenshots/image29.png)
![Terraform Apply 9](screenshots/image30.png)

### 6. SSH Access Verification
After this again tried to ssh both web and db instances

**Web Instance SSH:**
![Web Instance SSH](screenshots/image31.png)

**Database Instance SSH from Web Instance:**
![DB Instance SSH](screenshots/image32.png)

---

## Part 2: Configuration and Deployment with Ansible

### 1. Ansible Configuration
- Configure Ansible to communicate with the AWS EC2 instances

![Ansible Configuration](screenshots/image33.png)

Ping pong happened on both servers:
![Ansible Ping](screenshots/image34.png)

### 2. Web Server Setup
- Write an Ansible playbook to install Node.js and NPM on the web server
- Clone the MERN application repository and install dependencies

![Web Server Setup 1](screenshots/image35.png)
![Web Server Setup 2](screenshots/image36.png)

### 3. Database Server Setup
- Install and configure MongoDB on the database server using Ansible
- Secure the MongoDB instance and create necessary users and databases

![Database Setup 1](screenshots/image37.png)
![Database Setup 2](screenshots/image38.png)

### 4. Application Deployment
- Configure environment variables and start the Node.js application
- Ensure the React frontend communicates with the Express backend

![Application Deployment 1](screenshots/image39.png)
![Application Deployment 2](screenshots/image40.png)
![Application Deployment 3](screenshots/image41.png)
![Application Deployment 4](screenshots/image42.png)
![Application Deployment 5](screenshots/image43.png)
![Application Deployment 6](screenshots/image44.png)
![Application Deployment 7](screenshots/image45.png)
![Application Deployment 8](screenshots/image46.png)

### 5. Security Hardening
- Harden the security by configuring firewalls and security groups
- Implement additional security measures as needed (e.g., SSH key pairs, disabling root login)

![Security Hardening](screenshots/image47.png)

### 6. Hosts Configuration
We had a hosts.ini file through which these all playbooks successfully ran

![Hosts Configuration 1](screenshots/image48.png)
![Hosts Configuration 2](screenshots/image49.png)
![Hosts Configuration 3](screenshots/image50.png)
![Hosts Configuration 4](screenshots/image51.png)
![Hosts Configuration 5](screenshots/image52.png)
![Final Result](screenshots/image53.png)

---

## Technologies Used

- **Terraform**: Infrastructure as Code for AWS resource provisioning
- **Ansible**: Configuration management and application deployment
- **AWS**: Cloud platform (EC2, VPC, Security Groups, IAM)
- **MERN Stack**: MongoDB, Express.js, React, Node.js

## Key Features

✅ Automated infrastructure provisioning with Terraform  
✅ Configuration management with Ansible  
✅ Secure VPC setup with public and private subnets  
✅ Automated MERN application deployment  
✅ Security hardening and best practices  
✅ SSH key-based authentication  
✅ Proper network segmentation  

## Project Structure

```
free4/
├── Assignment.docx          # Original assignment document
├── readme.md               # This documentation
└── screenshots/            # All project screenshots
    ├── image1.png         # Folder structure
    ├── image2.png         # AWS setup
    ├── ...                # Infrastructure and deployment screenshots
    └── image53.png        # Final result
```

This project demonstrates a complete DevOps pipeline for MERN application deployment using modern Infrastructure as Code practices.