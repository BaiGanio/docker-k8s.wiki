[[Home|Home]]

<h1 align="center"> 🚀 Containerize and Run SQL Server</h1>
<p align="center">This demo aims to show you how quickly you can create, containerize and run SQL Server with Docker. </p>
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#quick-setup">Quick Setup</a> ]
   · · ·
  [ <a href="#-dockerfile">Dockerfile</a> ]
   · · ·
  [ <a href="#docker-compose">Docker Compose</a> ] 
   · · ·
  [ <a href="#-clean-up-resources">Clean Up</a> ] 
</p>

## 📘 Highlights
### ⚡ You will create:
- 📦 SQL Server
- Seed data
- 📄 Dockerfile
- 📄 Docker Compose with SQL Server
- 🧪 Auto-migrations on startup
- ⏱️ Estimated time for completion: **7 minutes**

---

## Quick setup
### 1. Pull the SQL Server image: 
```powershell 
docker pull mcr.microsoft.com/mssql/server:2022-latest
```
### 2. Run the container:
```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -p 1433:1433 --name test-sqlserver -d mcr.microsoft.com/mssql/server:2022-latest
```
  - `SA_PASSWORD` must meet SQL Server’s complexity requirements
  - Port `1433` maps SQL Server to your host
### 3. Verify it's running
```
docker ps
```
### 4. Connect to SQL Server
  - Use Azure Data Studio, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `P@ssw0rd`

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## Dockerfile
1. Create a file called `sql.Dockerfile` and paste the below code.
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
2. Build the image
```
docker build -f sql.Dockerfile -t test-sqlserver .
```
3. Run the container
```
docker run -p 1433:1433 --name test-sqlserver -d test-sqlserver
```
4. Verify it's running
```
docker ps
```
5. Connect to SQL Server
  - Use Azure Data Studio, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `P@ssw0rd`

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## Docker Compose

- Create `docker-compose.yaml`
- Orchestration with `Yaml` file (SQl Server Only)

```yaml
version: '3.8'
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: test-sqlserver
    ports:
      - "1433:1433"
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=P@ssw0rd
```

- Run:
```
docker compose up -d
```

- Orchestration with `Yaml` file *(SQl Server + DB)*
  - Note the next section and clean resources before this example
  - You can check and download our ready to use [geography.sql](https://github.com/BaiGanio/docker-k8s/blob/master/src/files/geography.sql) file.
```yaml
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

Why this works:
- db service: Starts the actual engine.
- db-init service: A helper that stays alive just long enough to run the command.
- sqlcmd: This is the official tool to "feed" the SQL file into the engine.
  -S db: Points to your database service.
  -i /geography.sql: Tells it to execute your file.
  -C: Trusts the server certificate (required for SQL 2022).

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

### Clean resources
1. Stop and Remove the Container
```
docker stop test-sqlserver
docker rm test-sqlserver
```
2. Remove the Image (if custom-built)
```
docker rmi test-sqlserver
```
3. Remove Volumes (if used)
```
docker volume ls        # list volumes
docker volume rm sqlvolume
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

### Optional
There is a cases when we want to have ready to use database when the container spin
```
docker pull mcr.microsoft.com/azure-sql-edge
```
```
docker run --cap-add SYS_PTRACE -e 'ACCEPT_EULA=1' -e 'MSSQL_SA_PASSWORD=s3cr3tP@$$' -p 1433:1433 --name azuresqledge -d mcr.microsoft.com/azure-sql-edge
```




-

<table>
  <thead>
    <tr>
      <th>Requirement</th>
      <th>Specification</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Minimum Length</strong></td>
      <td>8 characters</td>
    </tr>
    <tr>
      <td><strong>Maximum Length</strong></td>
      <td>128 characters</td>
    </tr>
    <tr>
      <td><strong>Character Variety</strong></td>
      <td>
        Must contain characters from 3 of these 4 groups:
        <ul>
          <li>Uppercase letters (A-Z)</li>
          <li>Lowercase letters (a-z)</li>
          <li>Base 10 digits (0-9)</li>
          <li>Non-alphanumeric symbols (e.g., !, $, #, %)</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><strong>Account Name Check</strong></td>
      <td>Password cannot contain the login name</td>
    </tr>
    <tr>
      <td><strong>Enforcement Mechanism</strong></td>
      <td>Windows <a href="https://learn.microsoft.com">NetValidatePasswordPolicy</a></td>
    </tr>
    <tr>
      <td><strong>Activation Command</strong></td>
      <td>Set <code>CHECK_POLICY = ON</code> via <a href="https://learn.microsoft.com">CREATE LOGIN</a> or <a href="https://learn.microsoft.com">ALTER LOGIN</a></td>
    </tr>
  </tbody>
</table>

