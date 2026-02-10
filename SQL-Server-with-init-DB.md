[[Home|Home]]

<h1 align="center"> 🚀 Challenge I [2] - Containerize and Run SQL Server with initial Database</h1>
<p align="center">Quickly create, containerize and run SQL Server with Docker & benefit from ready to use DB.</p>
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-quick-setup">Quick Setup</a> ]
   · · ·
  [ <a href="#-yaml">YAML</a> ]
   · · ·
  [ <a href="#-clean">Clean</a> ] 
   · · ·
  [ <a href="#-choices-of-destiny">Choices Of Destiny</a> ]
</p>

## 📘 Highlights
### 🏗️ Project structure
```text
📂 WarmUp/
└── 📂 SqlInitDb/
    ├── 📄 geography.sql
    └── 📄 docker-compose.yaml 
```
### ⚡ You will:
- 📦 Create SQL Server
- 📄 Configure Docker Compose
- 🧹 Know how to clean your mess
- ⏱️ Estimated time for completion: **4 minutes**

---

## 🎇 Quick Setup
Create clean directory for this example
```bash
mkdir SqlInitDb
cd SqlInitDb
```

#### To speed things up - check and download this ready-to-use [geography.sql]() script which will create a database called **Geography** ;/ he-he

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🥱 Yaml
Orchestration with Yaml file
#### SqlInitDb/docker-compose.yaml
```bash
services:
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: test-sqlserver
    environment:
      - ACCEPT_EULA=Y
      - MSSQL_SA_PASSWORD=P@ssw0rd
    ports:
      - "1433:1433"

  db-init:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: db-init
    depends_on:
      - db
    volumes:
      - ./geography.sql:/geography.sql
    # This command waits 15s for the DB to wake up, then runs the script
    command: >
      bash -c "sleep 15s && /opt/mssql-tools18/bin/sqlcmd -S db -U sa -P 'P@ssw0rd' -d master -i /geography.sql -C"
```

#### Why this will work? 🧐
- **db** service: Starts the actual engine.
- **db-init** service: A helper that stays alive just long enough to run the command.
- **sqlcmd**: This is the official tool to "feed" the SQL file into the engine. 
- **-S db**: Points to your database service. 
- **-i /geography.sql**: Tells it to execute your file. 
- **-C**: Trusts the server certificate (required for SQL 2022).

#### Run
```bash
docker compose up -d
```
<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean

---

## 🌷 Choices Of Destiny
 - Congrats! If You travel so far, You still haven't achieved a dime, besides this was too easy. ;/
### 🏠 You approach a workstation.
 - Parts of two ancient scrolls are in front of you. Take a rest & read & think.
### 📜 Scroll I - The First Docker Challenges (missing part)
#### If you choose to use console app to fetch from DB
  - [→ Turn to Challenge I [4]] - not ready yet
### 📜 Scroll II - Easy or Not?
#### If you choose to learn about multi-stage builds of .NET Minimal API + DB  
  - [→ Turn to Challenge II [0]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server)
### 📜 Scroll II - Easy or Not? 
#### If you choose to learn about multi-stage builds of .NET Minimal API + DB  
  - [→ Turn to Challenge II [0]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server)
<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

<p align="center">[12]</p>