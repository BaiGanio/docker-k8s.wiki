[[Home|Home]]

<h1 align="center"> 🚀 Challenge I [1] - Containerize and Run SQL Server</h1>
<p align="center">This demo aims to show you how quickly you can create, containerize and run SQL Server with Docker. </p>
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-quick-setup">Quick Setup</a> ]
   · · ·
  [ <a href="#-dockerfile">Build Image & Run Container</a> ]
   · · ·
  [ <a href="#-clean">Clean</a> ] 
   · · ·
  [ <a href="#-choices-of-destiny">Choices Of Destiny</a> ] 
</p>

## 📘 Highlights
### 🏗️ Project structure
```text
📂 unkindled/
└── 📂 dotnet/
    └── 📂 warm-up
        └── 📂 SqlStandalone/
            ├── 🐳 sql.Dockerfile
```
### ⚡ You will:
- 📦 Create SQL Server
- 📄 Configure Dockerfile
- :scroll: Acknowledge the two quick ways to spin SQL Server container
- 🧹 Know how to clean your mess
- ⏱️ Estimated time for completion: **4 minutes**
---
## 🎇 Quick setup
You can use your favorite terminal ;/
#### Step 1. Pull the SQL Server image 
```powershell 
docker pull mcr.microsoft.com/mssql/server:2022-latest
```
#### Step 2. Run the container
```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -p 1433:1433 --name test-sqlserver -d mcr.microsoft.com/mssql/server:2022-latest
```
#### Step 3. 🎉 Verify & Connect to SQL Server
```
docker ps
```
  - Use VS Code, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `P@ssw0rd`

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🐳 Dockerfile
Create a working directory and from in it name your own Dockerfile
#### SqlStandalone/sql.Dockerfile
```
# Use official SQL Server image
FROM mcr.microsoft.com/mssql/server:2022-latest

# Set required environment variables
ENV ACCEPT_EULA=Y
ENV SA_PASSWORD=P@ssw0rd

# Expose SQL Server port
EXPOSE 1433

# Default command to run SQL Server
CMD ["/opt/mssql/bin/sqlservr"]
```
#### Step 1. Build the image & run the container
```
docker build -f sql.Dockerfile -t test-sqlserver .
docker run -p 1433:1433 --name test-sqlserver -d test-sqlserver
```
#### Step 2. Verify & Connect to SQL Server
```
docker ps
```
  - Use VS Code, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `P@ssw0rd`

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean
#### Step 1. Stop and Remove the Container
```
docker stop test-sqlserver
docker rm test-sqlserver
```
#### Step 2. Remove the Image (if custom-built)
```
docker rmi test-sqlserver
```
#### Step 3. Remove Volumes (if used)
```
docker volume ls        # list volumes
docker volume rm sqlvolume
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🌷 Choices Of Destiny
 - Congrats! If You travel so far, You have achieved still nothing, besides a quick walk in the park. ;/
### 🏠 You approach a workstation.
 - Parts of two ancient scrolls are in front of you. Take a rest, read & don't think too much. Ain't started yet!
### 📜 Scroll I - The First Docker Challenges (missing part)
#### If you choose to use console app to fetch from DB
  - [→ Turn to Challenge I [4]] - not ready yet
### 📜 Scroll II - Easy or Not?
#### If you choose to benefit from ready-to-use DB when you spin SQL Server container
  - [→ Turn to Challenge I [2]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server-with-init-DB)
#### If you choose to learn about multi-stage builds of .NET Minimal API + DB  
  - [→ Turn to Challenge II [0]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server)

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---