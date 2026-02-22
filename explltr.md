### 🐳 9. Dockerfile for Minimal API
#### Demo.Api/Dockerfile
```bash
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY Demo.Api.csproj .
RUN dotnet restore Demo.Api.csproj

COPY . .
RUN dotnet publish Demo.Api.csproj -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "Demo.Api.dll"]
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## Docker Compose
### 🐋 Docker Compose with SQL Server
Go to the solution root (DotNetMinimalApiMssql) and create:
#### docker-compose.yml
```bash
version: '3.9'

services:
  mssql:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: demo_mssql
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong!Passw0rd
    ports:
      - "1433:1433"
    volumes:
      - mssql_data:/var/opt/mssql

  api:
    build:
      context: ./Demo.Api
    container_name: demo_api
    depends_on:
      - mssql
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=mssql;Database=DemoDb;User=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True
    ports:
      - "5000:8080"

volumes:
  mssql_data:
```

