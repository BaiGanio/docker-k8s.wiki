[[Home|Home]]

<h1 align="center"> 🚀 Challenge I [2] - Containerize and Run SQL Server with initial Database</h1>
<p align="center">Quickly create, containerize and run SQL Server with Docker & benefit from ready to use DB.</p>
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-quick-setup">Quick Setup</a> ]
   · · ·
  [ <a href="#-dockerfile">Dockerfile</a> ]
   · · ·
  [ <a href="#-clean">Clean the Mess</a> ] 
</p>

## 📘 Highlights
### ⚡ You will:
- 📦 Create SQL Server
- 📄 Configure Docker Compose
- ❗Require **sql.Dockerfile** to be available in the working directory from [[Challenge I][1]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server)
- ⏱️ Estimated time for completion: **4 minutes**

---

## The working directory
```text
📂 SqlInitDb/
├── 📄 file geography.sql
└── 📄 docker-compose.yaml 
```
Create clean directory for this example
```bash
mkdir SqlinitDb
cd SqlinitDb
```

## The SQL File
To speed things up - check and download this ready-to-use [geography.sql]() script which will create a database called **Geography** ;/ he-he


## Docker Compose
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