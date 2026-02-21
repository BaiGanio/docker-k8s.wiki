<h1 align="center">Artifacts Of The Ancients</h1>

- [geography.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/sql/geography.sql)
- [company.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/sql/planets.json)
- [planets.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/sql/common/planets.sql)
- [planets.json](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/json/planets.json)
- [Planet.cs](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/csharp/Planet.cs)

---

<h2 align="center"> ⚔️ Warrior Arsenal</h2>
<p align="center">
→ Terminal (PowerShell, Bash, etc.)<br>
→ Docker Desktop or else daemon<br>
→ .NET SDK<br>
→ kubectl<br>
→ local k8s cluster<br>
→ VS Code or else text editor<br>
→ a computer? · He-he ;/
</p>
<p align="center">***</p>

<h2 align="center"> 💀 Battle Fragments</h2>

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
- Quick SQL Server
  - Image
  - `docker pull mcr.microsoft.com/azure-sql-edge`
  - Container
  - `docker run --cap-add SYS_PTRACE -e 'ACCEPT_EULA=1' -e 'MSSQL_SA_PASSWORD=s3cr3tP@$$' -p 1433:1433 --name azuresqledge -d mcr.microsoft.com/azure-sql-edge`

***