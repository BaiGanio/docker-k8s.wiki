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
📂 warm-up/  <---=  You are here
└── 📂 SqlInitDb/
    ├── 📄 planets.sql
    └── 📄 docker-compose.yaml 
```
### ⚡ You will:
- 📦 Create SQL Server
- 📄 Configure services with Docker Compose
- 🧹 Know how to clean your ashes
- ⏱️ Estimated time of suffering: **4 minutes**

---

## 🎇 Quick Setup
1. Create clean directory & place yourself in it
```bash
mkdir SqlInitDb
cd SqlInitDb
```
2. Make sure the Artifact of The Ancients called [planets.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/dotnet/common/planets.sql) is in your pocket. 

That was quick! 

;/ He-he

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🉑 Yaml 
Orchestration with Yaml file
#### I. Create a file named `docker-compose.yaml`
```bash
services:
  mssql-server:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: mssql-server
    environment:
      - ACCEPT_EULA=Y
      - MSSQL_SA_PASSWORD=P@ssw0rd
    ports:
      - "1433:1433"

  db-init:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: db-init
    depends_on:
      - mssql-server
    volumes:
      - ./planets.sql:/planets.sql
    # This command waits 15s for the DB to wake up, then runs the script
    command: >
      bash -c "sleep 15s && /opt/mssql-tools18/bin/sqlcmd -S mssql-server -U sa -P 'P@ssw0rd' -d master -i /planets.sql -C"
```

#### Why this will work? 🧐
- **mssql-server** service: Starts the actual engine.
- **db-init** service: A helper that stays alive just long enough to run the command.
- **sqlcmd**: This is the official tool to "feed" the SQL file into the engine. 
- **-S db**: Points to your database service. 
- **-i /geography.sql**: Tells it to execute your file. 
- **-C**: Trusts the server certificate (required for SQL 2022).

#### II. Run
```bash
docker compose up -d
```
#### III. Verify with your favorite SQL Management Studio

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
### 📜 Scroll I - The First Docker Challenges (3/3)
#### If you choose to use console app to fetch from DB
  - [→ Turn to Page [14]]()
### 📜 Scroll II - Easy Or Not?
#### If you choose to containerize .NET Minimal API, seed the DB & enable migrations
  - [→ Turn to Page [21]]() (2/3)
#### If you choose to learn about multi-stage builds of .NET Minimal API + DB  
  - [→ Turn to Page [22]]() (3/3)
<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

<p align="center">[12]</p>