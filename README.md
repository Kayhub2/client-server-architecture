# 🚀 Client-Server Architecture with MySQL

## 📌 Introduction

A client-server architecture is a distributed computing model where one computer (the client) requests services or data from another computer (the server). The server processes the request and returns the required response over a network.

In this project, I implemented a Client-Server Architecture using **Oracle MySQL Community Server** on two separate **AWS EC2** instances running **Red Hat Enterprise Linux 10**. The MySQL Server hosts the database, while the MySQL Client connects remotely using the server's private IP address to perform database operations.

---

## 🏗️ Project Architecture

The implementation consists of two Amazon EC2 instances within the same Virtual Private Cloud (VPC).

- **MySQL Server**
  - Hosts Oracle MySQL Community Server
  - Stores the project database
  - Accepts remote connections on TCP Port **3306**

- **MySQL Client**
  - Has Oracle MySQL Client installed
  - Connects remotely to the MySQL Server using its private IP address

---

## 🖥️ Environment

- Cloud Platform: AWS EC2
- Operating System: Red Hat Enterprise Linux 10.2
- Database Server: Oracle MySQL Community Server 8.4
- Database Client: Oracle MySQL Client 8.4

---

# Step 1: Create and Configure Virtual Servers

Create two Linux-based virtual servers (AWS EC2 instances):

- **mysql-server** (Server A)
- **mysql-client** (Server B)

![Launch EC2 Instances](images/two%20servers.PNG)

---

# Step 2: Connect to the MySQL Server

Connect to the MySQL Server EC2 instance.

```bash
ssh -i <key-pair> ec2-user@<Public-IP>
```

![Connect Server](images/connect%20server.PNG)

---

# Step 3: Install Oracle MySQL Server

## Install wget

```bash
sudo yum install -y wget
wget --version
```

![Install wget](images/install%20wget.PNG)

---

## Download the Oracle MySQL Repository

```bash
wget https://dev.mysql.com/get/mysql84-community-release-el10-3.noarch.rpm
```

Install the downloaded repository.

```bash
sudo rpm -ivh mysql84-community-release-el10-3.noarch.rpm
```

![Oracle Repository](images/oracle%20repo.PNG)

---

## Enable MySQL 8.4 Repository

Disable MySQL 9.7 and enable MySQL 8.4.

```bash
sudo dnf config-manager --disable mysql-9.7-lts-community
sudo dnf config-manager --enable mysql-8.4-lts-community
```

Verify the enabled repositories.

```bash
sudo dnf repolist | grep mysql
```

![Verify Oracle Repository](images/verify%20oracle.PNG)

---

## Install Oracle MySQL Server

```bash
sudo dnf install -y mysql-community-server
```

![Install MySQL Server](images/install%20mysql.PNG)

![Install MySQL Server](images/install%20mysql2.PNG)

---

## Verify Installation

```bash
mysql --version
```

Example output:

```
mysql  Ver 8.4.x for Linux on x86_64 (MySQL Community Server - GPL)
```

---

## Start and Enable MySQL

```bash
sudo systemctl enable --now mysqld
```

Verify that the MySQL service is running.

```bash
sudo systemctl status mysqld
```

The output should include:

```
Active: active (running)
```

![Verify MySQL Service](images/verify%20start.PNG)

---

## Retrieve the Temporary Root Password

```bash
sudo grep 'temporary password' /var/log/mysqld.log
```

---

## Secure the MySQL Installation

Run:

```bash
sudo mysql_secure_installation
```

During the setup:

- Remove anonymous users → **Y**
- Disallow root login remotely → **Y**
- Remove test database → **Y**
- Reload privilege tables → **Y**

![Secure Installation](images/secure%20installation.PNG)

![Secure Installation](images/secure%20installation2.PNG)

---

# Step 4: Configure the MySQL Server

Log in as the MySQL root user.

```bash
mysql -u root -p
```

![Login Server](images/log%20server.PNG)

---

## Create the Project Database

```sql
CREATE DATABASE project5db;
```

---

## Create a Dedicated User

```sql
CREATE USER 'projectuser'@'%' IDENTIFIED BY 'YOUR_PASSWORD';
```

---

## Grant Database Privileges

```sql
GRANT ALL PRIVILEGES ON project5db.* TO 'projectuser'@'%';
```

Reload the privilege tables.

```sql
FLUSH PRIVILEGES;
```

![Grant Privileges](images/data%20user.PNG)

---

## Verify the Database and User

```sql
SHOW DATABASES;

SELECT user, host FROM mysql.user;
```

