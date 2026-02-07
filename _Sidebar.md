<h1 align="center">ℜ𝔢𝔩𝔦𝔠𝔰 𝔒𝔣 𝔗𝔥𝔢 𝔄𝔫𝔠𝔦𝔢𝔫𝔱𝔰</h2>
<table align="center">
 <tr>
 <tr>
  <td>
    <h3 align="center">
    <a target="_blank" href="https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/src/files/geography.sql">geography.sql</a>
  </h3>
 </td>
<td>
  <h3 align="center">
   <a href="https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/src/files/planets.json">company.sql</a>
  </h3>

</td>
<td>
  <h3 align="center">
   <a href="https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/src/files/planets.json">planets.json</a>
  </h3>

</td>
 </tr>
</table>

---

<h2 align="center">❗Make Sure You Have</h2>

-  Docker Desktop
- .NET SDK 8.0-preview
- A terminal (PowerShell, Bash, etc.)
- Optional: VS Code
- a computer ;/

***

<h2 align="center">🖥️ Check The System</h2>

- `dotnet --info` - checks the .NET SDK
- `docker info` - basic Docker info
- `docker version` - for version details
- `docker ps` - check the Docker daemon 
- `az -- version` - Azure CLI
  - macOS: `brew update && brew install azure-cli`
    
***

<h2 align="center">🛠️ Build & Run</h2>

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