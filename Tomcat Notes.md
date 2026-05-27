# Apache Tomcat Setup & Administration

## 📌 Overview
Apache Tomcat is a free and open-source web application server used to deploy Java applications.

### Key Points
- Supports deployment of Java applications
- Written in Java
- Default Port: `8080`
- Release Year: `1999`

### Artifact Deployment Locations
| Artifact Type | Location |
|---------------|----------|
| WAR File | `tomcat/webapps` |
| JAR File | `tomcat/lib` |

---

# 🌐 Website vs WebApp

| Type | Description |
|------|-------------|
| Website | Frontend only, DB optional |
| WebApp | Frontend + Backend, DB mandatory |

---

# 🔄 Alternatives to Tomcat
- NGINX
- IIS
- WebSphere
- JBoss
- GlassFish

---

# 🚀 Tomcat Installation & Setup

## Step 1: Create a New Linux Server

Launch an Amazon Linux EC2 instance.

---

## Step 2: Install Java 11

```bash
amazon-linux-extras install java-openjdk11 -y
```

Verify Java installation:

```bash
java -version
```

---

## Step 3: Download Tomcat

Official Website: https://tomcat.apache.org/

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.89/bin/apache-tomcat-9.0.89.tar.gz
```

---

## Step 4: Extract Tomcat Package

```bash
tar -zxvf apache-tomcat-9.0.89.tar.gz
```

---

## Step 5: Configure Tomcat User & Roles

Edit the configuration file:

```bash
vim apache-tomcat-9.0.89/conf/tomcat-users.xml
```

Add the following lines:

```xml
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<user username="tomcat" password="saim123" roles="manager-gui,manager-script"/>
```

---

## Step 6: Enable Remote Access

Edit:

```bash
vim apache-tomcat-9.0.89/webapps/manager/META-INF/context.xml
```

Delete:
- Line 21
- Line 22

This removes access restrictions for Tomcat Manager.

---

## Step 7: Start Tomcat

```bash
sh apache-tomcat-9.0.89/bin/startup.sh
```

---

# 🌍 Access Tomcat in Browser

```bash
http://<PUBLIC-IP>:8080
```

### Login Credentials
- Username: `tomcat`
- Password: `saim123`

---

# ⚙️ Administrative Activities

## 1️⃣ Change Tomcat Port

Edit server configuration:

```bash
vim /root/apache-tomcat-9.0.89/conf/server.xml
```

Find:

```xml
<Connector port="8080" protocol="HTTP/1.1"
```

Change `8080` to desired port.

Restart Tomcat:

```bash
sh /root/apache-tomcat-9.0.89/bin/shutdown.sh
sh /root/apache-tomcat-9.0.89/bin/startup.sh
```

---

## 2️⃣ Change Tomcat Password

Edit:

```bash
vim apache-tomcat-9.0.89/conf/tomcat-users.xml
```

Update password and restart Tomcat:

```bash
sh /root/apache-tomcat-9.0.89/bin/shutdown.sh
sh /root/apache-tomcat-9.0.89/bin/startup.sh
```

---

## 3️⃣ Check Tomcat Logs

```bash
tail -100f apache-tomcat-9.0.89/logs/catalina.out
```

---

# 🔐 RBAC (Role-Based Access Control)

RBAC is used to restrict user permissions in Jenkins.

### Example Users
- `Saim` → Fresher
- `Hazeq` → Experienced

---

## Step 1: Create Users

Navigate:

```text
Manage Jenkins → Users → Create Users
```

Create:
- Saim
- Hazeq

---

## Step 2: Install RBAC Plugin

Navigate:

```text
Dashboard → Manage Jenkins → Plugins
```

Install:
- Role-based Authorization Strategy

---

## Step 3: Configure Authorization

Navigate:

```text
Dashboard → Manage Jenkins → Security
```

Select:
- Authorization → Role-based Strategy

Save configuration.

---

## Step 4: Create & Assign Roles

Navigate:

```text
Manage Roles
```

Create:
- Fresher → Overall Read Access
- Experience → Admin Access

Assign Roles:

```text
Assign Roles → Add User
```

Example:
- `saim` → Fresher

Save changes.

---

# 🔗 Linked Jobs in Jenkins

Linked Jobs means:
- One Jenkins job triggers another job automatically.

Example:
- If `Job-1` builds successfully
- `Job-2` starts automatically

---

# 📘 Useful Commands

## Start Tomcat

```bash
sh apache-tomcat-9.0.89/bin/startup.sh
```

## Stop Tomcat

```bash
sh apache-tomcat-9.0.89/bin/shutdown.sh
```

## Restart Tomcat

```bash
sh apache-tomcat-9.0.89/bin/shutdown.sh
sh apache-tomcat-9.0.89/bin/startup.sh
```

## Check Logs

```bash
tail -100f apache-tomcat-9.0.89/logs/catalina.out
```

## Verify Running Port

```bash
netstat -tunlp | grep 8080
```

---

# 📚 References

- Apache Tomcat Official Website  
  https://tomcat.apache.org/

- OpenJDK Documentation  
  https://openjdk.org/

---

# 👨‍💻 Author

Saim
