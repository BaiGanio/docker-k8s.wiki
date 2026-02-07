Docker Compose

    Create docker-compose.yaml
    Orchestration with Yaml file (SQl Server Only)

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

    Run:

docker compose up -d

    Orchestration with Yaml file (SQl Server + DB)
        Note the next section and clean resources before this example
        You can check and download our ready to use [geography.sql](https://github.com/BaiGanio/docker-k8s/blob/master/src/files/geography.sql) file.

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

Why this works:

    db service: Starts the actual engine.
    db-init service: A helper that stays alive just long enough to run the command.
    sqlcmd: This is the official tool to "feed" the SQL file into the engine. -S db: Points to your database service. -i /geography.sql: Tells it to execute your file. -C: Trusts the server certificate (required for SQL 2022).

[[Back to top ↑](https://github.com/BaiGanio/docker-k8s/wiki/Containerize-and-Run-SQL-Server#top)]