![Verify Database and User](images/show%20datauser.PNG)

---

## Verify MySQL is Listening on Port 3306

```bash
sudo ss -tlnp | grep 3306
```

![Listening Address](images/check%20address.PNG)

The output confirms that MySQL is listening on **TCP Port 3306**, allowing remote client connections. Therefore, no changes to `/etc/my.cnf` were required.

---

## Configure the AWS Security Group

On the **MySQL Server EC2** instance:

- Open the AWS EC2 Console.
- Select the MySQL Server instance.
- Open its **Security Group**.
- Select **Inbound Rules**.
- Add a new rule:

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| MySQL/Aurora | TCP | 3306 | MySQL Client Private IP or Client Security Group |

This allows the MySQL Client to communicate with the MySQL Server securely.

---

# Step 5: Configure the MySQL Client

Connect to the MySQL Client EC2 instance.

---

## Install wget

```bash
sudo yum install -y wget
wget --version
```

![Install Client wget](images/install%20clientwget.PNG)

![Verify wget](images/check%20clientwget.PNG)

---

## Install Oracle MySQL Repository

```bash
wget https://dev.mysql.com/get/mysql84-community-release-el10-3.noarch.rpm

sudo rpm -ivh mysql84-community-release-el10-3.noarch.rpm
```

![Install Oracle Client Repository](images/oracle%20clientrepo.PNG)

---

## Enable MySQL 8.4

```bash
sudo dnf config-manager --disable mysql-9.7-lts-community

sudo dnf config-manager --enable mysql-8.4-lts-community
```

Verify the repository.

```bash
sudo dnf repolist | grep mysql
```

![Enable Repository](images/enable%20clientrepo.PNG)

---

## Install Oracle MySQL Client

```bash
sudo dnf install -y mysql-community-client --setopt=install_weak_deps=False
```

Verify installation.

```bash
mysql --version
```

![Install MySQL Client](images/install%20mysqlclient.PNG)

![Verify MySQL Client](images/verify%20clientserver.PNG)

---

# Step 6: Test Remote Connection

Connect from the MySQL Client to the MySQL Server using its private IP address.

```bash
mysql -h <mysql-server-private-ip> -u projectuser -p
```

Example:

```bash
mysql -h 172.31.1.10 -u projectuser -p
```

Enter the password created for **projectuser**.

![Test Connection](images/test%20connection.PNG)

---

# Step 7: Verify the Implementation

Verify that the client can access the database created on the MySQL Server.

```sql
SHOW DATABASES;
```

Expected output:

```sql
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| project5db         |
| sys                |
+--------------------+
```

Check the connected user.

```sql
SELECT USER();
```

Expected output:

```sql
+----------------------------------------+
| USER()                                 |
+----------------------------------------+
| projectuser@ip-172-31-8-135.ec2.internal|
+----------------------------------------+
```

![Verify User and Database](images/verify%20clientuser.PNG)

---

# ✅ Conclusion

In this project, I successfully implemented a Client-Server Architecture using Oracle MySQL Community Server on AWS EC2 instances.

The MySQL Server hosted the database, while the MySQL Client connected remotely using the server's private IP address over TCP Port **3306**. I configured the necessary Security Group rules, created a dedicated database and user, granted privileges, and verified successful remote database access.

This project demonstrates the practical implementation of a secure database server that can be accessed remotely by authorized clients within a cloud environment.

---

# 📚 What I Learnt

During this project, I learnt how to:

- Deploy multiple EC2 instances on AWS.
- Install Oracle MySQL Community Server on Red Hat Enterprise Linux 10.
- Configure MySQL securely using `mysql_secure_installation`.
- Create databases and dedicated database users.
- Assign user privileges using SQL commands.
- Configure AWS Security Groups for secure MySQL communication.
- Understand the difference between MySQL Server and MySQL Client.
- Connect to a remote MySQL Server using its private IP address.
- Troubleshoot common MySQL connection errors, including Security Group misconfigurations, authentication failures, and incorrect port settings.
- Implement a practical Client-Server Architecture in a cloud environment.

---

# 📖 Read More

- Oracle MySQL Documentation: https://dev.mysql.com/doc/
- MySQL 8.4 Reference Manual: https://dev.mysql.com/doc/refman/8.4/en/
- Amazon EC2 Documentation: https://docs.aws.amazon.com/ec2/
- AWS Security Groups Documentation: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
- Red Hat Enterprise Linux Documentation: https://docs.redhat.com/

---

