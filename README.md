# TechX Interview Assignment — Load Balancing on AWS

## Overview

This project demonstrates a basic load-balanced architecture on AWS using two EC2 instances behind an Application Load Balancer (ALB), with health checks and failover capability.


## Setup Steps

### 1. Launch EC2 Instances

- **AMI:** Amazon Linux 2023
- **Instance type:** t3.micro
- **Region:** us-west-2 (Oregon)
- **Key pair:** RSA (.pem)
- **Security group:** Allow inbound HTTP (port 80) and SSH (port 22) from 0.0.0.0/0
- **Auto-assign public IP:** Enabled

### 2. User Data Scripts

**Server 1:**
```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Server 1</h1>" > /var/www/html/index.html
```

**Server 2:**
```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Server 2</h1>" > /var/www/html/index.html
```

### 3. Create Target Group

- **Name:** techx-targets
- **Target type:** Instance
- **Protocol:** HTTP on port 80
- **Health check path:** `/`
- Registered both EC2 instances as targets

### 4. Create Application Load Balancer

- **Name:** techx-alb
- **Scheme:** Internet-facing
- **IP address type:** IPv4
- **Availability Zones:** us-west-2a, us-west-2c
- **Listener:** HTTP:80 → forwards to `techx-targets`
- **Security group:** HTTP (80) and SSH (22) allowed

### 5. Reliability Test

1. Verified ALB alternates between Server 1 and Server 2 on refresh
2. Stopped Server 1 via EC2 console
3. Confirmed ALB automatically routes all traffic to Server 2
4. Started Server 1 again — both instances back in rotation

## ALB DNS URL

http://techx-alb-1914259952.us-west-2.elb.amazonaws.com