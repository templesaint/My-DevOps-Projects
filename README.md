# DevOps Project 6: WordPress Web Solution on AWS with LVM, Apache & MySQL

## Project Overview

This project documents my hands-on implementation of a **WordPress web solution on AWS using separate web and database servers, Linux Logical Volume Management (LVM), Apache, PHP and MySQL**.

At this stage of my DevOps learning journey, I wanted to move beyond simply installing applications on cloud servers.

My objective was to understand how storage, operating systems, web servers, application dependencies, databases and cloud networking work together to support a real web application.

I provisioned separate AWS EC2 instances for the web and database layers, attached additional EBS volumes, configured persistent storage using LVM, installed and configured the required application components, connected WordPress to its database server, and troubleshot issues encountered during the deployment.

This project significantly improved my understanding of Linux storage administration and multi-server application architecture.

---

## Recruiter Snapshot

In this project, I worked hands-on with:

- AWS EC2
- AWS EBS volumes
- Red Hat Linux
- SSH
- Linux disk partitioning
- Logical Volume Management (LVM)
- Physical Volumes
- Volume Groups
- Logical Volumes
- EXT4 filesystems
- Persistent filesystem mounts
- Apache
- PHP
- WordPress
- MySQL/MariaDB
- AWS Security Groups
- Remote database communication
- Linux permissions
- `rsync`
- Deployment troubleshooting

Rather than deploying everything on a single machine, I worked with separate infrastructure roles and learned how the storage, application and database layers interact.

---

# Project Architecture

```text
                              Internet
                                  |
                                  |
                           AWS Security Group
                                  |
                                  v
                        +------------------+
                        |    Web Server    |
                        |    AWS EC2       |
                        |    Red Hat       |
                        |                  |
                        | Apache + PHP     |
                        | WordPress        |
                        | LVM Storage      |
                        +--------+---------+
                                 |
                                 |
                          MySQL Connection
                           TCP Port 3306
                                 |
                                 v
                        +------------------+
                        | Database Server  |
                        |    AWS EC2       |
                        |    Red Hat       |
                        |                  |
                        | MySQL/MariaDB    |
                        | LVM Storage      |
                        +------------------+
```

This architecture separates the web application from the database service.

The web server handles WordPress and HTTP requests, while the database server provides persistent application data.

---

# Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosting web and database servers |
| AWS EBS | Additional persistent block storage |
| Red Hat Linux | Server operating system |
| SSH | Secure server administration |
| LVM | Flexible Linux storage management |
| EXT4 | Linux filesystem |
| Apache | Web server |
| PHP | WordPress application runtime |
| WordPress | Web content management application |
| MySQL/MariaDB | WordPress database |
| AWS Security Groups | Network access control |
| rsync | File synchronization and recovery |
| Git | Version control |
| GitHub | Documentation and portfolio |

---

# Phase 1: Provisioning the Web Server

I started by creating an AWS EC2 instance that would become the WordPress web server.

This server would eventually host:

```text
Apache
PHP
WordPress
```

as well as the storage required for application files.

This project introduced me to a more structured infrastructure design where different components have clearly defined responsibilities.

### Project Evidence

![AWS Web Server](screenshots/01-aws-web-server-ec2-instance.png)

---

# Phase 2: Connecting to the Red Hat Web Server

After provisioning the instance, I connected to it through SSH.

Example:

```bash
ssh -i <KEY-FILE>.pem ec2-user@<WEB-SERVER-PUBLIC-IP>
```

This gave me command-line access to the Red Hat server.

### What I Learned

This continued building my confidence with:

- Remote Linux administration
- AWS key pairs
- SSH authentication
- EC2 server management
- Red Hat Linux

### Project Evidence

![Red Hat SSH Login](screenshots/02-web-server-redhat-ssh-login.png)

---

# Phase 3: Attaching Additional EBS Storage

Instead of relying only on the default EC2 root disk, I created and attached additional EBS volumes to the web server.

This was my introduction to designing application storage separately from the operating system disk.

### Why This Matters

Separating application storage provides more flexibility for:

- Storage expansion
- Data management
- Backup strategies
- Filesystem organization

