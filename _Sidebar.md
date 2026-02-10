<h1 align="center">ℜ𝔢𝔩𝔦𝔠𝔰 𝔒𝔣 𝔗𝔥𝔢 𝔄𝔫𝔠𝔦𝔢𝔫𝔱𝔰</h1>

- [geography.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/docs/geography.sql)
- [company.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/docs/planets.json)
- [planets.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/docs/planets.sql)
- [planets.json](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/docs/planets.json)


---

<h2 align="center"> ⚔️ Check Your Arsenal</h2>

- Terminal (PowerShell, Bash, etc.)
- Docker Desktop or else daemon
- .NET SDK 10.0 & above
- kubectl
- local k8s cluster
- VS Code or else text editor
- a computer ;/

***

<h2 align="center">📜 Scroll fragments</h2>

- 🖥️ Confirm the setup
  - `dotnet --info` - checks the .NET SDK
  - `docker info` - basic Docker info
  - `docker version` - for version details
  - `docker ps` - check the Docker daemon 
  - `az -- version` - Azure CLI
    - macOS: `brew update && brew install azure-cli`
- 🛠️ Build & Run
  - (Windows/Linux)
    - `docker-compose up` 
  - MacBook Pro with M1 Pro chip:
    - `docker-compose -f docker-compose.yml -f docker-compose.mac.override.yml up`

***

<h2 align="center">Quick SQL Server</h2>

- Image
  - `docker pull mcr.microsoft.com/azure-sql-edge`
- Container
  - `docker run --cap-add SYS_PTRACE -e 'ACCEPT_EULA=1' -e 'MSSQL_SA_PASSWORD=s3cr3tP@$$' -p 1433:1433 --name azuresqledge -d mcr.microsoft.com/azure-sql-edge`

***