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
📂 warm-up/  <---=  You are here 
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
#### Step 2. Create and run a named SQL server container
```Dockerfile
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" \
  -p 1434:1433 \
  --name standalone-mssql-server \
  --network unkindled-shared-network \
  -v standalone_mssql_server_data:/var/opt/mssql \
  -d mcr.microsoft.com/mssql/server:2022-latest
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🐳 Dockerfile
Create a working directory and `Dockerfile`
#### SqlStandalone/Dockerfile
```
# Use official SQL Server image
FROM mcr.microsoft.com/mssql/server:2022-latest

# Set required environment variables
ENV ACCEPT_EULA=Y
ENV SA_PASSWORD=P@ssw0rd

# Expose SQL Server port different from default 1433
EXPOSE 1434

# Default command to run SQL Server
CMD ["/opt/mssql/bin/sqlservr"]
```
#### Step 1/2. Build custom image & run the container
```
docker build -f sql.Dockerfile -t standalone-mssql-server-image .
docker run -p 1434:1433 \
  --name standalone-mssql-server \
  --network unkindled-shared-network \
  -v standalone_mssql_server_data:/var/opt/mssql \
  -d standalone-mssql-server-image

```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🔗 The Network
- To make sure your `standalone-mssql-server` is visible for the other containers:
  - Place them on the same Docker network. 
  - By default, containers can only see each other if they share a network.

#### Step 1. Create a Shared Network
```bash
docker network create unkindled-shared-network
```
#### Step 2. Connect the SQL Server to the Network
```bash
docker network connect unkindled-shared-network standalone-mssql-server
```
> ! With docker compose there will be no need to do that. The network is configuret automatically.   

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean
#### I. Stop and Remove the Container
```
docker stop standalone-mssql-server
docker rm standalone-mssql-server
```
#### II. Remove the Image (if custom-built)
```
docker rmi standalone-mssql-server-image
```
#### III. Remove Volumes (if used)
```
docker volume ls        # list volumes
docker volume rm standalone_mssql_server_data
```
#### IV. remove a network and disconnect all attached containers
```bash
docker network ls.      # list networks
docker network rm -f unkindled-shared-network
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