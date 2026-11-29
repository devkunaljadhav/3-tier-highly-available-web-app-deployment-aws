# AWS 3-Tier Highly Available Web Application

<div align="center">

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=FF9900)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

**A production-style, fault-tolerant 3-tier application deployed on AWS across multiple Availability Zones.**

[Architecture](#architecture) · [AWS Resources](#aws-resource-map) · [Local Setup](#local-development) · [Deployment](#deployment-guide) · [Screenshots](#screenshots) · [Author](#author)

</div>

---

## Overview

This project demonstrates how to design, deploy, secure, and scale a complete web application in AWS. It separates the presentation, application, and database layers while using load balancing, Auto Scaling, private networking, and managed database services to improve availability and fault tolerance.

The implementation uses a React web tier, a Node.js and Express API tier, and Amazon RDS for MySQL. Public internet traffic enters through an external Application Load Balancer, while backend traffic remains on private application subnets.

## Architecture

<div align="center">

![AWS 3-Tier Architecture](archicture-diagram/archicture-diagram.png)

</div>

```text
                    Internet
                       |
              Route 53 + ACM
                       |
             Internet-facing ALB
                       |
          -------------------------
          |                       |
     Public Subnet AZ-1     Public Subnet AZ-2
          |                       |
       Web ASG  ----------------> Web ASG
       React + Nginx
                |
         Internal ALB
                |
          -------------------------
          |                       |
     Private App Subnet     Private App Subnet
          |                       |
       App ASG  ----------------> App ASG
         Node.js + PM2
                |
          -------------------------
          |                       |
     Private DB Subnet      Private DB Subnet
                      |
               Amazon RDS MySQL
                Multi-AZ
```

## Key Features

- **Multi-AZ high availability** for web, application, and database tiers
- **Horizontal scaling** through separate Web and Application Auto Scaling Groups
- **Layer-specific security groups** with least-privilege traffic paths
- **Private application and database subnets** with no public database access
- **Secure EC2 administration** through AWS Systems Manager Session Manager
- **HTTPS support** using Route 53 and AWS Certificate Manager
- **Health checks** for Application Load Balancers and EC2 targets
- **Amazon SNS notifications** for infrastructure events and scaling activity
- **Responsive React interface** with transaction and system-health views

## AWS Resource Map

| Layer | AWS resources | Responsibility |
|---|---|---|
| DNS and TLS | Route 53, ACM | Public DNS, certificate validation, HTTPS |
| Presentation | External ALB, Web ASG, EC2, Nginx | Serves React assets and routes API requests |
| Application | Internal ALB, App ASG, EC2, Node.js, PM2 | Runs the REST API and business logic |
| Data | RDS for MySQL, DB subnet group | Stores transactions in a private, Multi-AZ database |
| Operations | IAM, Systems Manager, CloudWatch, SNS | Access control, monitoring, alerts, and maintenance |

## Technology Stack

| Area | Technologies |
|---|---|
| Cloud | Amazon VPC, EC2, ALB, ASG, RDS, ACM, Route 53, IAM, SSM, S3, CloudWatch, SNS |
| Frontend | React 18, React Router, Styled Components, CSS |
| Backend | Node.js, Express, mysql2, CORS, Body Parser |
| Web server | Nginx |
| Process management | PM2 |
| Runtime | Amazon Linux 2023, Node.js 16 |

## Repository Structure

```text
.
├── app-tier/                   # Express REST API
│   ├── DbConfig.js             # Database connection configuration
│   ├── TransactionService.js   # MySQL transaction operations
│   ├── index.js                # API routes and server startup
│   └── package.json
├── web-tier/                   # React application
│   ├── public/
│   ├── src/
│   └── package.json
├── screenshots/                # Deployment evidence
├── archicture-diagram/         # Architecture diagram
├── 3-Tier Architecture Application Steps.txt
├── install.sh                 # NVM installer used during EC2 setup
├── nginx.conf                 # Nginx reverse proxy configuration
├── error.txt                  # Troubleshooting notes
└── LICENSE
```

## Network and Security

| Security group | Allowed inbound traffic | Source |
|---|---|---|
| Web ALB | HTTP 80, HTTPS 443 | Internet |
| Web tier | HTTP 80 | Web ALB security group |
| Internal App ALB | HTTP 80 | Web tier security group |
| Application tier | TCP 4000 | App ALB security group |
| Database tier | MySQL 3306 | Application tier security group |

- Public access is disabled for RDS.
- EC2 instances in private subnets do not require an SSH port.
- Database credentials should be supplied through environment variables or AWS Secrets Manager.
- The repository is for learning and demonstration; rotate every credential before deployment and restrict IAM permissions to the minimum required.

## API

The Express service runs on port `4000`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Load balancer health check |
| `POST` | `/transaction` | Create a transaction |
| `GET` | `/transaction` | List all transactions |
| `DELETE` | `/transaction` | Delete all transactions |
| `GET` | `/transaction/id` | Get a transaction by ID |
| `DELETE` | `/transaction/id` | Delete a transaction by ID |

Example:

```bash
curl -X POST http://localhost:4000/transaction \
  -H "Content-Type: application/json" \
  -d '{"amount":400,"desc":"awsbill"}'
```

## Local Development

### Prerequisites

- Node.js 16 or later
- npm
- A local or accessible MySQL database

### 1. Start the API

```bash
cd app-tier
npm install

export DB_HOST="localhost"
export DB_USER="<database-user>"
export DB_PWD="<database-password>"
export DB_DATABASE="webappdb"

npm start
```

Create the required table:

```sql
CREATE DATABASE IF NOT EXISTS webappdb;
USE webappdb;

CREATE TABLE IF NOT EXISTS transactions (
  id INT NOT NULL AUTO_INCREMENT,
  amount DECIMAL(10,2),
  description VARCHAR(100),
  PRIMARY KEY (id)
);
```

Verify the API:

```bash
curl http://localhost:4000/health
```

### 2. Start the React application

```bash
cd web-tier
npm install
npm start
```

The React development server normally starts at `http://localhost:3000`. For production, run:

```bash
npm run build
```

> The current Nginx configuration proxies `/api/` to an internal Application Load Balancer. Replace that DNS name in `nginx.conf` before deployment.

## Deployment Guide

The repository includes detailed console instructions in [3-Tier Architecture Application Steps.txt](3-Tier%20Architecture%20Application%20Steps.txt).

### Deployment sequence

1. Create a VPC with public and private subnets in two Availability Zones.
2. Create separate security groups for the external ALB, web tier, internal ALB, app tier, and database tier.
3. Create an EC2 IAM instance role with only the required SSM and operational permissions.
4. Create an RDS DB subnet group and launch private Amazon RDS for MySQL.
5. Initialize the `webappdb` database and `transactions` table.
6. Deploy the Express application on private EC2 instances and register them with an internal ALB.
7. Build the React application, configure Nginx, and deploy it behind an internet-facing ALB.
8. Create Launch Templates and Web/App Auto Scaling Groups in both public and private subnets.
9. Add an ACM certificate and HTTPS listener to the external ALB.
10. Add a Route 53 alias record that points your domain to the external ALB.
11. Configure CloudWatch metrics and SNS notifications.

### App-tier startup

```bash
cd /home/ec2-user/app-tier
npm install
npm install -g pm2
pm2 start index.js --name 3-tier-api
pm2 startup
pm2 save
```

### Web-tier startup

```bash
cd /home/ec2-user/web-tier
npm install
npm run build

sudo dnf install -y nginx
sudo cp /path/to/nginx.conf /etc/nginx/nginx.conf
sudo systemctl restart nginx
sudo systemctl enable nginx
```

## Health and Validation

- Web tier: `http://<public-alb-dns>/`
- Web Nginx health: `http://<public-alb-dns>/health`
- App tier: `http://<internal-alb-dns>/health`
- App API: `http://<internal-alb-dns>/transaction`

Use each load balancer health check before validating Auto Scaling and DNS.

## Screenshots

| VPC and subnets | IAM and SSM | RDS |
|---|---|---|
| ![VPC](screenshots/01-vpc-subnets-configuration.png) | ![IAM](screenshots/02-iam-role-ssm-policy.png) | ![RDS](screenshots/03-rds-mysql-database-setup.png) |

| Auto Scaling | ACM | Route 53 |
|---|---|---|
| ![ASG](screenshots/04-auto-scaling-groups.png) | ![ACM](screenshots/05-acm-ssl-certificate.png) | ![DNS](screenshots/06-route53-dns-records.png) |

| SNS | EC2 | Live application |
|---|---|---|
| ![SNS](screenshots/07-amazon-sns-alerts.png) | ![EC2](screenshots/08-ec2-running-instances.png) | ![Application](screenshots/09-live-application-output.png) |

## Author

<div align="center">

### **Kunal Jadhav**

[![Portfolio](https://img.shields.io/badge/Portfolio-kunalcloud.shop-FF9900?style=for-the-badge)](https://kunalcloud.shop/)
[![GitHub](https://img.shields.io/badge/GitHub-devkunaljadhav-181717?style=for-the-badge&logo=github)](https://github.com/devkunaljadhav)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kunal_Jadhav-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/devkunaljadhav)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kunaljadhav1625@gmail.com)

</div>

## License

This project is licensed under the [MIT License](LICENSE).

<div align="center">

If you found this project useful, consider giving it a ⭐ on GitHub.

</div>
