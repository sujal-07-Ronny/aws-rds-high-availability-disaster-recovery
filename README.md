# 🛡️ AWS RDS High Availability, Failover & Disaster Recovery

![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Database](https://img.shields.io/badge/Database-Amazon%20RDS%20MySQL-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white)
![Monitoring](https://img.shields.io/badge/Monitoring-CloudWatch%20%7C%20SNS-8A2BE2?style=for-the-badge&logo=amazoncloudwatch&logoColor=white)

*A hands-on AWS project demonstrating how to configure a private Amazon RDS MySQL database for high availability, perform a Multi-AZ failover, and validate database recovery using automated backups, manual snapshots, and Point-in-Time Recovery (PITR).*

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Architecture](#️-architecture)
3. [AWS Services and Tools](#-aws-services-and-tools)
4. [Configuration Details](#️-configuration-details)
5. [Implementation](#-implementation)
6. [Screenshots](#-screenshots)
7. [Key Learnings](#-key-learnings)
8. [Project Scope and Notes](#-project-scope-and-notes)
9. [Author](#-author)

---

## 📌 Project Overview

The objective was to understand and practically implement database availability and recovery on AWS. I created a MySQL database in Amazon RDS, connected to it securely from an EC2 instance, enabled Multi-AZ deployment, performed a failover test, and tested both snapshot restoration and point-in-time recovery.

---

## 🏗️ Architecture

```text
                    AWS Region: ap-south-1 (Mumbai)
                   ┌───────────────────────────────┐
                   │             VPC               │
                   │                               │
                   │   EC2 - Amazon Linux 2023     │
                   │   MySQL client                │
                   │          │                    │
                   │          │ TCP 3306           │
                   │          ▼                    │
                   │   Amazon RDS for MySQL        │
                   │   Private DB instance         │
                   │   Multi-AZ deployment         │
                   │      ┌──────────────┐         │
                   │      │ Primary DB   │         │
                   │      └──────┬───────┘         │
                   │             │ synchronous     │
                   │             │ replication     │
                   │      ┌──────▼───────┐         │
                   │      │ Standby DB   │         │
                   │      │ Other AZ     │         │
                   │      └──────────────┘         │
                   │                               │
                   │  CloudWatch ──> SNS email     │
                   └───────────────────────────────┘
```

> **Note:** The standby is managed by Amazon RDS and is not used for read traffic. The diagram is a logical view of the Multi-AZ setup.

---

## 🧰 AWS Services and Tools

| Service / Tool | Purpose |
|---|---|
| 🖥️ **Amazon EC2** | Linux host used to connect to and validate the database |
| 🗄️ **Amazon RDS for MySQL** | Managed relational database |
| 🔁 **Multi-AZ deployment** | High availability through a standby in another Availability Zone |
| 🔒 **VPC and Security Groups** | Private network access and database traffic restriction |
| 🌐 **DB Subnet Group** | Subnets across multiple Availability Zones for RDS |
| 💾 **Automated Backups** | Backup retention and point-in-time recovery support |
| 📸 **Manual DB Snapshot** | On-demand recovery point |
| 📊 **Amazon CloudWatch** | Database metrics and dashboard |
| 📧 **Amazon SNS** | Email notification for the CloudWatch alarm |
| ⌨️ **MySQL CLI** | Database and table validation from EC2 |

---

## ⚙️ Configuration Details

### 🌍 Network & Compute

| Setting | Value |
|---|---|
| AWS Region | Asia Pacific (Mumbai) - `ap-south-1` |
| Availability Zones used | `ap-south-1a` and `ap-south-1b` |
| EC2 instance | `rds-project-ec2` |
| EC2 instance type | `t3.micro` |
| DB subnet group | `rds-project-subnet-group` |
| RDS public access | No |

### 🗄️ Database

| Setting | Value |
|---|---|
| Database identifier | `rds-project-db` |
| Database engine | MySQL 8.4 |
| DB instance class | `db.t3.micro` |
| Storage | 20 GiB gp3 |
| Database name | `company_db` |
| Table used for validation | `employees` |
| Automated backup retention | 7 days |

---

## 🚀 Implementation

### 1️⃣ Created the RDS MySQL Database

- Created an Amazon RDS MySQL database named `rds-project-db`.
- Used the Mumbai region (`ap-south-1`) and a `db.t3.micro` instance class.
- Kept the database private by setting Public access to **No**.

### 2️⃣ Configured Private Connectivity from EC2

- Launched an Amazon Linux 2023 EC2 instance named `rds-project-ec2`.
- Configured the RDS security group to allow inbound MySQL traffic on TCP port `3306` from the EC2 security group only.
- Connected to the RDS endpoint from EC2 using the MySQL command-line client.
- Created and queried the `company_db` database and `employees` table to validate connectivity and data operations.

### 3️⃣ Configured Multi-AZ High Availability

- Created a DB subnet group containing subnets in `ap-south-1a` and `ap-south-1b`.
- Modified the RDS deployment from Single-AZ to a Multi-AZ DB instance deployment.
- AWS provisioned a standby DB instance in a separate Availability Zone and manages replication and failover.
- Verified the Multi-AZ configuration and secondary Availability Zone details in the RDS console.

### 4️⃣ Performed a Multi-AZ Failover Test

- Used **Actions → Reboot → Reboot with failover** on the RDS instance.
- Confirmed the operation and monitored the RDS event history.
- The RDS events recorded **Multi-AZ instance failover started** and **Multi-AZ instance failover completed**.
- Verified the Availability Zone details in the RDS console before and after the operation.

> **What this demonstrates:** During a Multi-AZ failover, Amazon RDS promotes the standby and redirects the DB endpoint to the new primary. The DB endpoint remains the same, but active client connections can be interrupted. Applications should reconnect and retry failed operations.

### 5️⃣ Configured Backups and Tested Recovery

- Kept automated backups enabled with a 7-day retention period.
- Created a manual snapshot named `rds-before-multiaz`.
- Restored the manual snapshot to a separate DB instance named `rds-restore-test`.
- Connected to the restored instance from EC2 and verified the database and employee records.
- Performed Point-in-Time Recovery (PITR) using the **latest restorable time** available in the RDS console.
- RDS created a separate restored DB instance named `rds-pitr-test`; the restored database became available and was validated.

| Recovery method | What I tested |
|---|---|
| 💾 Automated backups | Enabled 7-day retention |
| 📸 Manual snapshot | Created `rds-before-multiaz` |
| ♻️ Snapshot restore | Restored to `rds-restore-test` and checked the data |
| ⏪ Point-in-Time Recovery | Restored using the latest restorable time to `rds-pitr-test` |

> **Important:** Snapshot restore and PITR create a new DB instance; they do not overwrite the original database. I tested PITR using the latest restorable time shown by AWS, not a custom timestamp.

### 6️⃣ Configured Monitoring and Email Alerting

- Created an Amazon CloudWatch dashboard named `RDS`.
- Added the `CPUUtilization`, `DatabaseConnections`, and `FreeStorageSpace` metrics.
- Created a CloudWatch CPU alarm named `DB-CPU-ALERT`.
- Used a threshold greater than 2% for testing the alarm notification.
- Connected the alarm to an Amazon SNS topic and verified that the email notification was received.

> The 2% threshold was selected to test notification delivery; it is not presented as a production alert threshold.

---

## 📸 Screenshots

The screenshots below show the actual AWS console configuration and validation steps from this project.

### 🗄️ RDS Configuration and High Availability

**Before and after standby Availability Zone details**

| Before | After |
|---|---|
| ![Before Multi-AZ standby zone details](screenshots/before-az.webp) | ![After Multi-AZ standby zone details](screenshots/after-az.webp) |

![RDS MySQL instance details](screenshots/03-rds-mysql-instance.webp)

### 🔁 Failover Validation

![RDS failover events showing failover started and completed](screenshots/04-multi-az-failover-events.webp)

### ⌨️ Database Connectivity and Data Validation

![MySQL data validation from EC2](screenshots/05-mysql-data-validation.webp)

### 💾 Backup and Disaster Recovery

![Automated backup and manual snapshot](screenshots/06-automated-backup-and-manual-snapshot.webp)

![Manual snapshot restore](screenshots/07-manual-snapshot-restore.webp)

![Point-in-Time Recovery](screenshots/08-point-in-time-recovery.webp)

### 📊 Monitoring and Alerting

![CloudWatch RDS dashboard](screenshots/09-cloudwatch-dashboard.webp)

![CloudWatch CPU alarm](screenshots/10-cloudwatch-cpu-alarm.webp)

![SNS email notification](screenshots/11-sns-email-notification.webp)

---

## 🧠 Key Learnings

- ✅ Configured a private Amazon RDS MySQL database and connected to it from EC2 using security-group-based access.
- ✅ Understood how Multi-AZ deployment provides high availability through a standby DB instance in another Availability Zone.
- ✅ Practiced initiating a Multi-AZ failover and validating the result through RDS events and console details.
- ✅ Restored database instances from manual snapshots and using Point-in-Time Recovery.
- ✅ Built a CloudWatch dashboard and configured SNS email notifications for a database CPU alarm.

---

## 📝 Project Scope and Notes

- The database was accessed and validated using the MySQL CLI from EC2; this project did not include a separate application or custom retry logic.
- AWS resources were configured through the AWS Management Console; Terraform was not used for this RDS project.
- The project demonstrates a learning environment and is not a production architecture or a measured RTO/RPO benchmark.

---

## 👨‍💻 Author

**Sujal Shaha**

[![GitHub](https://img.shields.io/badge/GitHub-sujal--07--Ronny-181717?style=for-the-badge&logo=github)](https://github.com/sujal-07-Ronny)

*If you found this project useful, feel free to explore the repository and share feedback.*