### Project Evidence

![Attached EBS Volumes](screenshots/03-web-server-ebs-volumes-attached.png)

---

# Phase 4: Inspecting Linux Block Devices

After attaching the volumes, I verified that Linux could detect them using tools such as:

```bash
lsblk
```

This allowed me to identify the root disk and the newly attached EBS devices.

### Project Evidence

![Linux Block Devices](screenshots/04-web-server-block-devices-lsblk.png)

---

# Phase 5: Reviewing Mounted Filesystems

Before changing the storage configuration, I reviewed the server's existing mounted filesystems.

Understanding the current storage layout helped me avoid modifying the wrong device.

### Project Evidence

![Mounted Filesystems](screenshots/05-web-server-mounted-filesystems.png)

---

# Phase 6: Preparing the Disks

I inspected and prepared the newly attached disks for LVM configuration.

This stage helped me understand the difference between:

```text
Physical Disk
     ↓
Partition
     ↓
Physical Volume
     ↓
Volume Group
     ↓
Logical Volume
     ↓
Filesystem
     ↓
Mount Point
```

This storage hierarchy became one of the most important concepts I learned in this project.

### Project Evidence

![Disk Scan](screenshots/06-web-server-disk-partition-scan.png)

---

# Phase 7: Creating LVM Physical Volumes

The prepared disks were initialized as LVM Physical Volumes.

Physical Volumes are the underlying storage devices that LVM uses to build larger and more flexible storage pools.

### Project Evidence

![LVM Physical Volumes](screenshots/07-lvm-physical-volumes-created.png)

---

# Phase 8: Creating the Volume Group

I combined the Physical Volumes into a Volume Group.

The Volume Group provided a storage pool from which logical volumes could be created.

```text
Physical Volumes
      ↓
Volume Group
      ↓
Logical Volumes
```

### Project Evidence

![Volume Group Created](screenshots/08-lvm-volume-group-created.png)

---

# Phase 9: Verifying the Volume Group

After creating the Volume Group, I verified the configuration.

This gave me confidence that the storage pool had been created correctly before proceeding.

### Project Evidence

![Volume Group Verification](screenshots/09-lvm-volume-group-verification.png)

---

# Phase 10: Creating Logical Volumes

Logical Volumes were created from the Volume Group.

This allowed me to divide available storage according to application requirements rather than being limited by physical disk boundaries.

### What I Learned

LVM provides flexibility because logical storage can be managed independently from individual physical disks.

### Project Evidence

![Logical Volumes](screenshots/10-lvm-logical-volumes-confirmed.png)

---

# Phase 11: Creating EXT4 Filesystems

The logical volumes were formatted with the EXT4 filesystem.

A logical volume alone cannot store normal files until a filesystem has been created on it.

### Project Evidence

![EXT4 Filesystem](screenshots/11-ext4-filesystem-created.png)

---

# Phase 12: Preparing the Application Storage

The logical volume intended for application data was formatted and prepared for use by the web server.

### Project Evidence

![Application Logical Volume](screenshots/12-apps-logical-volume-formatted.png)

---

# Phase 13: Configuring Apache and WordPress Permissions

I configured the filesystem permissions required by Apache and WordPress.

This stage reinforced the relationship between:

```text
Linux Users
     +
Linux Groups
     +
Filesystem Permissions
     =
Application Access
```

Incorrect ownership or permissions can prevent an otherwise correctly installed web application from functioning.

### Project Evidence

![Apache Permissions](screenshots/13-apache-wordpress-permissions-configured.png)

---

# Phase 14: Verifying Filesystem UUIDs

I used Linux filesystem tools such as:

```bash
blkid
```

to identify filesystem UUIDs.

UUID-based mounts provide a more reliable way to identify filesystems than depending only on dynamic device names.

### Project Evidence

![Filesystem UUID](screenshots/14-filesystem-uuid-blkid-verification.png)

---

# Phase 15: Provisioning the Database Server

I created a separate EC2 instance to host the WordPress database.

At this point, the infrastructure evolved from a single-server deployment into separate:

```text
Web Server
    +
Database Server
```

roles.

### Project Evidence

