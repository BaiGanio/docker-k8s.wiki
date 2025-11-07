### Introduction
This demo aims to show you how quickly you can create, containerize and run SQL Server.  
- suitable for rapid development
- demo SDK and Runtime: `8.0-preview`
- time for completion: `3 mins`

---

### Step-by-step setup
Be wise and choose/create working directory for this walkthrough.

1. Pull the SQL Server image: 
```powershell 
docker pull mcr.microsoft.com/mssql/server:2022-latest
```
2. Run the container:
```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=YourStrong!Passw0rd" \
  -p 1433:1433 --name sqlserver \
  -d mcr.microsoft.com/mssql/server:2022-latest
```
  - `SA_PASSWORD` must meet SQL Server’s complexity requirements
  - Port `1433` maps SQL Server to your host
3. Verify it's running
```
docker ps
```
4. Connect to SQL Server
  - Use Azure Data Studio, DBeaver, or sqlcmd
  - Host: `localhost`, Port: `1433`, User: `sa`, Password: `YourStrong!Passw0rd`

---

### Standalone Dockerfile
1. Create a file called `sql.Dockerfile`
```
# Use official SQL Server image
FROM mcr.microsoft.com/mssql/server:2022-latest

# Set required environment variables
ENV ACCEPT_EULA=Y
ENV SA_PASSWORD=YourStrong!Passw0rd

# Expose SQL Server port
EXPOSE 1433

# Default command to run SQL Server
CMD ["/opt/mssql/bin/sqlservr"]
```
2. Build the image
```
docker build -f sql.Dockerfile -t test-sql .
```
3. Run the container
```
docker run -p 1433:1433 --name test-sql -d test-sql
```

---

### Optional: Docker Compose Setup

- Orchestration with `Yaml` file

```yaml
version: '3.8'
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: sqlserver
    ports:
      - "1433:1433"
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong!Passw0rd
```

- Run:
```
docker compose up -d
```

---

### Clean SQL Server Docker setup
1. Stop and Remove the Container
```
docker stop test-sql
docker rm test-sql
```
2. Remove the Image (if custom-built)
```
Remove the Image (if custom-built)
```
3. Remove Volumes (if used)
```
docker volume ls        # list volumes
docker volume rm sqlvolume
```







