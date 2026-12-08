# 🚀 AWS RDS High Availability, Failover & Disaster Recovery

## 📌 Overview

A hands-on AWS project demonstrating how to improve database availability, test failover, recover database data, and monitor database health using Amazon RDS, MySQL, Amazon CloudWatch, and Amazon SNS.

The project was implemented through the AWS Management Console and validated using the MySQL command-line client.

> **Project note:** AWS resources were created for learning and testing. Screenshots are preserved as implementation evidence. No application source code or infrastructure-as-code files are included in this repository.

---

## 🏗️ Architecture

```text
                         Amazon CloudWatch
                    (Metrics, Dashboard & Alarm)
                                |
                                v
                         Amazon SNS Email
                                ^
                                |
EC2 (Amazon Linux) ---> Amazon RDS for MySQL
   MySQL Client             |
                            |
                    Multi-AZ DB Deployment
                     /              \
              Primary DB         Standby DB
             Read / Write       Synchronous
                                Replication
```

- The primary DB handles database read and write operations.
- The standby DB stays ready in a separate Availability Zone and receives synchronous data replication.
- Amazon RDS manages failover and promotes the standby when required.
- The same RDS endpoint is retained after a Multi-AZ failover.

---

## ⚙️ Tech Stack

| Category | Services / Tools |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| Database | Amazon RDS for MySQL |
| Compute | Amazon EC2, Amazon Linux |
| Database Connectivity | MySQL CLI |
| High Availability | RDS Multi-AZ DB Instance Deployment |
| Backup & Recovery | Automated Backups, Manual Snapshots, Point-in-Time Recovery (PITR) |
| Monitoring | Amazon CloudWatch |
| Alerting | Amazon SNS, Email Notifications |
| Region | Asia Pacific (Mumbai) – `ap-south-1` |

---

## 🎯 What Was Implemented

- Created an Amazon RDS for MySQL database and connected to it from an EC2 instance.
- Configured a DB subnet group with subnets in two Availability Zones.
- Modified the database from Single-AZ to a Multi-AZ DB instance deployment.
- Tested Multi-AZ failover using the **Reboot with failover** action.
- Verified the failover completion through RDS events.
- Created a database and employee table, inserted sample records, and verified the data using MySQL CLI.
- Enabled automated backups with a 7-day retention period.
- Created a manual DB snapshot and restored it to a separate RDS instance.
- Performed Point-in-Time Recovery using the latest restorable time and verified the restored DB instance.
- Created a CloudWatch dashboard for CPU utilization, database connections, and free storage space.
- Configured a CloudWatch CPU alarm and verified email notification delivery through SNS.

---

## 🔄 High Availability & Failover

The original database was configured as a Single-AZ deployment and then modified to a Multi-AZ DB instance deployment.

In Multi-AZ mode:

- The primary DB handles normal read and write traffic.
- A standby DB is maintained in a different Availability Zone.
- Data is synchronously replicated to the standby.
- During failover, Amazon RDS automatically promotes the standby to become the primary DB.

**Failover validation:** The `Reboot with failover` action was performed, and the RDS event history showed that the Multi-AZ instance failover completed.

> Existing database connections can be interrupted during failover. Applications should reconnect and retry failed requests.

---

## 💾 Backup & Disaster Recovery

| Recovery Method | Implementation |
|---|---|
| Automated Backups | Enabled with 7-day retention |
| Manual Snapshot | Created `rds-before-multiaz` |
| Snapshot Restore | Restored the manual snapshot to a new DB instance |
| Point-in-Time Recovery | Restored a new DB instance using the latest restorable time |

### Snapshot Restore

A manual snapshot was created and restored as a separate DB instance. The restored database was connected from EC2, and the employee records were queried to verify the recovered data.

### Point-in-Time Recovery (PITR)

PITR was performed using the latest restorable time available in the RDS console. RDS created a separate restored DB instance.

PITR also supports selecting a custom recovery time within the available backup retention and restorable window; this project validated the latest-restorable-time option.

---

## 📊 Monitoring & Alerting

A CloudWatch dashboard named **RDS** was created with the following metrics:

- **CPUUtilization** – database CPU usage.
- **DatabaseConnections** – active database connections.
- **FreeStorageSpace** – available database storage.

A CloudWatch alarm named **DB-CPU-ALERT** was configured for CPU utilization greater than 2% for testing. An SNS email notification was received successfully.

> The 2% alarm threshold was intentionally used to validate the notification workflow; it is not presented as a production alert threshold.

---

## 📸 Project Screenshots

### 1. Database Availability Configuration

**Single-AZ configuration before modification**

![RDS Single-AZ Before](screenshots/01-rds-single-az-before.webp)

**Multi-AZ enabled with a secondary Availability Zone**

![RDS Multi-AZ Enabled](screenshots/02-rds-multi-az-enabled.webp)

**RDS MySQL database instance**

![RDS MySQL Instance](screenshots/03-rds-mysql-instance.webp)

### 2. Failover Validation

**RDS event history showing Multi-AZ failover completion**

![Multi-AZ Failover Events](screenshots/04-multi-az-failover-events.webp)

### 3. Database Connectivity & Data Validation

**Employee records queried through MySQL CLI from EC2**

![MySQL Data Validation](screenshots/05-mysql-data-validation.webp)

### 4. Backup & Recovery

**Automated backup and manual snapshot**

![Automated Backup and Manual Snapshot](screenshots/06-automated-backup-and-manual-snapshot.webp)

**Successful manual snapshot restore**

![Snapshot Restore](screenshots/07-manual-snapshot-restore.webp)

**Point-in-Time Recovery DB instance**

![PITR DB](screenshots/08-point-in-time-recovery.webp)

### 5. Monitoring & Alerting

**CloudWatch RDS dashboard**

![CloudWatch Dashboard](screenshots/09-cloudwatch-dashboard.webp)

**CloudWatch CPU alarm**

![CloudWatch CPU Alarm](screenshots/10-cloudwatch-cpu-alarm.webp)

**SNS email notification received**

![SNS Email Notification](screenshots/11-sns-email-notification.webp)

---

## 🧠 Key Learnings

- Difference between Single-AZ and Multi-AZ database deployments.
- How synchronous standby replication supports high availability.
- How managed database failover works in Amazon RDS.
- Difference between automated backups, manual snapshots, and PITR.
- How to restore a database to a separate RDS instance.
- How to monitor database metrics and configure alert notifications.

---

## 👨‍💻 Author

**Sujal Shaha**  
B.Tech – Computer Science & Engineering | 2026  
[GitHub](https://github.com/sujal-07-Ronny) · [LinkedIn](https://www.linkedin.com/)

🏅 AWS Certified Cloud Practitioner (CLF-C02)