![Database EC2 Instance](screenshots/15-web-and-database-instances-running.png)

---

# Phase 16: Verifying the Multi-Server Environment

I confirmed that both the web server and database server EC2 instances were running.

The project architecture was now:

```text
Internet
   |
   v
Web Server
   |
   v
Database Server
```

### Project Evidence

![Web and Database Servers](screenshots/15-web-and-database-instances-running.png)

---

# Phase 17: Connecting to the Database Server

I connected to the database server through SSH and began preparing it for MySQL.

### Project Evidence

![Database Server Login](screenshots/16-database-server-redhat-ssh-login.png)
---

# Phase 18: Attaching Storage to the Database Server

The database server also received dedicated EBS storage.

This helped me understand that application files and database data have different storage requirements but can use the same LVM principles.

### Project Evidence

![Database EBS Volumes](screenshots/17-database-server-ebs-volumes-attached.png)
---

# Phase 19: Partitioning the Database Storage

I prepared the attached database volumes for LVM.

### Project Evidence

![Database Partition](screenshots/18-database-disk-first-partition.png)
---

# Phase 20: Completing the Database Disk Partitions

The remaining storage devices were prepared so they could participate in the database server's LVM configuration.

### Project Evidence

![Database Disk Partitions](screenshots/19-database-disk-partitions-completed.png)
---

# Phase 21: Configuring LVM on the Database Server

I applied the same LVM concepts to the database server:

```text
Physical Volumes
        ↓
Volume Group
        ↓
Logical Volumes
        ↓
Filesystem
        ↓
Database Mount Point
```

Repeating the storage configuration on a second server helped reinforce my understanding rather than treating LVM as a one-time command sequence.

### Project Evidence

![Database LVM Configuration](screenshots/20-database-lvm-configuration-completed.png)

---

# Phase 22: Mounting the Database Storage

The database logical volumes were mounted and prepared for MySQL data.

### Project Evidence

![Database Storage Mounted](screenshots/36-database-lvs-mounted.png)
![Database Logical Volumes Mount](screenshots/21-database-logical-volumes-mounted.png)

---

# Phase 23: Installing MySQL

I installed the MySQL/MariaDB database service on the dedicated database server.

This server would provide persistent data storage for WordPress.

### Project Evidence

![MySQL Installed](screenshots/22-mysql-server-installed.png)

---

# Phase 24: Verifying the Database Service

After installation, I verified that the MySQL service was running.

### Project Evidence

![MySQL Running](screenshots/23-mysql-service-running.png)

---

# Phase 25: Configuring Database Network Access

The WordPress web server needed to communicate with the database server.

I therefore configured the AWS Security Group to allow the required MySQL traffic.

MySQL normally communicates using:

```text
TCP Port 3306
```

### What I Learned

A running database service does not automatically mean another server can reach it.

Both application configuration and network security must permit the connection.

### Project Evidence

![MySQL Security Group](screenshots/24-mysql-security-group-port-3306.png)

---

# Phase 26: Creating the WordPress Database Credentials

I configured the database and credentials required by WordPress.

This allowed the WordPress application to authenticate with the separate MySQL server.

### Project Evidence

![WordPress Database Credentials](screenshots/25-wordpress-database-user-configured.png)

---

# Phase 27: Installing PHP and Application Dependencies

WordPress requires PHP and supporting packages.

I installed the required dependencies on the web server.

### Project Evidence

![PHP Dependencies](screenshots/26-php-and-wordpress-dependencies-installed.png)

---

# Phase 28: Installing WordPress Download Dependencies

I installed the tools required to retrieve and prepare the WordPress application files.

### Project Evidence

![WordPress Download Dependencies](screenshots/26-php-and-wordpress-dependencies-installed.png)
---

# Phase 29: Downloading WordPress

I downloaded the WordPress application to the web server and prepared it for deployment.

### Project Evidence

![WordPress Downloaded](screenshots/27-wordpress-downloaded.png)
---

# Phase 30: Testing Web Server to Database Communication

Before depending on WordPress to expose database problems, I tested communication between the web and database layers.

This helped isolate networking or authentication problems before application-level troubleshooting.

