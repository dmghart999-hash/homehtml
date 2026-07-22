# High-Availability CentOS HTML Website Deployment on AWS

This repository houses the source code for the **sugarbet.name.ng** website. The site is deployed using a production-grade, highly available, and auto-scaling infrastructure on Amazon Web Services (AWS) using **CentOS** backend compute instances.

## Architecture Overview

Traffic flows globally through a secure content delivery network down to a dynamic auto-scaling backend pool:

```text
[User] ──► [Route 53] ──► [CloudFront (CDN + SSL)] ──► [Application Load Balancer] ──► [Auto Scaling Group (CentOS EC2 + Nginx)]
                                                                                               │
                                                                                      [CloudWatch Alarms]
```

*   **DNS Management**: [Amazon Route 53](https://amazon.com) hosts the domain zone for `sugarbet.name.ng`.
*   **Content Delivery Network**: [Amazon CloudFront](https://amazon.com) caches assets at global edge locations and enforces HTTPS via [AWS Certificate Manager (ACM)](https://amazon.com).
*   **Routing & Load Balancing**: An [Application Load Balancer (ALB)](https://amazon.com) receives traffic from CloudFront and routes it to backend nodes.
*   **Compute & Scaling**: An [Auto Scaling Group (ASG)](https://amazon.com) automatically adjusts the pool of **CentOS** EC2 instances running web servers (Nginx) based on web demand.
*   **Monitoring**: [Amazon CloudWatch](https://amazon.com) tracks performance metric anomalies and coordinates scaling actions.

---

## Step-by-Step Deployment Guide

Follow these sequential blocks to deploy the code in an enterprise-grade AWS loop.

### 1. SSL/TLS Certificate Initialization (ACM)
CloudFront requires SSL certificates to be provisioned globally.
*   Switch your AWS Console region to **us-east-1 (N. Virginia)** (mandatory for CloudFront custom SSL).
*   Navigate to **AWS Certificate Manager (ACM)** and choose **Request a public certificate**.
*   Add the following domain names:
    *   `sugarbet.name.ng`
    *   `*.sugarbet.name.ng`
*   Select **DNS Validation** as the verification method.
*   Once the certificate metadata loads, click **Create records in Route 53** to clear domain validation challenges automatically.

### 2. Networking Base (VPC & Security Groups)
Establish a safe, isolated network topology for your computing block.
*   **VPC Setup**: Deploy a Custom VPC with at least **2 Public Subnets** and **2 Private Subnets** spread across two distinct Availability Zones (AZs).
*   **ALB Security Group**:
    *   **Inbound**: Allow port `80` (HTTP) and port `443` (HTTPS) restricted to the [AWS CloudFront Managed Prefix List](https://amazon.com). This keeps attackers from bypassing CloudFront to hit your load balancer directly.
*   **EC2 Security Group**:
    *   **Inbound**: Allow port `80` exclusively from your **ALB Security Group**.

### 3. Application Load Balancer Configuration
*   Navigate to **EC2 > Target Groups** and create a group pointing to **Instances** over HTTP port `80`. Set the health check path to `/`.
*   Navigate to **EC2 > Load Balancers** and provision an internet-facing **Application Load Balancer**.
*   Bind it to your VPC and select your **Public Subnets**.
*   Attach the ALB Security Group created in Step 2.
*   Configure the Listener to forward HTTP requests directly to your Target Group.

### 4. Launch Template & Auto Scaling Group Setup (CentOS Configuration)
Package your HTML code into a dynamic CentOS environment baseline.
*   Create an **EC2 Launch Template** selecting a **CentOS** AMI (e.g., CentOS Stream 9 or CentOS 7/8 via AWS Marketplace).
*   Paste this deployment string into the **User Data** script box. This script installs the Enterprise Packages for Enterprise Linux (EPEL) repository needed for Nginx on CentOS, updates packages, downloads Git, and deploys your website files:
    ```bash
    #!/bin/bash
    # Install EPEL repository (Required for Nginx on CentOS)
    yum install epel-release -y

    # Update packages and install Nginx + Git
    yum update -y
    yum install nginx git -y

    # Start and enable Nginx
    systemctl start nginx
    systemctl enable nginx

    # Clone website code into a temporary directory
    cd /tmp
    git clone https://github.com
    
    # Clear default server files and map HTML contents to CentOS Nginx webroot
    rm -rf /usr/share/nginx/html/*
    cp -r /tmp/YOUR_REPO_NAME/homehtml-main/* /usr/share/nginx/html/
    
    # Ensure proper file permissions for the Nginx user
    chown -R nginx:nginx /usr/share/nginx/html
    chmod -R 755 /usr/share/nginx/html

    # Restart Nginx to apply all modifications
    systemctl restart nginx
    ```
*   Create an **Auto Scaling Group (ASG)** leveraging this Launch Template.
*   Attach the ASG to the **Private Subnets** to safeguard your CentOS web servers from direct internet exposure.
*   Under **Load Balancing**, link the ASG to your existing Target Group.
*   Define Group Sizing Limits (e.g., *Desired: 2, Minimum: 2, Maximum: 5*).

### 5. CloudFront Global Acceleration Loop
*   Navigate to **CloudFront** and choose **Create Distribution**.
*   **Origin Domain**: Select the DNS name of your Application Load Balancer.
*   **Protocol**: Force **HTTPS Only** or select **Match Viewer** if communication from edge locations down to the ALB requires structural encryption.
*   **Viewer Protocol Policy**: Choose **Redirect HTTP to HTTPS**.
*   **Alternate Domain Names (CNAMEs)**: Enter `sugarbet.name.ng` and `www.sugarbet.name.ng`.
*   **Custom SSL Certificate**: Bind the global certificate generated during Step 1.

### 6. Final DNS Allocation (Route 53)
*   Navigate to your Route 53 **Hosted Zone** for `sugarbet.name.ng`.
*   Create an **A Record** (Apex record for `sugarbet.name.ng`).
*   Toggle the **Alias** switch on.
*   Set **Route traffic to** to **Alias to CloudFront distribution** and select your active distribution ID.
*   Repeat the mapping sequence to configure a `www` subdomain record pointing to the same endpoint.

### 7. CloudWatch Telemetry and Alarms
Keep tabs on infrastructure operations using custom performance metrics.
*   **Target Tracking Policy**: Attach a tracking metric rule to your ASG configured to scale out instances whenever the average CPU utilization breaches `70%`.
*   **Synthetic Monitoring**: Set up a CloudWatch Synthetics Canary monitoring task hitting `https://sugarbet.name.ng` continuously to track end-user latency and uptime percentages globally.

---

## Local Development and Management

To add changes to the production baseline or test locally:
1. Clone this environment: `git clone https://github.com`
2. Test out modifications on local rendering profiles.
3. Push changes back to the main branch.
4. Refresh cached assets in the distribution workspace via **CloudFront > Distributions > Invalidations > Create Invalidation (`/*`)**.
