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
  [ <a href="#-clean-up">Clean Up</a> ] 
</p>

## 📘 Highlights
### ⚡ You will create:
- 📦 SQL Server
- 📄 Dockerfile
- ⏱️ Estimated time for completion: **4 minutes**

---

## Quick setup
You can use your favorite terminal ;/
#### Step 1. Pull the SQL Server image 
```powershell 
docker pull mcr.microsoft.com/mssql/server:2022-latest
```
#### Step 2. Run the container
```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -p 1433:1433 --name test-sqlserver -d mcr.microsoft.com/mssql/server:2022-latest
```
  - `SA_PASSWORD` must meet SQL Server’s complexity requirements
  - Port `1433` maps SQL Server to your host
#### Step 3. 🎉 Verify & Connect to SQL Server
```
docker ps
```
  - Use VS Code, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `P@ssw0rd`

<h4 align="left" style="font-size: 90%; opacity: 0.7;" id>
  Step 4. <a href="#-clean-up">🧹 Clean Up</a>
</h4>

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## Dockerfile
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
#### Step 1. Build the image
```
docker build -f sql.Dockerfile -t test-sqlserver .
```
#### Step 2. Run the container
```
docker run -p 1433:1433 --name test-sqlserver -d test-sqlserver
```
#### Step 3. Verify & Connect to SQL Server
```
docker ps
```
  - Use VS Code, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `P@ssw0rd`

<h4 align="left" style="font-size: 90%; opacity: 0.7;" id>
  Step 4. <a href="#-clean-up">🧹 Clean Up</a>
</h4>

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean Up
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

