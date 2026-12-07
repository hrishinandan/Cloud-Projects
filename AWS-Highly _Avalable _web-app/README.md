
# Highly Available Web Application on AWS

## Phase 1 – Infrastructure Setup and High Availability

## 📌 Project Overview

This project demonstrates how to design and deploy a **highly available and fault-tolerant web application on AWS** using multiple Availability Zones.

The architecture uses an Application Load Balancer (ALB) to distribute incoming traffic across EC2 instances and an Auto Scaling Group (ASG) to maintain application availability and automatically replace unhealthy instances.

The infrastructure is deployed across two Availability Zones to minimize downtime and improve application resilience.

## 🎯 Project Objectives

- Build a highly available AWS infrastructure across two Availability Zones.
- Deploy EC2 instances in private subnets.
- Configure an internet-facing Application Load Balancer.
- Distribute incoming traffic across healthy EC2 instances.
- Implement an Auto Scaling Group to maintain application capacity.
- Configure health checks to detect unhealthy instances.
- Test instance and application failures.
- Verify automatic recovery and traffic redirection.

## 🏗️ AWS Services Used

| AWS Service        | Purpose |

| Amazon VPC         | Create an isolated network environment |
| Public Subnets     | Host the Application Load Balancer |
| Private Subnets    | Host application EC2 instances |
| Availability Zones | Provide infrastructure redundancy |
| Amazon EC2         | Run the web application |
| Application- 
  Load Balancer      | Distribute incoming traffic |
| Target Group       | Register and monitor EC2 instances |
| Auto Scaling Group | Maintain desired instance capacity |
| Security Groups    | Control inbound and outbound traffic |

## 🏛️ Architecture Overview

The application follows this traffic flow:

**User → Internet → Application Load Balancer → Target Group → Healthy EC2 Instances**

The architecture consists of:

1. A custom VPC with public and private subnets.
2. Two Availability Zones for high availability.
3. An internet-facing ALB deployed in public subnets.
4. EC2 instances deployed in private subnets.
5. A Target Group to register EC2 instances and perform health checks.
6. An Auto Scaling Group to maintain the required number of instances.

## ⚙️ Implementation Steps

### 1. VPC and Network Configuration
- Create a custom VPC.
- Configure public and private subnets across two Availability Zones.
- Configure Internet Gateway and route tables.
- Establish network connectivity for the application infrastructure.

### 2. Application Load Balancer
- Create an internet-facing Application Load Balancer.
- Deploy the ALB across both public subnets.
- Configure listeners to receive incoming HTTP traffic.
- Associate the ALB with a Target Group.

### 3. EC2 Instance Configuration
- Launch application EC2 instances in private subnets.
- Configure the required web server and application.
- Ensure instances can receive traffic from the ALB.
- Configure appropriate Security Groups.

### 4. Target Group and Health Checks
- Create a Target Group for the application instances.
- Configure the appropriate health check protocol and path.
- Register EC2 instances through the Auto Scaling Group.
- Verify that healthy instances receive traffic.

### 5. Auto Scaling Group
- Create a Launch Template.
- Configure the AMI, instance type, Security Groups and user data.
- Create an Auto Scaling Group across two Availability Zones.
- Configure minimum, maximum and desired instance capacity.
- Attach the Target Group to the Auto Scaling Group.

### 6. Failure Testing and Validation
- Terminate an EC2 instance and observe the Auto Scaling Group.
- Verify that the ALB stops routing traffic to unhealthy targets.
- Confirm that Auto Scaling launches a replacement instance.
- Test application failure and observe Target Group health checks.
- Verify that the application remains accessible through the ALB.

## ✅ Expected Results

The completed infrastructure should demonstrate the following:

- Application accessible through the ALB DNS endpoint.
- Incoming requests distributed across healthy EC2 instances.
- Application instances running across two Availability Zones.
- Unhealthy instances automatically removed from traffic routing.
- Auto Scaling launching replacement instances when instances become unhealthy or terminate.
- Application availability maintained during individual instance failures, provided healthy capacity remains available.

## 📚 Key Concepts
📚 Key Concepts Learned

AWS VPC and subnet architecture.

Public and private network segmentation.

Availability Zones and fault tolerance.

Application Load Balancing.

Target Groups and health checks.

EC2 Launch Templates.

Auto Scaling Groups.

Automatic instance replacement.

High availability and infrastructure resilience.

🚀 Project Goal

The primary goal of this project is to understand how multiple AWS services work together to build a scalable, highly available and resilient application infrastructure.

This project provides practical experience with AWS networking, compute resources, load balancing, automated scaling and failure recovery.

Project Status: Phase 1 – Infrastructure Setup and High Availability


# AWS VPC – Secure and Highly Available Network Architecture

## Phase 2 – VPC Networking and Network Security

## 📌 Project Overview

This project focuses on designing and implementing a secure, scalable, and highly available Virtual Private Cloud (VPC) on AWS.

The infrastructure is deployed across two Availability Zones with separate public and private subnets to provide network isolation, controlled Internet connectivity, and improved availability.

An Internet Gateway (IGW) provides Internet connectivity to public resources, while a NAT Gateway allows private resources to access the Internet for outbound communication without exposing them to direct inbound Internet traffic.

## 🎯 Project Objectives

- Design a production-style VPC across two Availability Zones.
- Create separate public and private subnets.
- Configure Internet connectivity using an Internet Gateway.
- Provide outbound Internet access to private resources through a NAT Gateway.
- Configure public and private route tables.
- Understand and implement Security Groups and Network ACLs.
- Deploy EC2 instances in private subnets.
- Verify network connectivity and troubleshoot connectivity issues.

## 🏗️ AWS Services and Components Used

| Component           | Purpose |
|---|---|
| Amazon VPC           | Create an isolated network environment |
| Availability Zones   | Provide infrastructure redundancy |
| Public Subnets       | Host resources requiring direct Internet connectivity |
| Private Subnets      | Host resources isolated from direct Internet access |
| Internet Gateway (IGW) | Enable Internet connectivity for public resources |
| NAT Gateway          | Allow outbound Internet access from private resources |
| Route Tables         | Control network traffic routing |
| Amazon EC2           | Deploy instances for connectivity testing |
| Security Groups      | Control instance-level inbound and outbound traffic |
| Network ACLs         | Control subnet
