<div align="center">

# ☁️ AWS EC2 Auto Scaling

**Highly available web servers on EC2 behind an Application Load Balancer, scaled automatically by CPU utilization**

![AWS](https://img.shields.io/badge/AWS-EC2%20Auto%20Scaling-orange?logo=amazonec2&logoColor=white)
![Region](https://img.shields.io/badge/Region-ap--south--1%20(Mumbai)-blue)
![ALB](https://img.shields.io/badge/Load%20Balancer-Application%20(ALB)-8C4FFF)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

---

## 👤 Intern Details

| Field | Details |
|-------|---------|
| **Intern ID** | CIS258 |
| **Full Name** | Shubham Akbari |
| **No. of Weeks** | 1 |
| **Project Name** | AWS EC2 Auto Scaling Setup |
| **Project Scope** | Create a launch template, an Application Load Balancer and an Auto Scaling Group in the Asia Pacific (Mumbai) region so that EC2 instances scale out and in automatically based on average CPU utilization. |
| **Internship** | Cloud Computing Internship, CodTech IT Solutions |

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Architecture](#-architecture)
4. [Technologies Used](#-technologies-used)
5. [Project Structure](#-project-structure)
6. [Source Code](#-source-code)
7. [Step-by-Step Implementation](#-step-by-step-implementation)
8. [Screenshots](#-screenshots)
9. [Testing and Verification](#-testing-and-verification)
10. [Troubleshooting](#-troubleshooting)
11. [Security Considerations](#-security-considerations)
12. [Cleanup](#-cleanup)
13. [Key Learnings](#-key-learnings)
14. [Conclusion](#-conclusion)

---

## 📖 Project Overview
This project shows how to build a self-healing, self-scaling web tier on AWS. A **launch template** defines how each EC2 instance is created (AMI, instance type, security group and a user data script that installs Apache). An **Auto Scaling Group (ASG)** keeps between 1 and 4 instances running across two Availability Zones, and an **Application Load Balancer (ALB)** spreads traffic across them. A **target tracking scaling policy** adds instances when average CPU goes above 50% and removes them when load drops.

## 🎯 Objectives
- Create two security groups so that only the load balancer can reach the EC2 instances.
- Create a launch template with a user data script that installs a web server.
- Create a target group and an internet-facing Application Load Balancer.
- Create an Auto Scaling Group (min 1, desired 2, max 4) across two Availability Zones.
- Configure target tracking scaling on average CPU utilization (50%).
- Test scale out and scale in, then clean up all resources.

## 🏗️ Architecture

```
        User (Browser)
              │  HTTP :80
              ▼
   Application Load Balancer (web-alb)      SG: alb-sg
              │
              ▼
      Target Group (web-tg)
              │
   ┌──────────┴──────────┐
   ▼                     ▼
EC2 (ap-south-1a)   EC2 (ap-south-1b)       SG: ec2-asg-sg
   └──── Auto Scaling Group (web-asg) ────┘
         min 1 | desired 2 | max 4
                     ▲
     CloudWatch: Average CPU > 50% → scale out
                 Average CPU < 50% → scale in
```

## 🛠️ Technologies Used
- **Amazon EC2** (t2.micro, Amazon Linux 2023)
- **EC2 Auto Scaling** (launch template, Auto Scaling Group, target tracking policy)
- **Elastic Load Balancing** (Application Load Balancer, target group)
- **Amazon CloudWatch** (CPU metric and alarms)
- **Apache HTTP Server** and **Bash** (user data script)

## 📂 Project Structure

```
aws-ec2-auto-scaling/
├── README.md
├── source-code/
│   └── user-data.sh
└── screenshots/
    ├── 01-alb-security-group.png
    ├── 02-ec2-security-group.png
    ├── 03-launch-template-details.png
    ├── 04-launch-template-user-data.png
    ├── 05-load-balancer.png
    ├── 06-target-group.png
    ├── 07-auto-scaling-group.png
    ├── 08-scaling-policy.png
    └── 09-asg-instances-inservice.png
```

## 💻 Source Code

### `source-code/user-data.sh`
This script runs when each instance starts. It installs Apache and creates a page that shows the instance ID and Availability Zone, so you can see the load balancer sending requests to different instances.

```bash
#!/bin/bash
dnf install -y httpd stress-ng
systemctl enable --now httpd

TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/availability-zone)

cat > /var/www/html/index.html <<EOF
<h1>Auto Scaling Demo</h1>
<p>Instance ID: $ID</p>
<p>Availability Zone: $AZ</p>
EOF
```

---

## 🚀 Step-by-Step Implementation

### Step 1: Create the security groups
1. Open **EC2**, then **Security Groups**, then **Create security group**.
2. **`alb-sg`** (for the load balancer): default VPC, inbound rule **HTTP, port 80, source 0.0.0.0/0**.
3. **`ec2-asg-sg`** (for the instances): default VPC, inbound rule **HTTP, port 80, source = `alb-sg`** (select the security group, not an IP address).

📸 *Screenshots: `01-alb-security-group.png`, `02-ec2-security-group.png`*

### Step 2: Create the launch template
1. Open **EC2**, then **Launch Templates**, then **Create launch template**.
2. **Name:** `web-server-template`.
3. **AMI:** Amazon Linux 2023. **Instance type:** `t2.micro`.
4. **Key pair:** none. **Security group:** `ec2-asg-sg`.
5. Under **Advanced details**, paste the script from [`source-code/user-data.sh`](source-code/user-data.sh) into **User data**.
6. Click **Create launch template**.

📸 *Screenshots: `03-launch-template-details.png`, `04-launch-template-user-data.png`*

### Step 3: Create the target group
1. Open **Target Groups**, then **Create target group**.
2. Target type **Instances**, name `web-tg`, protocol **HTTP**, port **80**, default VPC.
3. Health check path `/`. Do not register any targets manually, the Auto Scaling Group registers them.

📸 *Screenshot: `06-target-group.png`*

### Step 4: Create the Application Load Balancer
1. Open **Load Balancers**, then **Create load balancer**, then **Application Load Balancer**.
2. **Name:** `web-alb`, **Scheme:** Internet-facing.
3. **Network mapping:** default VPC with two Availability Zones (`ap-south-1a` and `ap-south-1b`).
4. **Security group:** `alb-sg` (remove the default one).
5. **Listener:** HTTP 80, forward to `web-tg`.
6. Click **Create load balancer** and note its **DNS name**.

📸 *Screenshot: `05-load-balancer.png`*

### Step 5: Create the Auto Scaling Group
1. Open **Auto Scaling Groups**, then **Create Auto Scaling group**.
2. **Name:** `web-asg`, **Launch template:** `web-server-template`.
3. Select the default VPC and at least two subnets in different Availability Zones.
4. Attach to the existing target group `web-tg` and turn on **Elastic Load Balancing health checks**.
5. **Group size:** desired **2**, minimum **1**, maximum **4**.
6. **Scaling policy:** target tracking, metric **Average CPU utilization**, target value **50**, instance warmup **120** seconds.
7. Click **Create Auto Scaling group**.

📸 *Screenshots: `07-auto-scaling-group.png`, `08-scaling-policy.png`, `09-asg-instances-inservice.png`*

### Step 6: Test the load balancer
1. Copy the DNS name of `web-alb` and open `http://<alb-dns-name>` in a browser.
2. Refresh several times. The Instance ID on the page changes as the load balancer uses both instances.

### Step 7: Test scale out and scale in
1. Connect to one instance with **EC2 Instance Connect** and generate CPU load:
   ```bash
   stress-ng --cpu 2 --timeout 600s
   ```
2. After about 3 to 5 minutes the CloudWatch alarm goes to **In alarm** and the Auto Scaling Group launches new instances (up to 4).
3. Stop the load. After 10 to 15 minutes the group scales in again and terminates the extra instances.

---

## 🖼️ Screenshots

### 1. ALB security group (`alb-sg`)
![ALB security group](screenshots/01-alb-security-group.png)

### 2. EC2 security group (`ec2-asg-sg`)
![EC2 security group](screenshots/02-ec2-security-group.png)

### 3. Launch template details
![Launch template details](screenshots/03-launch-template-details.png)

### 4. Launch template user data
![Launch template user data](screenshots/04-launch-template-user-data.png)

### 5. Application Load Balancer
![Load balancer](screenshots/05-load-balancer.png)

### 6. Target group
![Target group](screenshots/06-target-group.png)

### 7. Auto Scaling Group (capacity 1 to 4, desired 2)
![Auto Scaling Group](screenshots/07-auto-scaling-group.png)

### 8. Target tracking scaling policy (CPU 50%)
![Scaling policy](screenshots/08-scaling-policy.png)

### 9. Instances in service and healthy
![ASG instances](screenshots/09-asg-instances-inservice.png)

---

## ✅ Testing and Verification

| Test | Expected Result | Status |
|------|-----------------|--------|
| Auto Scaling Group created | Group is at desired capacity (2 instances) | ✅ Passed |
| Instances across Availability Zones | Instances in `ap-south-1a` and `ap-south-1b`, both Healthy | ✅ Passed |
| Scaling policy configured | Target tracking, Average CPU 50%, warmup 120 s | ✅ Passed |
| Open the load balancer DNS name | Page shows an Instance ID, which changes on refresh | ⏳ Test and update this row |
| Scale out under CPU load | CloudWatch alarm fires, new instances launch (up to 4) | ⏳ Test and update this row |
| Scale in after load stops | Extra instances are terminated | ⏳ Test and update this row |

## 🧰 Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Browser shows `ERR_CONNECTION_TIMED_OUT` for the ALB URL | The load balancer is using the wrong security group (for example `default`), or `alb-sg` does not allow HTTP from the internet | In the load balancer **Security** tab use `alb-sg`, and make sure `alb-sg` allows HTTP 80 from `0.0.0.0/0` |
| `503 Service Unavailable` | No healthy targets yet | Wait 2 to 3 minutes and check the target group health |
| Targets stay `unhealthy` | `ec2-asg-sg` does not allow port 80 from `alb-sg`, or the user data failed | Fix the source of the inbound rule and check the instance system log |
| Instances keep terminating and relaunching | User data script fails or health check path is wrong | Check the script and the health check path `/` |
| Scale out does not happen | CPU is not above 50% for long enough | Increase the load and wait 3 to 5 minutes |
| Load balancer creation error | Fewer than two Availability Zones selected | Select at least two subnets in different zones |

## 🔒 Security Considerations
- `ec2-asg-sg` accepts HTTP **only from `alb-sg`**, so instances are not directly reachable from the internet.
- Only port 80 is open on the load balancer. No SSH port is opened and no key pair is used.
- This demo uses HTTP only. For production, add an HTTPS listener with an ACM certificate on the load balancer.
- Account ID, ARNs and personal identifiers were hidden (blurred) in the screenshots.

## 🧹 Cleanup
To avoid charges (the load balancer is billed hourly), delete the resources in this order:
1. **Auto Scaling Group** `web-asg` (this terminates the instances).
2. **Load Balancer** `web-alb`.
3. **Target Group** `web-tg`.
4. **Launch Template** `web-server-template`.
5. **Security Groups**: first `ec2-asg-sg`, then `alb-sg`.

## 📚 Key Learnings
- How launch templates describe the instances an Auto Scaling Group creates.
- How an Application Load Balancer and a target group distribute traffic.
- How target tracking scaling uses CloudWatch metrics to scale out and in.
- How to restrict instance access with security group references.
- How to troubleshoot health checks and clean up AWS resources.

## 🏁 Conclusion
An Auto Scaling Group with two to four EC2 instances was created behind an Application Load Balancer in the Mumbai region, with a target tracking policy that keeps average CPU near 50%. This project gave hands-on experience with high availability and automatic scaling on AWS.

---

<div align="center">

**Made by Shubham Akbari** | Intern ID: CIS258 | CodTech IT Solutions

</div>
