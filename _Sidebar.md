<h1 align="center">Artifacts Of The Ancients</h1>

- [geography.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/sql/geography.sql)
- [company.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/sql/company.json)
- [planets.sql](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/sql/planets.sql)
- [planets.json](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/json/planets.json)
- [Planet.cs](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/files/csharp/Planet.cs)
- [SeedState.cs](https://github.com/BaiGanio/unkindled/wiki/Seed-State-C-II-1)
- [HelpMe.cs - Challenge I [0]](https://github.com/BaiGanio/unkindled/wiki/Help-Me-CI-0)
- [HelpMe.cs - Challenge II [1]](https://github.com/BaiGanio/unkindled/wiki/Help-Me-CII-1)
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
  - `docker pull mcr.microsoft.com/mssql/server:2022-latest`
  - `docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=s3cr3tP@$$" -p 1434:1433 --name mssql-server -v mssql_server_data:/var/opt/mssql -d mcr.microsoft.com/mssql/server:2022-latest`
- Shared Network
  - `docker network create shared-network`
  - `docker network connect shared-network mssql-server`

***