### Project Evidence

![Database Connectivity](screenshots/28-web-server-to-mysql-connectivity-test.png)
---

# Phase 31: Verifying the Database

I confirmed that the database environment was available and ready for WordPress.

### Project Evidence

![Database Verification](screenshots/29-mysql-database-verification.png)

---

# Phase 32: Verifying Storage Usage

I used commands such as:

```bash
df -h
```

to verify mounted filesystems and available storage.

### Project Evidence

![Disk Usage](screenshots/30-filesystem-disk-usage-verification.png)

---

# Phase 33: Verifying Application Storage

I verified the storage locations used by the application and operating system.

This helped confirm that the intended logical volumes were mounted correctly.

### Project Evidence

![Application Storage](screenshots/31-var-directory-storage-verification.png)
---

# Phase 34: File Synchronization

During the deployment, I worked with `rsync` for file synchronization.

This gave me practical exposure to safely copying application data while preserving important file attributes.

### Project Evidence

![rsync Operation](screenshots/32-rsync-file-operation.png)

---

# Phase 35: Troubleshooting Deployment Errors

The project did not work perfectly on the first attempt.

I encountered deployment errors that required me to inspect the storage, permissions and application configuration instead of restarting the project from scratch.

### Project Evidence

![Deployment Error](screenshots/34-deployment-error-resolve.png)

---

# Phase 36: Resolving the Deployment Error

After identifying the underlying issue, I corrected the configuration and repeated the validation.

### Project Evidence

![Deployment Error Resolved](screenshots/34-deployment-error-resolve.png)

---

# Phase 37: Recovery Validation

I validated that the recovery and synchronization operations completed as expected.

### Project Evidence

![Recovery Validation](screenshots/35-rsync-recovery-validation.png)

---

# Troubleshooting Case Study

## Learning to Troubleshoot Across Multiple Layers

One of the biggest lessons from this project was that a WordPress deployment can fail at many different layers.

My troubleshooting approach became:

```text
Is the EC2 instance healthy?
        ↓
Is the EBS volume attached?
        ↓
Can Linux detect the volume?
        ↓
Is LVM configured correctly?
        ↓
Is the filesystem mounted?
        ↓
Are permissions correct?
        ↓
Is Apache running?
        ↓
Is PHP installed?
        ↓
Is MySQL running?
        ↓
Can the web server reach MySQL?
        ↓
Are database credentials correct?
        ↓
Can WordPress access the database?
```

This was much more effective than randomly modifying settings.

---

# What This Project Taught Me

This project significantly expanded my understanding of Linux infrastructure.

Before this project, storage often felt like simply:

```text
A disk has files.
```

After working with LVM, I began thinking about storage as:

```text
AWS EBS Volume
       ↓
Linux Block Device
       ↓
Partition
       ↓
Physical Volume
       ↓
Volume Group
       ↓
Logical Volume
       ↓
Filesystem
       ↓
Mount Point
       ↓
Application Data
```

I also developed a clearer understanding of application architecture:

```text
User
 ↓
Web Server
 ↓
Application
 ↓
Database Server
 ↓
Persistent Storage
```

---

# Skills Demonstrated

## AWS

- EC2
- EBS
- Security Groups
- Multi-server infrastructure
- Public and private networking

## Linux

- Red Hat administration
- SSH
- Disk partitioning
- Block devices
- Filesystems
- Mount points
- Permissions
- `rsync`

## Storage

- LVM
- Physical Volumes
- Volume Groups
- Logical Volumes
- EXT4
- UUIDs
- Persistent storage

## Web Infrastructure

- Apache
- PHP
- WordPress
- Application permissions

## Database

- MySQL/MariaDB
- Dedicated database server
- Remote database connectivity
- Database credentials
- TCP port 3306

## Troubleshooting

- Storage configuration
- Filesystem issues
- Permissions
- Application connectivity
- Database connectivity
- Multi-layer diagnosis

---

# My DevOps Learning Progression

Project 6 represents another major step in my DevOps learning journey.

In Project 4, I deployed a MEAN Stack application on AWS.

In Project 5, I learned how a separate MySQL client and server communicate across a network.

