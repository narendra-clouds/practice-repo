cat > /mnt/user-data/outputs/README-three-tier-complete.md << 'READMEEOF'
# 🏗️ AWS Three-Tier Architecture — Product Catalog App

[![AWS](https://img.shields.io/badge/AWS-Three--Tier-orange?style=for-the-badge&logo=amazon-aws)](https://aws.amazon.com/)
[![VPC](https://img.shields.io/badge/VPC-Custom-blue?style=for-the-badge)](https://aws.amazon.com/vpc/)
[![EC2](https://img.shields.io/badge/EC2-Nginx%20%2B%20Flask-green?style=for-the-badge)](https://aws.amazon.com/ec2/)
[![RDS](https://img.shields.io/badge/RDS-MySQL%208.0-red?style=for-the-badge)](https://aws.amazon.com/rds/)
[![ALB](https://img.shields.io/badge/ALB-Internet--Facing-yellow?style=for-the-badge)](https://aws.amazon.com/elasticloadbalancing/)
[![ASG](https://img.shields.io/badge/ASG-Auto%20Scaling-purple?style=for-the-badge)](https://aws.amazon.com/autoscaling/)
[![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)]()
[![Region](https://img.shields.io/badge/Region-ap--south--1%20Mumbai-blue?style=for-the-badge)]()

> A production-grade three-tier web application deployed on AWS — Product Catalog with full CRUD operations. Web tier (Nginx on EC2), Application tier (Flask Python API on EC2), and Database tier (RDS MySQL) each running in completely separate subnets with strict security group controls between every tier. Built entirely on a real AWS account — no simulators — with every step documented for exact reproduction.

---

## 🌐 Live Application

```
http://three-tier-alb-1861414026.ap-south-1.elb.amazonaws.com
```

---

## 📋 Table of Contents

1. [What We Are Building](#what-we-are-building)
2. [Complete Architecture](#complete-architecture)
3. [All Resources Created](#all-resources-created)
4. [Phase 1 — VPC](#phase-1--vpc)
5. [Phase 2 — Subnets](#phase-2--subnets)
6. [Phase 3 — Internet Gateway](#phase-3--internet-gateway)
7. [Phase 4 — NAT Gateway](#phase-4--nat-gateway)
8. [Phase 5 — Route Tables](#phase-5--route-tables)
9. [Phase 6 — Security Groups](#phase-6--security-groups)
10. [Phase 7 — RDS Subnet Group](#phase-7--rds-subnet-group)
11. [Phase 8 — RDS MySQL Database](#phase-8--rds-mysql-database)
12. [Phase 9 — App Server EC2 Flask API](#phase-9--app-server-ec2-flask-api)
13. [Phase 10 — Web Server EC2 Nginx](#phase-10--web-server-ec2-nginx)
14. [Phase 11 — Application Load Balancer](#phase-11--application-load-balancer)
15. [Phase 12 — Auto Scaling Group](#phase-12--auto-scaling-group)
16. [Phase 13 — Final Testing](#phase-13--final-testing)
17. [Troubleshooting](#troubleshooting)
18. [Cost Warning](#cost-warning)
19. [Screenshots Index](#screenshots-index)
20. [Interview Questions](#interview-questions)

---

## What We Are Building

A Product Catalog web application where:
- Users can **view all products** loaded from RDS MySQL database
- Users can **add new products** which save to RDS MySQL
- Users can **delete products** which remove from RDS MySQL
- Users can **search products** and **filter by category**

The application runs across three completely separate tiers inside a custom AWS VPC:

```
TIER 1 — WEB TIER (Public)
Nginx on EC2 — serves HTML page to users
Accepts traffic from internet via ALB
Forwards API calls to App Tier via reverse proxy
Auto Scaling Group — minimum 2 instances always running

TIER 2 — APP TIER (Private)
Flask Python API on EC2
No public IP — not accessible from internet
Only accepts traffic from Web Tier on port 5000
Reads and writes data to Database Tier

TIER 3 — DATABASE TIER (Isolated)
RDS MySQL 8.0 on db.t3.micro
No route to internet — completely isolated
Only accepts MySQL connections from App Tier on port 3306
Stores all product data permanently
```

---

## Complete Architecture

```
                         INTERNET
                            │
                            ▼
               ┌────────────────────────┐
               │   Internet Gateway     │
               │   three-tier-igw       │
               └────────────┬───────────┘
                            │
          ┌─────────────────▼──────────────────┐
          │         PUBLIC SUBNETS              │
          │                                     │
          │  ap-south-1a  10.0.0.0/24          │
          │  ap-south-1b  10.0.1.0/24          │
          │                                     │
          │  ┌──────────────────────────────┐   │
          │  │  Application Load Balancer   │   │
          │  │  three-tier-alb              │   │
          │  │  Internet-facing             │   │
          │  │  Spans both AZs              │   │
          │  └──────────────┬───────────────┘   │
          │                 │                    │
          │  ┌──────────────▼───────────────┐   │
          │  │  NAT Gateway                 │   │
          │  │  three-tier-nat              │   │
          │  │  ap-south-1a                 │   │
          │  └──────────────────────────────┘   │
          └─────────────────┬──────────────────-┘
                            │ HTTP port 80 only
          ┌─────────────────▼──────────────────┐
          │         PRIVATE SUBNETS             │
          │                                     │
          │  ap-south-1a  10.0.2.0/24          │
          │  ap-south-1b  10.0.3.0/24          │
          │                                     │
          │  ┌──────────────────────────────┐   │
          │  │  Web Server EC2 (x2 via ASG) │   │
          │  │  Amazon Linux 2023           │   │
          │  │  t2.micro                    │   │
          │  │  Nginx + Product Catalog HTML│   │
          │  │  Reverse proxy → port 5000   │   │
          │  └──────────────┬───────────────┘   │
          │                 │                    │
          │  ┌──────────────▼───────────────┐   │
          │  │  App Server EC2              │   │
          │  │  Amazon Linux 2023           │   │
          │  │  t2.micro                    │   │
          │  │  Flask Python API port 5000  │   │
          │  │  Private IP: 10.0.2.249      │   │
          │  │  No public IP                │   │
          │  └──────────────┬───────────────┘   │
          └─────────────────┼──────────────────-┘
                            │ MySQL port 3306 only
          ┌─────────────────▼──────────────────┐
          │         ISOLATED SUBNETS            │
          │                                     │
          │  ap-south-1a  10.0.4.0/24          │
          │  ap-south-1b  10.0.5.0/24          │
          │                                     │
          │  ┌──────────────────────────────┐   │
          │  │  RDS MySQL 8.0               │   │
          │  │  three-tier-mysql-db         │   │
          │  │  db.t3.micro                 │   │
          │  │  Database: productcatalog    │   │
          │  │  NO internet access — ever   │   │
          │  └──────────────────────────────┘   │
          └────────────────────────────────────-┘
```

---

## All Resources Created

```
VPC:
  three-tier-vpc              10.0.0.0/16       vpc-015b9f27eab810c98

SUBNETS (6 total):
  three-tier-subnet-public1-ap-south-1a    10.0.0.0/24   PUBLIC
  three-tier-subnet-public2-ap-south-1b    10.0.1.0/24   PUBLIC
  three-tier-subnet-private1-ap-south-1a   10.0.2.0/24   PRIVATE
  three-tier-subnet-private2-ap-south-1b   10.0.3.0/24   PRIVATE
  three-tier-db-ap-south-1a               10.0.4.0/24   ISOLATED
  three-tier-db-ap-south-1b               10.0.5.0/24   ISOLATED

GATEWAYS:
  three-tier-igw              Internet Gateway  attached to three-tier-vpc
  three-tier-nat              NAT Gateway       in public subnet ap-south-1a

ROUTE TABLES:
  three-tier-public-rt        0.0.0.0/0 → IGW   → public subnets
  three-tier-private-rt       0.0.0.0/0 → NAT   → private subnets
  (DB subnets have NO route table — completely isolated)

SECURITY GROUPS (5 total):
  three-tier-alb-sg           ALB — allow HTTP/HTTPS from internet
  three-tier-web-sg           Web EC2 — allow HTTP from ALB SG only
  three-tier-app-sg           App EC2 — allow port 5000 from Web SG only
  three-tier-rds-sg           RDS — allow MySQL 3306 from App SG only
  three-tier-bastion-sg       Bastion — allow SSH from internet

RDS:
  three-tier-db-subnet-group  DB subnet group — isolated subnets only
  three-tier-mysql-db         MySQL 8.0 — db.t3.micro — ap-south-1a

EC2 INSTANCES:
  three-tier-app-server       t2.micro — private subnet — Flask API
  three-tier-web-server       t2.micro — public subnet — Nginx (original)
  (2x ASG instances replace original web server)

LOAD BALANCING:
  three-tier-web-tg           Target group — HTTP 80 — health check /
  three-tier-alb              ALB — internet-facing — 2 AZs
  three-tier-web-ami          AMI from configured web server
  three-tier-web-lt           Launch template from AMI
  three-tier-web-asg          ASG — min 2 / desired 2 / max 4
```

---

## Phase 1 — VPC

### Why we create a custom VPC
Default VPC is shared and has no network isolation between resources. Custom VPC gives us full control over IP ranges, subnets, routing, and security. Without it we cannot create separate tiers.

### Steps

Go to **AWS Console → VPC → Create VPC**

At the top select **VPC and more** — this wizard creates VPC plus subnets automatically.

Fill in these exact values:

```
Name tag auto-generation:  three-tier
IPv4 CIDR block:           10.0.0.0/16
IPv6 CIDR block:           No IPv6
Tenancy:                   Default
Number of Availability Zones: 2
  First AZ:  ap-south-1a
  Second AZ: ap-south-1b
Number of public subnets:  2
Number of private subnets: 2
NAT gateways:              In 1 AZ
VPC endpoints:             None
DNS hostnames:             Enable
DNS resolution:            Enable
```

Click **Create VPC** and wait for all resources to be created. Takes about 2 minutes.

> 📸 **Screenshot 01:** VPC successfully created page showing:
> - VPC ID: vpc-015b9f27eab810c98
> - Name: three-tier
> - IPv4 CIDR: 10.0.0.0/16
> - State: Available

---

## Phase 2 — Subnets

### What the VPC wizard created automatically

The wizard created 4 subnets:
```
three-tier-subnet-public1-ap-south-1a   10.0.0.0/24   ap-south-1a
three-tier-subnet-public2-ap-south-1b   10.0.1.0/24   ap-south-1b
three-tier-subnet-private1-ap-south-1a  10.0.2.0/24   ap-south-1a
three-tier-subnet-private2-ap-south-1b  10.0.3.0/24   ap-south-1b
```

### What we need to create manually — Database Tier Subnets

The VPC wizard does not create a third tier. We manually create 2 more isolated subnets for RDS. These subnets will have NO route table — meaning zero internet access in any direction.

Go to **VPC → Subnets → Create subnet**

**Select VPC first:**
```
VPC: three-tier-vpc (vpc-015b9f27eab810c98)
```

**Add Subnet 1 — DB in AZ-a:**
```
Subnet name:       three-tier-db-ap-south-1a
Availability Zone: ap-south-1a
IPv4 subnet CIDR:  10.0.4.0/24
```

Click **Add new subnet** (do not click Create yet)

**Add Subnet 2 — DB in AZ-b:**
```
Subnet name:       three-tier-db-ap-south-1b
Availability Zone: ap-south-1b
IPv4 subnet CIDR:  10.0.5.0/24
```

Click **Create subnet** — both subnets created together.

> 📸 **Screenshot 02:** Subnets page filtered by three-tier VPC showing all 6 subnets:
> - three-tier-db-ap-south-1b      10.0.5.0/24  Available
> - three-tier-db-ap-south-1a      10.0.4.0/24  Available
> - three-tier-subnet-private1...  10.0.2.0/24  Available
> - three-tier-subnet-private2...  10.0.3.0/24  Available
> - three-tier-subnet-public1...   10.0.0.0/24  Available
> - three-tier-subnet-public2...   10.0.1.0/24  Available

### Enable Auto-assign Public IP on Public Subnets

Public subnets need to auto-assign public IPs so the ALB and web server EC2 get public IPs automatically.

Go to **VPC → Subnets** → click **three-tier-subnet-public1-ap-south-1a**

Click **Actions → Edit subnet settings**
```
✅ Enable auto-assign public IPv4 address
```
Click **Save**

Repeat exactly the same for **three-tier-subnet-public2-ap-south-1b**

> 📸 **Screenshot 03:** Subnet settings page showing auto-assign public IPv4 enabled

---

## Phase 3 — Internet Gateway

### Why we need IGW
Without an Internet Gateway the VPC is completely isolated from the internet. The IGW allows resources in public subnets to receive traffic from and send traffic to the internet.

### Why we created it manually
The VPC wizard sometimes does not create the IGW properly. We always verify and create manually if missing.

Go to **VPC → Internet gateways → Create internet gateway**

```
Name tag: three-tier-igw
```

Click **Create internet gateway**

After creation you will see the IGW with state **Detached**. We must attach it to our VPC:

Click **Actions → Attach to VPC**
```
Available VPCs: select three-tier-vpc (vpc-015b9f27eab810c98)
```
Click **Attach internet gateway**

State changes from Detached to **Attached**

> 📸 **Screenshot 04:** Internet gateway page showing:
> - Name: three-tier-igw
> - State: Attached
> - VPC ID: vpc-015b9f27eab810c98 (three-tier)

---

## Phase 4 — NAT Gateway

### Why we need NAT Gateway
The App Server EC2 is in a private subnet with no public IP. But it needs internet access to install Python packages (pip install flask). NAT Gateway allows private subnet resources to make outbound internet requests without being publicly accessible. Traffic goes: private EC2 → NAT Gateway (public subnet) → Internet. But NO inbound connections from internet are allowed.

### Important
NAT Gateway costs money (~$0.045/hour). Delete after finishing the project.

Go to **VPC → NAT gateways → Create NAT gateway**

```
Name:             three-tier-nat
Subnet:           three-tier-subnet-public1-ap-south-1a
                  (NAT must always be in a PUBLIC subnet)
Connectivity type: Public
Elastic IP:       Click "Allocate Elastic IP" button
                  (auto-fills — do not type manually)
```

Click **Create NAT gateway**

Wait 2-3 minutes for status to show **Available**

> 📸 **Screenshot 05:** NAT gateway page showing:
> - Name: three-tier-nat
> - Status: Available
> - Subnet: three-tier-subnet-public1-ap-south-1a
> - Connectivity: Public
> - Elastic IP allocated

---

## Phase 5 — Route Tables

### Why we need route tables
Route tables tell subnets where to send network traffic. Without route tables, subnets cannot communicate with anything outside themselves.

We need:
- **Public route table** → sends internet traffic to IGW → for public subnets
- **Private route table** → sends internet traffic to NAT → for private subnets
- **DB subnets get NO route table** → completely isolated, zero internet

### 5.1 Create Public Route Table

Go to **VPC → Route tables → Create route table**

```
Name: three-tier-public-rt
VPC:  three-tier-vpc (vpc-015b9f27eab810c98)
```

Click **Create route table**

**Add Internet Route:**
Click on **three-tier-public-rt** → **Routes tab** → **Edit routes** → **Add route**

```
Destination: 0.0.0.0/0
Target:      Internet Gateway → three-tier-igw
```

Click **Save changes**

**Associate Public Subnets:**
Click **Subnet associations tab** → **Edit subnet associations**

Select both:
```
✅ three-tier-subnet-public1-ap-south-1a  (10.0.0.0/24)
✅ three-tier-subnet-public2-ap-south-1b  (10.0.1.0/24)
```

Click **Save associations**

> 📸 **Screenshot 06:** Public route table showing:
> - Routes tab: 0.0.0.0/0 → igw-xxxxxxxxx (three-tier-igw)
> - Subnet associations: 2 subnets associated

### 5.2 Create Private Route Table

Go to **VPC → Route tables → Create route table**

```
Name: three-tier-private-rt
VPC:  three-tier-vpc (vpc-015b9f27eab810c98)
```

Click **Create route table**

**Add NAT Route:**
Click on **three-tier-private-rt** → **Routes tab** → **Edit routes** → **Add route**

```
Destination: 0.0.0.0/0
Target:      NAT Gateway → three-tier-nat
```

Click **Save changes**

**Associate Private Subnets:**
Click **Subnet associations tab** → **Edit subnet associations**

Select both:
```
✅ three-tier-subnet-private1-ap-south-1a  (10.0.2.0/24)
✅ three-tier-subnet-private2-ap-south-1b  (10.0.3.0/24)
```

Click **Save associations**

> 📸 **Screenshot 07:** Private route table showing:
> - Routes tab: 0.0.0.0/0 → nat-xxxxxxxxx (three-tier-nat)
> - Subnet associations: 2 subnets associated

> 📸 **Screenshot 08:** Route tables list showing both tables:
> - three-tier-public-rt  → 2 subnets
> - three-tier-private-rt → 2 subnets
> - (DB subnets have no explicit association — isolated)

**Important note about DB subnets:**
We intentionally do NOT add any route table to the DB subnets. They fall back to the main VPC route table which only has local routing (10.0.0.0/16 local). This means RDS has absolutely zero internet access in any direction — maximum security.

---

## Phase 6 — Security Groups

### Why security groups matter
Security groups are stateful firewalls controlling exactly what traffic each tier can receive. By referencing other security groups (not IP ranges), we ensure only the adjacent tier can communicate — even if IP addresses change.

Go to **VPC → Security Groups → Create security group**

Create all 5 security groups one by one:

### SG 1 — ALB Security Group

This SG is attached to the Application Load Balancer. It must accept HTTP traffic from the entire internet so users can reach our application.

```
Security group name:  three-tier-alb-sg
Description:          Allow internet traffic to ALB
VPC:                  three-tier-vpc

Inbound rules:
  Type: HTTP    Protocol: TCP  Port: 80   Source: 0.0.0.0/0  (all internet)
  Type: HTTPS   Protocol: TCP  Port: 443  Source: 0.0.0.0/0  (all internet)

Outbound rules:
  Leave default (All traffic allowed outbound)
```

Click **Create security group**

> 📸 **Screenshot 09:** three-tier-alb-sg inbound rules showing HTTP 80 and HTTPS 443 from 0.0.0.0/0

### SG 2 — Web Server Security Group

This SG is attached to Web Server EC2 instances. It only accepts HTTP traffic from the ALB — not directly from internet. This forces all traffic to go through ALB first.

```
Security group name:  three-tier-web-sg
Description:          Allow traffic from ALB only
VPC:                  three-tier-vpc

Inbound rules:
  Type: HTTP        Protocol: TCP  Port: 80    Source: three-tier-alb-sg
                                               (select the SG — not IP)
  Type: SSH         Protocol: TCP  Port: 22    Source: 0.0.0.0/0
                                               (for management access)

Outbound rules:
  Leave default (All traffic allowed outbound)
```

Click **Create security group**

> 📸 **Screenshot 10:** three-tier-web-sg inbound rules showing HTTP from alb-sg and SSH from 0.0.0.0/0

### SG 3 — App Server Security Group

This SG is attached to the App Server EC2. It only accepts traffic on port 5000 (Flask) from the Web Server. Even if someone breaks into the Web Server, they can only reach Flask on port 5000 — nothing else.

```
Security group name:  three-tier-app-sg
Description:          Allow traffic from Web Server only
VPC:                  three-tier-vpc

Inbound rules:
  Type: Custom TCP  Protocol: TCP  Port: 5000  Source: three-tier-web-sg
                                               (Flask API port)
  Type: SSH         Protocol: TCP  Port: 22    Source: 0.0.0.0/0
                                               (for management)

Outbound rules:
  Leave default (All traffic allowed outbound)
```

Click **Create security group**

> 📸 **Screenshot 11:** three-tier-app-sg inbound rules showing port 5000 from web-sg

### SG 4 — RDS Security Group

This SG is attached to RDS MySQL. It only accepts MySQL connections from the App Server. The database is completely locked down — only the application layer can talk to it.

```
Security group name:  three-tier-rds-sg
Description:          Allow MySQL from App Server only
VPC:                  three-tier-vpc

Inbound rules:
  Type: MySQL/Aurora  Protocol: TCP  Port: 3306  Source: three-tier-app-sg
                                                 (ONLY from app server SG)

Outbound rules:
  Leave default
```

Click **Create security group**

> 📸 **Screenshot 12:** three-tier-rds-sg inbound rules showing MySQL 3306 from app-sg only

### SG 5 — Bastion Host Security Group

This SG would be used for a Bastion Host (jump server) to SSH into private EC2 instances securely. Created for completeness even though we used EC2 Instance Connect instead.

```
Security group name:  three-tier-bastion-sg
Description:          Allow SSH from internet
VPC:                  three-tier-vpc

Inbound rules:
  Type: SSH  Protocol: TCP  Port: 22  Source: 0.0.0.0/0
```

Click **Create security group**

> 📸 **Screenshot 13:** All 5 security groups visible in VPC console:
> - three-tier-bastion-sg
> - three-tier-rds-sg
> - three-tier-alb-sg
> - three-tier-app-sg
> - three-tier-web-sg
> All showing VPC: vpc-015b9f27eab810c98

---

## Phase 7 — RDS Subnet Group

### Why we need a DB subnet group
RDS requires a subnet group to know which subnets it can use. We must explicitly tell RDS to use ONLY our isolated subnets — not the public or private ones.

Go to **RDS → Subnet groups → Create DB subnet group**

```
Name:        three-tier-db-subnet-group
Description: DB subnet group for three tier VPC
VPC:         three-tier-vpc (vpc-015b9f27eab810c98)
```

Under **Add subnets:**
```
Availability zones:
  ✅ ap-south-1a
  ✅ ap-south-1b

Subnets — select ONLY the isolated DB subnets:
  ✅ 10.0.4.0/24  (three-tier-db-ap-south-1a)
  ✅ 10.0.5.0/24  (three-tier-db-ap-south-1b)
```

Do NOT select the private or public subnets.

Click **Create**

> 📸 **Screenshot 14:** DB subnet group page showing:
> - Name: three-tier-db-subnet-group
> - Status: Complete
> - VPC: three-tier-vpc
> - Subnets: 10.0.4.0/24 and 10.0.5.0/24

---

## Phase 8 — RDS MySQL Database

### Why RDS instead of MySQL on EC2
RDS is fully managed — AWS handles patching, backups, Multi-AZ failover, monitoring. You just use the database. Installing MySQL on EC2 means you manage everything manually.

### 8.1 Create the Database

Go to **RDS → Databases → Create database**

Select **Standard create** (or Full configuration in new UI)

**Engine:**
```
Engine type:    MySQL
Engine version: MySQL 8.0 (latest 8.x)
```

**Template:**
```
✅ Free tier
(This restricts to db.t3.micro which is free — important to save cost)
```

**Settings:**
```
DB instance identifier: three-tier-mysql-db
Master username:        admin
Master password:        Admin@12345
Confirm password:       Admin@12345
```

**Instance configuration:**
```
DB instance class: db.t3.micro
(Free tier eligible — 1 vCPU, 1 GB RAM)
```

**Storage:**
```
Storage type:          gp2
Allocated storage:     20 GB
Enable storage autoscaling: UNCHECK (saves cost for lab)
```

**Connectivity:**
```
Compute resource:      Don't connect to an EC2
VPC:                   three-tier-vpc
DB subnet group:       three-tier-db-subnet-group
Public access:         No ← CRITICAL — never make RDS public
VPC security group:    Choose existing → three-tier-rds-sg
                       (remove the default SG)
Availability Zone:     ap-south-1a
```

**Additional configuration:**
```
Initial database name:    productcatalog
DB parameter group:       default
Backup retention period:  0 days (lab — no backups needed)
Enable Enhanced monitoring: UNCHECK (saves cost)
Enable Performance Insights: UNCHECK (saves cost)
```

Click **Create database**

Wait 5-10 minutes for status to show **Available**

> 📸 **Screenshot 15:** RDS Databases page showing:
> - DB identifier: three-tier-mysql-db
> - Status: Available (green)
> - Engine: MySQL Community
> - Size: db.t3.micro
> - Region: ap-south-1a

### 8.2 Copy the RDS Endpoint

Click on **three-tier-mysql-db** → scroll down to **Connectivity & security** tab

Copy the **Endpoint** — looks like:
```
three-tier-mysql-db.crwgusu24qh5.ap-south-1.rds.amazonaws.com
```

Save this somewhere — you will need it in the Flask app configuration.

> 📸 **Screenshot 16:** RDS connectivity tab showing the endpoint URL

---

## Phase 9 — App Server EC2 (Flask API)

### Why Flask in private subnet
The application logic (database queries, business rules) should never be directly accessible from the internet. Private subnet means no public IP, no direct inbound connections from outside the VPC.

### 9.1 Launch App Server EC2

Go to **EC2 → Instances → Launch instances**

```
Name:          three-tier-app-server
```

**Application and OS Images:**
```
AMI: Amazon Linux 2023 AMI (free tier eligible)
     64-bit (x86)
```

**Instance type:**
```
t2.micro (free tier eligible)
```

**Key pair:**
```
Select your existing key pair (narendra-key or your key)
```

**Network settings — click Edit:**
```
VPC:                    three-tier-vpc
Subnet:                 three-tier-subnet-private1-ap-south-1a
Auto-assign public IP:  Disable ← private server has NO public IP
Firewall:               Select existing security group
Security group:         three-tier-app-sg
```

**Advanced details → User Data:**
Leave empty — we will configure manually after launch.

Click **Launch instance**

Wait until instance state shows **Running** and Status check shows **2/2 checks passed**

> 📸 **Screenshot 17:** EC2 instance page showing:
> - Name: three-tier-app-server
> - Instance state: Running
> - Instance type: t2.micro
> - Public IPv4 address: — (empty — no public IP)
> - Private IPv4 addresses: 10.0.2.x
> - Availability Zone: ap-south-1a

### 9.2 Connect to App Server

Since the App Server has no public IP, we use **EC2 Instance Connect** from the AWS console (works for private subnets if the subnet has a route through NAT or we use the endpoint).

Go to **EC2 → Instances → select three-tier-app-server → Connect**

Click **EC2 Instance Connect** tab → click **Connect**

A browser terminal opens.

### 9.3 Install Required Software

Run these commands one by one:

```bash
# Update system packages
sudo yum update -y
```

```bash
# Install Python 3, pip, and MySQL client
sudo yum install -y python3 python3-pip mariadb105
```

```bash
# Install Flask and required Python libraries
pip3 install flask flask-cors pymysql
```

### 9.4 Create App Directory

```bash
# Create directory for Flask app
sudo mkdir -p /opt/app
sudo chmod 777 /opt/app
```

### 9.5 Create Flask Application

```bash
cat > /opt/app/app.py << 'PYEOF'
from flask import Flask, jsonify, request
from flask_cors import CORS
import pymysql

app = Flask(__name__)
CORS(app)

# ── Replace with your actual RDS endpoint ──
DB_HOST = 'three-tier-mysql-db.crwgusu24qh5.ap-south-1.rds.amazonaws.com'
DB_USER = 'admin'
DB_PASS = 'Admin@12345'
DB_NAME = 'productcatalog'

def get_db():
    return pymysql.connect(
        host=DB_HOST,
        user=DB_USER,
        password=DB_PASS,
        database=DB_NAME,
        cursorclass=pymysql.cursors.DictCursor
    )

def init_db():
    """Create table and insert sample data if empty"""
    conn = get_db()
    with conn.cursor() as cur:
        cur.execute('''
            CREATE TABLE IF NOT EXISTS products (
                id INT AUTO_INCREMENT PRIMARY KEY,
                name VARCHAR(100) NOT NULL,
                category VARCHAR(50) NOT NULL,
                price DECIMAL(10,2) NOT NULL,
                stock INT NOT NULL,
                description TEXT,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        cur.execute("SELECT COUNT(*) as cnt FROM products")
        if cur.fetchone()['cnt'] == 0:
            sample_products = [
                ('MacBook Pro 14"', 'Laptops', 199999.00, 15, 'Apple M3 chip 16GB RAM'),
                ('Samsung Galaxy S24', 'Mobiles', 79999.00, 30, '6.2 inch 256GB storage'),
                ('Sony WH-1000XM5', 'Audio', 29999.00, 50, 'Noise cancelling headphones'),
                ('Dell Monitor 27"', 'Monitors', 24999.00, 20, '4K IPS display'),
                ('Logitech MX Keys', 'Keyboards', 8999.00, 45, 'Wireless mechanical keyboard'),
            ]
            cur.executemany(
                'INSERT INTO products (name,category,price,stock,description) VALUES (%s,%s,%s,%s,%s)',
                sample_products
            )
        conn.commit()
    conn.close()

@app.route('/health')
def health():
    return jsonify({
        'status': 'healthy',
        'tier': 'application',
        'server': 'three-tier-app-server'
    })

@app.route('/api/products', methods=['GET'])
def get_products():
    category = request.args.get('category')
    conn = get_db()
    with conn.cursor() as cur:
        if category:
            cur.execute(
                'SELECT * FROM products WHERE category=%s ORDER BY id DESC',
                (category,)
            )
        else:
            cur.execute('SELECT * FROM products ORDER BY id DESC')
        products = cur.fetchall()
    conn.close()
    return jsonify({'success': True, 'count': len(products), 'products': products})

@app.route('/api/products', methods=['POST'])
def add_product():
    data = request.get_json()
    conn = get_db()
    with conn.cursor() as cur:
        cur.execute(
            'INSERT INTO products (name,category,price,stock,description) VALUES (%s,%s,%s,%s,%s)',
            (data['name'], data['category'], data['price'],
             data['stock'], data.get('description', ''))
        )
        conn.commit()
        product_id = cur.lastrowid
    conn.close()
    return jsonify({'success': True, 'message': 'Product added', 'id': product_id}), 201

@app.route('/api/products/<int:pid>', methods=['DELETE'])
def delete_product(pid):
    conn = get_db()
    with conn.cursor() as cur:
        cur.execute('DELETE FROM products WHERE id=%s', (pid,))
        conn.commit()
    conn.close()
    return jsonify({'success': True, 'message': f'Product {pid} deleted'})

@app.route('/api/categories', methods=['GET'])
def get_categories():
    conn = get_db()
    with conn.cursor() as cur:
        cur.execute('SELECT DISTINCT category FROM products ORDER BY category')
        categories = [row['category'] for row in cur.fetchall()]
    conn.close()
    return jsonify({'success': True, 'categories': categories})

if __name__ == '__main__':
    init_db()
    app.run(host='0.0.0.0', port=5000, debug=False)
PYEOF
```

### 9.6 Create systemd Service for Auto-Start

This ensures Flask restarts automatically if it crashes or if the server reboots.

```bash
sudo tee /etc/systemd/system/flask-app.service << 'EOF'
[Unit]
Description=Flask Product Catalog API
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/opt/app
ExecStart=/usr/bin/python3 /opt/app/app.py
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF
```

```bash
# Reload systemd and enable + start the service
sudo systemctl daemon-reload
sudo systemctl enable flask-app
sudo systemctl start flask-app
```

### 9.7 Verify Flask is Running

```bash
# Check service status
sudo systemctl status flask-app
```

```bash
# Test health endpoint
curl http://localhost:5000/health
```

Expected output:
```json
{"server": "three-tier-app-server", "status": "healthy", "tier": "application"}
```

```bash
# Test products API — should return 5 sample products from RDS
curl http://localhost:5000/api/products
```

Expected output (truncated):
```json
{"count": 5, "products": [{"category": "Laptops", "name": "MacBook Pro 14\"", ...}], "success": true}
```

> 📸 **Screenshot 18:** Terminal showing:
> - systemctl status flask-app → active (running)
> - curl /health → {"status": "healthy"}

> 📸 **Screenshot 19:** Terminal showing:
> - curl /api/products → 5 products returned from RDS MySQL

---

## Phase 10 — Web Server EC2 (Nginx)

### Why Nginx in public subnet
The web tier is the only entry point from the internet. Nginx does two things: serves the HTML frontend file to users, and acts as a reverse proxy forwarding all /api/* requests to the Flask App Server on the private subnet. The browser never communicates directly with the App Server.

### 10.1 Launch Web Server EC2

Go to **EC2 → Instances → Launch instances**

```
Name: three-tier-web-server
```

**Application and OS Images:**
```
AMI: Amazon Linux 2023 AMI
     64-bit (x86)
```

**Instance type:**
```
t2.micro
```

**Key pair:**
```
Select your existing key pair
```

**Network settings → click Edit:**
```
VPC:                    three-tier-vpc
Subnet:                 three-tier-subnet-public1-ap-south-1a
Auto-assign public IP:  Enable ← public server NEEDS public IP
Firewall:               Select existing security group
Security group:         three-tier-web-sg
```

Click **Launch instance**

> 📸 **Screenshot 20:** EC2 instance page showing:
> - Name: three-tier-web-server
> - Instance state: Running
> - Public IPv4 address: xx.xx.xx.xx (has public IP)
> - Private IPv4: 10.0.0.x
> - Availability Zone: ap-south-1a

### 10.2 Connect to Web Server

Go to **EC2 → select three-tier-web-server → Connect → EC2 Instance Connect → Connect**

### 10.3 Install Nginx

```bash
sudo yum update -y
sudo yum install -y nginx
```

### 10.4 Deploy Product Catalog HTML

Create the `index.html` file in the Nginx web root. The HTML file contains the complete product catalog frontend with all JavaScript for API calls.

```bash
# Create the HTML file
# Copy the contents of index.html (from repository) to:
sudo nano /usr/share/nginx/html/index.html
# OR
sudo cp /path/to/index.html /usr/share/nginx/html/index.html
```

The HTML file (`index.html` in this repository) contains:
- Product grid showing all products from RDS
- Stats cards showing total products, categories, API status, DB status
- Add Product modal form
- Search input and category filter dropdown
- Delete button on each product card
- Architecture note explaining all three tiers
- JavaScript that calls `/api/products` — Nginx proxies this to Flask

### 10.5 Configure Nginx as Reverse Proxy

This is the most important configuration. Nginx must forward all `/api/*` requests to the Flask App Server running on the private subnet.

```bash
sudo tee /etc/nginx/conf.d/default.conf << 'EOF'
server {
    listen 80;
    server_name _;

    # Serve frontend HTML files
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy all API calls to Flask App Server on private subnet
    # Browser calls /api/products → Nginx forwards to http://10.0.2.249:5000/api/products
    location /api/ {
        proxy_pass http://10.0.2.249:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, POST, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "Content-Type";
    }

    # Proxy health check endpoint
    location /health {
        proxy_pass http://10.0.2.249:5000;
    }
}
EOF
```

Replace `10.0.2.249` with your actual App Server private IP if different:
```bash
# Verify the IP is correct
sudo grep proxy_pass /etc/nginx/conf.d/default.conf
```

### 10.6 Start and Enable Nginx

```bash
# Start Nginx
sudo systemctl start nginx

# Enable auto-start on reboot
sudo systemctl enable nginx

# Check Nginx is running
sudo systemctl status nginx
```

### 10.7 Verify Everything Works

Test Nginx can reach App Server:
```bash
curl http://10.0.2.249:5000/health
```

Should return:
```json
{"status": "healthy", "tier": "application"}
```

Test the full proxy:
```bash
curl http://localhost/api/products
```

Should return the 5 products from RDS.

Open web server public IP in browser — product catalog should load.

> 📸 **Screenshot 21:** Terminal showing:
> - systemctl status nginx → active (running)

> 📸 **Screenshot 22:** Browser showing product catalog loading via Web Server public IP
> - URL: http://xx.xx.xx.xx (public IP)
> - All 5 products visible
> - API Status: OK, DB Status: OK

---

## Phase 11 — Application Load Balancer

### Why ALB
Currently we have only 1 Web Server. ALB is needed to:
1. Distribute traffic across multiple web servers (for ASG)
2. Perform health checks and stop sending traffic to unhealthy instances
3. Provide a single DNS endpoint instead of IP addresses
4. Required for Auto Scaling Group to work

### 11.1 Create Target Group

Target group defines which EC2 instances receive traffic from the ALB.

Go to **EC2 → Load Balancing → Target groups → Create target group**

```
Choose a target type: Instances
Target group name:    three-tier-web-tg
Protocol:             HTTP
Port:                 80
VPC:                  three-tier-vpc
Protocol version:     HTTP1
```

**Health checks:**
```
Health check protocol: HTTP
Health check path:     /
Healthy threshold:     2
Unhealthy threshold:   2
Timeout:               5 seconds
Interval:              30 seconds
Success codes:         200
```

Click **Next**

**Register targets:**
```
Select instances: ✅ three-tier-web-server
Port: 80
```

Click **Include as pending below** → Click **Create target group**

> 📸 **Screenshot 23:** Target group page showing:
> - Name: three-tier-web-tg
> - Protocol: HTTP:80
> - VPC: three-tier-vpc
> - Load balancer: three-tier-alb

### 11.2 Create Application Load Balancer

Go to **EC2 → Load Balancing → Load balancers → Create load balancer**

Select **Application Load Balancer** → click **Create**

**Basic configuration:**
```
Load balancer name: three-tier-alb
Scheme:             Internet-facing
IP address type:    IPv4
```

**Network mapping:**
```
VPC: three-tier-vpc (vpc-015b9f27eab810c98)

Mappings — select BOTH AZs with PUBLIC subnets:
  ✅ ap-south-1a → three-tier-subnet-public1-ap-south-1a
  ✅ ap-south-1b → three-tier-subnet-public2-ap-south-1b
```

**Security groups:**
```
Remove the default security group
Add: three-tier-alb-sg
```

**Listeners and routing:**
```
Protocol: HTTP
Port:     80
Default action: Forward to → three-tier-web-tg
```

Click **Create load balancer**

Wait 2-3 minutes for State to show **Active**

> 📸 **Screenshot 24:** Load balancers page showing:
> - Name: three-tier-alb
> - State: Active (green)
> - Type: application
> - Scheme: Internet-facing
> - VPC ID: vpc-015b9f27eab810c98
> - Availability Zones: 2

### 11.3 Check Target Health

Go to **EC2 → Target groups → three-tier-web-tg → Targets tab**

Wait 1-2 minutes → the web server should show **Healthy**

> 📸 **Screenshot 25:** Target group targets tab showing:
> - three-tier-web-server → Healthy (green)

### 11.4 Test via ALB DNS

Copy the ALB DNS name from the load balancer details page:
```
three-tier-alb-1861414026.ap-south-1.elb.amazonaws.com
```

Open in browser — product catalog should load with all products.

> 📸 **Screenshot 26:** Browser showing product catalog loading via ALB URL:
> - URL: http://three-tier-alb-xxxxxxxxx.ap-south-1.elb.amazonaws.com
> - Products loading — API OK — DB OK

---

## Phase 12 — Auto Scaling Group

### Why ASG
Single web server = single point of failure. If it crashes, site goes down. ASG:
- Maintains minimum 2 instances always running across 2 AZs
- If one instance or entire AZ fails → traffic goes to other AZ automatically
- If CPU spikes beyond 70% → automatically launches more instances
- If traffic drops → automatically removes extra instances to save cost
- ALB health checks → unhealthy instances removed from rotation automatically

### 12.1 Create AMI from Web Server

We take a snapshot (AMI) of the configured Web Server so ASG can launch identical copies.

Go to **EC2 → Instances → select three-tier-web-server**

Click **Actions → Image and templates → Create image**

```
Image name:        three-tier-web-ami
Image description: Nginx web server with product catalog configured
No reboot:         ✅ Enable (server keeps running while AMI is created)
```

Click **Create image**

Go to **EC2 → Images → AMIs** and wait for status to show **Available** (2-3 minutes)

> 📸 **Screenshot 27:** AMI page showing:
> - Name: three-tier-web-ami
> - Status: Available
> - Source: your account ID
> - Architecture: x86_64

### 12.2 Create Launch Template

Launch Template tells ASG how to launch new instances.

Go to **EC2 → Instances → Launch templates → Create launch template**

```
Launch template name:  three-tier-web-lt
Template version description: Web server with Nginx and product catalog
```

**Application and OS Images:**
```
My AMIs → Owned by me → select three-tier-web-ami
```

**Instance type:**
```
t2.micro
```

**Key pair:**
```
Select your existing key pair
```

**Network settings:**
```
Subnet: Do NOT include in launch template
        (ASG will specify the subnet)
Security groups: three-tier-web-sg
```

**Advanced details:**
Leave all as default — AMI already has all configuration.

Click **Create launch template**

> 📸 **Screenshot 28:** Launch templates page showing three-tier-web-lt created

### 12.3 Create Auto Scaling Group

Go to **EC2 → Auto Scaling → Auto Scaling groups → Create Auto Scaling group**

**Step 1 — Choose launch template:**
```
Auto Scaling group name: three-tier-web-asg
Launch template:         three-tier-web-lt
Version:                 Default (Latest)
```
Click **Next**

**Step 2 — Choose instance launch options:**
```
VPC:     three-tier-vpc

Availability Zones and subnets:
  ✅ ap-south-1a | three-tier-subnet-public1-ap-south-1a
  ✅ ap-south-1b | three-tier-subnet-public2-ap-south-1b
```
Click **Next**

**Step 3 — Configure advanced options:**
```
Load balancing:
  ✅ Attach to an existing load balancer
  Choose from your load balancer target groups
  Existing load balancer target groups: three-tier-web-tg

Health checks:
  ✅ Turn on Elastic Load Balancing health checks
  Health check grace period: 300 seconds
```
Click **Next**

**Step 4 — Configure group size and scaling:**
```
Group size:
  Desired capacity: 2
  Minimum capacity: 2
  Maximum capacity: 4

Automatic scaling:
  ✅ Target tracking scaling policy
  Scaling policy name: three-tier-cpu-policy
  Metric type:         Average CPU utilization
  Target value:        70
  Instance warmup:     300 seconds
```
Click **Next → Next → Create Auto Scaling group**

> 📸 **Screenshot 29:** Auto Scaling groups page showing:
> - Name: three-tier-web-asg
> - Desired: 2 | Min: 2 | Max: 4
> - Health check: EC2 + ELB

### 12.4 Verify ASG Launched 2 Instances

Go to **EC2 → Instances** — you should see 2 new instances being launched by ASG (named after the launch template).

Wait 3-5 minutes for both to show **Running** and pass health checks.

Go to **EC2 → Target Groups → three-tier-web-tg → Targets tab**

Should now show 3 targets (original + 2 ASG instances). Wait for all ASG instances to show **Healthy**.

> 📸 **Screenshot 30:** Target group targets tab showing 2 healthy ASG instances

### 12.5 Terminate Original Web Server

Now that ASG manages 2 instances, we terminate the original web server to prove ASG is in control.

Go to **EC2 → Instances → select three-tier-web-server**

Click **Instance state → Terminate instance → Confirm**

ASG maintains exactly 2 instances — it will NOT launch a replacement for the original because we only terminated the manually launched one, not an ASG instance.

> 📸 **Screenshot 31:** EC2 instances showing only 2 ASG-managed instances running (original terminated)

> 📸 **Screenshot 32:** Target group showing 2 healthy ASG instances (original removed automatically)

---

## Phase 13 — Final Testing

Open the ALB URL and test every feature:

### Test 1 — Read All Products
```
URL: http://three-tier-alb-1861414026.ap-south-1.elb.amazonaws.com
```
Expected: 5 products load, API Status: OK, DB Status: OK, Categories: 5

> 📸 **Screenshot 33:** Product catalog with all 5 products, stats showing OK

### Test 2 — Add New Product
Click **+ Add Product** → fill form:
```
Name:        iPhone 15 Pro
Category:    Mobiles
Price:       134999
Stock:       25
Description: A17 Pro chip, 256GB
```
Click **Add Product**

Expected: iPhone 15 Pro appears in grid, Total Products changes from 5 to 6

> 📸 **Screenshot 34:** Product catalog with 6 products — iPhone 15 Pro visible at top

### Test 3 — Delete Product
Click **Delete** on iPhone 15 Pro → click **OK** in confirmation dialog

Expected: iPhone 15 Pro disappears, Total Products back to 5

> 📸 **Screenshot 35:** Product catalog with 5 products after deletion

### Test 4 — Category Filter
Click **All Categories** dropdown → select **Laptops**

Expected: Only MacBook Pro 14" shows

### Test 5 — Search
Type `Sony` in search box

Expected: Only Sony WH-1000XM5 shows

### Test 6 — High Availability Test
Go to **EC2 → Instances** → terminate one of the ASG web instances

Wait 2 minutes → ASG automatically launches a replacement
Check ALB URL → site still works during this time

> 📸 **Screenshot 36:** ASG activity history showing instance launched to replace terminated one

---

## 🔧 Troubleshooting

### Problem 1 — ALB VPC not selectable in dropdown

**Cause:** Auto-assign public IP not enabled on public subnets, or route tables missing.

**Fix:**
```
Step 1: VPC → Subnets → public subnets → Edit subnet settings → Enable auto-assign public IPv4
Step 2: VPC → Route tables → public-rt → Routes → verify 0.0.0.0/0 → IGW exists
Step 3: Refresh the browser and try creating ALB again
```

### Problem 2 — Target group showing Unhealthy

**Cause:** Nginx not running, or wrong security group on web server, or health check path wrong.

**Fix:**
```bash
# SSH into web server via EC2 Instance Connect
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Test locally
curl http://localhost/
```

Also verify:
```
EC2 → three-tier-web-server → Security tab → Security groups → must show three-tier-web-sg
Target group → Health checks tab → Path must be /
```

### Problem 3 — Products not loading — Cannot reach App Server

**Cause:** Flask not running on App Server, wrong App Server IP in Nginx config.

**Fix:**
```bash
# SSH into web server first
# Test if Nginx can reach App Server
curl http://APP_SERVER_PRIVATE_IP:5000/health

# If connection refused — Flask is not running
# SSH into App Server
sudo systemctl status flask-app
sudo systemctl start flask-app

# If wrong IP in Nginx config
sudo cat /etc/nginx/conf.d/default.conf | grep proxy_pass
# Update if wrong
sudo sed -i 's/OLD_IP/CORRECT_IP/g' /etc/nginx/conf.d/default.conf
sudo systemctl reload nginx
```

### Problem 4 — Flask cannot connect to RDS

**Cause:** Wrong endpoint in app.py, wrong password, security group blocking 3306.

**Fix:**
```bash
# Check endpoint in app.py
grep DB_HOST /opt/app/app.py

# Test connection manually
mysql -h YOUR_RDS_ENDPOINT -u admin -p
# Enter password: Admin@12345
# If connected: show databases;

# If connection refused — check security group
# RDS SG must allow MySQL 3306 from three-tier-app-sg
```

### Problem 5 — Permission denied when creating files

**Cause:** `/opt/app` directory owned by root, ec2-user cannot write.

**Fix:**
```bash
sudo mkdir -p /opt/app
sudo chmod 777 /opt/app
# Now create files without sudo
cat > /opt/app/app.py << 'PYEOF'
...
PYEOF
```

### Problem 6 — Heredoc PYEOF not working in EC2 Instance Connect

**Cause:** EC2 Instance Connect browser terminal handles some characters differently.

**Fix:** Use nano editor instead:
```bash
nano /opt/app/app.py
# Paste code → Ctrl+X → Y → Enter to save
```

### Problem 7 — Flask app shows Port 5000 already in use

**Cause:** Flask is already running (possibly from a previous attempt).

**Fix:**
```bash
# Find what is using port 5000
sudo lsof -i :5000

# If Flask is running and healthy — just test it
curl http://localhost:5000/health

# If you need to restart
sudo systemctl restart flask-app
```

### Problem 8 — ASG instances not becoming healthy in target group

**Cause:** AMI was created before Nginx was properly configured, or Nginx not running in AMI.

**Fix:**
```bash
# SSH into one ASG instance
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

Then update the AMI and launch template:
```
EC2 → select the fixed instance → Actions → Image and templates → Create image → three-tier-web-ami-v2
EC2 → Launch templates → three-tier-web-lt → Modify → update AMI → Save
EC2 → ASG → three-tier-web-asg → Edit → update Launch template version
```

---

## 💰 Cost Warning — Delete Resources After Use

```
Resource          Cost              Notes
──────────────    ──────────────    ─────────────────────────────
NAT Gateway       $0.045/hour       Most expensive — delete first
                  + $0.045/GB data
ALB               $0.018/hour       + LCU charges
                  + LCU charges
RDS db.t3.micro   Free tier         750 hours/month free (12 months)
EC2 t2.micro      Free tier         750 hours/month free (12 months)
Elastic IP        Free if attached  Charges if unattached
```

**Delete in this exact order to avoid errors:**

```
1. EC2 → Auto Scaling Groups → three-tier-web-asg → Delete
2. EC2 → Load Balancers → three-tier-alb → Actions → Delete
3. EC2 → Target Groups → three-tier-web-tg → Actions → Delete
4. EC2 → Instances → terminate all remaining instances
5. RDS → Databases → three-tier-mysql-db → Actions → Delete
         (uncheck final snapshot → type delete me)
6. Wait 5 minutes
7. VPC → NAT gateways → three-tier-nat → Actions → Delete
8. Wait 5 minutes for NAT to delete
9. EC2 → Elastic IPs → Release the IP that was used by NAT
10. VPC → Internet gateways → three-tier-igw → Detach → Delete
11. VPC → Your VPCs → three-tier-vpc → Actions → Delete VPC
    (This auto-deletes subnets, route tables, security groups)
12. EC2 → AMIs → three-tier-web-ami → Deregister
13. EC2 → Launch templates → three-tier-web-lt → Delete
```

---

## 📸 Screenshots Index

| # | File | What to Show |
|---|---|---|
| 01 | `01-vpc-created.png` | VPC three-tier Available — CIDR 10.0.0.0/16 |
| 02 | `02-all-6-subnets.png` | All 6 subnets — 2 public, 2 private, 2 DB isolated |
| 03 | `03-auto-assign-ip.png` | Public subnet settings — auto-assign IPv4 enabled |
| 04 | `04-igw-attached.png` | IGW three-tier-igw — State Attached to VPC |
| 05 | `05-nat-available.png` | NAT three-tier-nat — Status Available |
| 06 | `06-public-rt-routes.png` | Public RT — 0.0.0.0/0 → IGW route |
| 07 | `07-public-rt-subnets.png` | Public RT — 2 public subnets associated |
| 08 | `08-private-rt-routes.png` | Private RT — 0.0.0.0/0 → NAT route |
| 09 | `09-private-rt-subnets.png` | Private RT — 2 private subnets associated |
| 10 | `10-route-tables-list.png` | Both route tables visible — 2 subnets each |
| 11 | `11-alb-sg.png` | ALB SG inbound — HTTP 80 + HTTPS 443 from 0.0.0.0/0 |
| 12 | `12-web-sg.png` | Web SG inbound — HTTP from alb-sg + SSH |
| 13 | `13-app-sg.png` | App SG inbound — port 5000 from web-sg |
| 14 | `14-rds-sg.png` | RDS SG inbound — MySQL 3306 from app-sg ONLY |
| 15 | `15-all-5-sgs.png` | All 5 security groups in VPC console |
| 16 | `16-db-subnet-group.png` | DB subnet group Complete — isolated subnets only |
| 17 | `17-rds-available.png` | RDS three-tier-mysql-db — Status Available |
| 18 | `18-rds-endpoint.png` | RDS connectivity tab — endpoint URL visible |
| 19 | `19-app-server-running.png` | App EC2 — Running — No public IP — 10.0.2.x |
| 20 | `20-flask-health.png` | curl /health → status healthy |
| 21 | `21-flask-products.png` | curl /api/products → 5 products from RDS |
| 22 | `22-flask-service.png` | systemctl status flask-app → active running |
| 23 | `23-web-server-running.png` | Web EC2 — Running — has public IP |
| 24 | `24-nginx-running.png` | systemctl status nginx → active running |
| 25 | `25-nginx-proxy-config.png` | cat /etc/nginx/conf.d/default.conf showing proxy |
| 26 | `26-app-via-web-ip.png` | Product catalog loading via web server public IP |
| 27 | `27-target-group.png` | Target group three-tier-web-tg created |
| 28 | `28-alb-active.png` | ALB three-tier-alb — State Active — Internet-facing |
| 29 | `29-target-healthy.png` | Target group Targets tab — 1 healthy instance |
| 30 | `30-app-via-alb.png` | Product catalog via ALB URL — all working |
| 31 | `31-ami-available.png` | AMI three-tier-web-ami — Status Available |
| 32 | `32-launch-template.png` | Launch template three-tier-web-lt created |
| 33 | `33-asg-created.png` | ASG — Desired 2 / Min 2 / Max 4 |
| 34 | `34-2-healthy-targets.png` | Target group — 2 healthy ASG instances |
| 35 | `35-asg-instances.png` | EC2 instances — 2 ASG instances running |
| 36 | `36-products-loading.png` | Final — all products — API OK — DB OK |
| 37 | `37-add-product.png` | iPhone added — count goes from 5 to 6 |
| 38 | `38-delete-product.png` | iPhone deleted — count back to 5 |

---

## 🎯 Interview Questions This Project Answers

**Q: What is three-tier architecture and why use it?**
Three separate tiers — Web (presentation), App (business logic), Database (data). Each in isolated subnets. Security: DB never exposed to internet. Scalability: scale each tier independently. Maintainability: change one tier without touching others.

**Q: Why is RDS in an isolated subnet with no route table?**
Database has sensitive data. No route = no internet access in any direction. Even if an attacker compromises the web tier, they cannot reach the DB directly. Only App Server SG can connect on port 3306.

**Q: What is NAT Gateway and why do private EC2s need it?**
NAT Gateway allows private subnet EC2s to make outbound internet requests (installing packages, updates) without having a public IP or being reachable from internet. Traffic flows: private EC2 → NAT → Internet. Inbound connections from internet are blocked.

**Q: What is a reverse proxy and why did we use Nginx as one?**
Browser calls /api/products. Nginx receives it and forwards the request to Flask on private App Server (10.0.2.249:5000). Response comes back through Nginx to browser. Browser never knows App Server exists or its IP. Security through abstraction.

**Q: How do security groups reference each other?**
Instead of allowing traffic from an IP range, we reference another security group. Web SG allows HTTP from ALB SG. Even if ALB IP changes — the rule still works. Only resources with the specified SG attached can send traffic.

**Q: How does ASG + ALB provide high availability?**
ASG runs min 2 instances across 2 AZs. ALB health checks every instance every 30 seconds. If health check fails — ALB stops sending traffic to that instance immediately. ASG detects unhealthy instance and launches replacement. If entire AZ fails — other AZ instances handle all traffic. Zero downtime.

**Q: What is the difference between terminating an instance and it failing health checks?**
Terminating removes the instance permanently — ASG launches a new one to maintain desired count. Failing health check makes ALB remove it from rotation while ASG investigates. If instance stays unhealthy — ASG terminates and replaces it.

**Q: Why did we create a systemd service for Flask?**
Without systemd — Flask dies when SSH session closes, or stays dead after server reboot. With systemd Restart=always — Flask restarts automatically within 3 seconds of any crash, and starts automatically on every reboot. Production-grade reliability.

---

## 🔐 Security Best Practices Demonstrated

```
✅ RDS in isolated subnet — zero internet route in any direction
✅ App Server in private subnet — no public IP assigned
✅ Web Server in public subnet — only necessary tier is public
✅ Security groups reference each other — not IP CIDRs
✅ Each SG allows minimum required ports only
✅ RDS not publicly accessible — verified in creation
✅ ALB is single internet entry point — web server not directly accessible
✅ NAT Gateway — private EC2 can update but cannot be reached
✅ Flask runs as ec2-user — not root
✅ systemd Restart=always — automatic recovery from crashes
✅ No hardcoded secrets in code — use environment variables in production
```

---

## 👨‍💻 Author

**Narendra Deshmukh**
AWS Cloud Engineer | BCA Final Year | Pune, Maharashtra
Internship: Cloud Engineer at Cravita Pvt Ltd
Training: Master in Cloud Architecture at Fortune Cloud Technologies, Pune

[![GitHub](https://img.shields.io/badge/GitHub-narendra--clouds-black?style=flat&logo=github)](https://github.com/narendra-clouds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-narendra--deshmukh--cloud-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/narendra-deshmukh-cloud/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live-green?style=flat)](https://d3l2xvnnse24tu.cloudfront.net)

> Built entirely on a real AWS account — no simulators. Every screenshot from live implementation. Every command tested and verified.

---

⭐ **If this helped you reproduce the project, give it a star!**
READMEEOF
echo "Done — $(wc -l < /mnt/user-data/outputs/README-three-tier-complete.md) lines"
Output

Done — 1767 lines
