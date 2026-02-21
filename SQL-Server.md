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
📂 unkindled/  <---=  You are here 
└── 📂 warm-up/
    └── 📂 SqlStandalone/
        └── 🐳 Dockerfile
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
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -p 1433:1433 --name mssql-server -d mcr.microsoft.com/mssql/server:2022-latest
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
#### SqlStandalone/Dockerfile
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
docker build -f Dockerfile -t mssql-server-image .
docker run -p 1433:1433 --name mssql-server -d mssql-server-image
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
#### I. Stop and Remove the Container
```
docker stop mssql-server
docker rm mssql-server
```
#### II. Remove the Image (if custom-built)
```
docker rmi mssql-server-image
```
#### III. Remove Volumes (if used)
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
### 📜 Scroll I - The First Docker Challenges (2/4)
#### If you choose to benefit from ready-to-use DB when you spin SQL Server container
  - [→ Turn to Page [12]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server-with-init-DB)

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

<p align="center">[11]</p>