Project 6 brought those ideas together and added something new:

```text
Persistent Storage
        +
LVM
        +
Separate Web and Database Servers
        +
Application Deployment
```

My progression now looked like:

```text
Project 4
Application Deployment
        ↓
Project 5
Client-Server Communication
        ↓
Project 6
Multi-Server Web Solution + LVM
        ↓
Later Projects
Load Balancing + Automation
        ↓
Project 12
Ansible Multi-Server Automation
```

I was gradually moving from:

```text
"How do I make this server work?"
```

toward:

```text
"How do storage, networking, applications and multiple servers work together as one system?"
```

That change in perspective has been one of the most important parts of my learning.

---

# Repository Structure

```text
DevOps-Project-6-WordPress-Web-Solution-on-AWS/
│
├── README.md
├── .gitignore
│
└── screenshots/
    ├── 01-aws-web-server-ec2-instance.png
    ├── 02-web-server-redhat-ssh-login.png
    ├── 03-web-server-ebs-volumes-attached.png
    ├── 04-web-server-block-devices-lsblk.png
    ├── 05-web-server-mounted-filesystems.png
    ├── 06-web-server-disk-partition-scan.png
    ├── 07-lvm-physical-volumes-created.png
    ├── 08-lvm-volume-group-created.png
    ├── 09-lvm-volume-group-verification.png
    ├── 10-lvm-logical-volumes-confirmed.png
    ├── 11-ext4-filesystem-created.png
    ├── 12-apps-logical-volume-formatted.png
    ├── 13-apache-wordpress-permissions-configured.png
    ├── 14-filesystem-uuid-blkid-verification.png
    ├── 15-database-server-ec2-instance.png
    ├── 16-web-and-database-instances-running.png
    ├── 17-database-server-redhat-ssh-login.png
    ├── 18-database-server-ebs-volumes-attached.png
    ├── 19-database-disk-first-partition.png
    ├── 20-database-disk-partitions-completed.png
    ├── 21-database-lvm-configuration-completed.png
    ├── 22-database-logical-volumes-mounted.png
    ├── 23-mysql-server-installed.png
    ├── 24-mysql-service-running.png
    ├── 25-mysql-security-group-port-3306.png
    ├── 26-wordpress-database-user-configured.png
    ├── 27-php-and-wordpress-dependencies-installed.png
    ├── 28-wordpress-download-dependencies-installed.png
    ├── 29-wordpress-downloaded.png
    ├── 30-web-server-to-mysql-connectivity-test.png
    ├── 31-mysql-database-verification.png
    ├── 32-filesystem-disk-usage-verification.png
    ├── 33-var-directory-storage-verification.png
    ├── 34-rsync-file-operation.png
    ├── 35-deployment-error-troubleshooting.png
    ├── 36-deployment-error-resolved.png
    └── 37-rsync-recovery-validation.png
```

---

# Security Considerations

Sensitive data should never be stored in the public repository.

The repository should exclude:

```text
*.pem
*.key
.env
id_rsa
id_ed25519
database-passwords
credentials
secrets
```

Live public IP addresses should be replaced with placeholders where possible.

For example:

```text
<WEB-SERVER-PUBLIC-IP>
<DATABASE-SERVER-PRIVATE-IP>
```

---

# Final Outcome

Through this project, I implemented a multi-server WordPress web solution on AWS and gained practical experience with both the application and storage layers of cloud infrastructure.

The project combined:

```text
AWS EC2            ✅
AWS EBS            ✅
Red Hat Linux      ✅
SSH                ✅
LVM                ✅
EXT4               ✅
Apache             ✅
PHP                ✅
WordPress          ✅
MySQL/MariaDB      ✅
Security Groups    ✅
Remote Database    ✅
rsync              ✅
Troubleshooting    ✅
```

---

# Project Status

## ✅ Completed

**DevOps Project 6: WordPress Web Solution on AWS with LVM, Apache & MySQL**

This project strengthened my understanding of Linux storage, multi-server architecture, application deployment, database connectivity and structured troubleshooting.

It also prepared me for the load balancing, shared storage, configuration management and infrastructure automation projects that followed.