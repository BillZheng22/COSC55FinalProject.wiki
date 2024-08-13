Welcome to Bill and Rohan's COSC 55 Final Project wiki!

Cloud Security Topic: **Securing data in transit with a Public Key Infrastructure**

Relevant AWS Services:
- AWS Certificate Manager (ACM) and AWS Private Certificate Authority (AWS Private CA)
- AWS Key Management Service (KMS)
- AWS CloudHSM (Hardware security module)
- AWS Virtual Private Cloud (VPC)
- AWS PrivateLink
- AWS CloudTrail

System Build Plan for Securing Data in Transit with PKI:

1. Introduction

This document outlines the detailed plan for deploying the cloud infrastructure required to secure data in transit for our example organization. The solution leverages AWS services, focusing on implementing a Public Key Infrastructure (PKI) to ensure secure communication between various components within the environment.

2. System Components Overview

The environment will include the following AWS resources:
* EC2 Instances: For hosting the PKI management system and other applications.
* S3 Buckets: For securely storing certificates and logs.
* VPC and Subnets: To create isolated and secure networking environments.
* Security Groups: To manage inbound and outbound traffic rules.
* IAM Roles: For managing access control to AWS resources.
* RDS (Optional): For storing data related to certificate management.

3. Creation and Use of AMI Templates

Objective: 
* Utilize Amazon Machine Images (AMIs) to streamline the deployment of EC2 instances for PKI management and other related services.

Plan:
* Selection of Base AMI: Choose a base AMI from AWS Marketplace or a custom-built AMI with pre-configured PKI tools (e.g., OpenSSL, certbot).
* Customization: If required, create custom AMIs by installing necessary software and configuring the environment (e.g., setting up Apache, Nginx for certificate management).
* Testing: Deploy test instances from the AMI to ensure that all necessary components are functioning as expected.
* Deployment: Use the AMI to launch production instances.

4. AWS SSH Keys Management

Objective: 
* Securely manage access to EC2 instances through SSH keys.

Plan:
* Key Pair Creation: Create SSH key pairs using the AWS Management Console or AWS CLI.
* Key Distribution: Store the private keys securely, ensuring they are only accessible to authorized personnel. Public keys will be associated with the relevant EC2 instances.
* Access Control: Restrict SSH access by configuring Security Groups to allow SSH connections only from trusted IP addresses.

5. Networking Configuration

Objective: 
* Establish a secure and isolated network environment using AWS VPC.

Plan:
* VPC Setup: Create a Virtual Private Cloud (VPC) with both public and private subnets.
Subnet Configuration:
* Public Subnets: For resources that require direct access to the internet (e.g., bastion host).
* Private Subnets: For instances that do not require direct internet access (e.g., PKI management server).
* NAT Gateway: Set up a NAT Gateway to allow instances in private subnets to initiate outbound connections to the internet securely.
* Internet Gateway: Attach an Internet Gateway to the VPC for public subnet access.
* Route Tables: Configure route tables to manage traffic between subnets and to/from the internet.

6. Security Group Configuration

Objective: 
* Implement Security Groups to control traffic flow to and from AWS resources.

Plan:

Inbound Rules:
* Allow SSH access (port 22) only from trusted IP addresses for EC2 instances.
* Allow HTTP/HTTPS traffic (ports 80/443) from all sources for web-facing instances.
* Restrict access to PKI management services to specific internal IP ranges.

Outbound Rules:
* Allow all outbound traffic by default, with restrictions applied as necessary.
* Monitoring and Updates: Regularly review and update Security Group rules to adhere to the principle of least privilege.

7. IAM Role Configuration

Objective: 
* Use IAM roles to control access to AWS resources, ensuring that each service and user has the minimum permissions necessary.

Plan:
* Role Assignment: Assign IAM roles to EC2 instances and other services to access specific AWS resources (e.g., S3 buckets, RDS).
* Least Privilege Principle: Ensure roles are configured with the minimum necessary permissions.
* Access Auditing: Regularly audit IAM roles and permissions to ensure compliance with security policies.

8. Deployment Steps

Step 1: Create the VPC, subnets, and networking components.

Step 2: Launch EC2 instances using the selected AMIs.

Step 3: Configure Security Groups to manage access.

Step 4: Set up IAM roles and attach them to the necessary AWS resources.

Step 5: Deploy S3 buckets and configure them for secure storage of certificates and logs.

Step 6: Optionally, set up RDS instances for certificate data storage.

Step 7: Verify connectivity and security configurations.

Step 8: Perform end-to-end testing of the environment to ensure that the PKI is functioning as intended.

