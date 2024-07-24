Welcome to the docker-k8s wiki!

The main goal is to be shown how quickly to create and **containerize .NET 8** applications. Examples shown are suitable for **rapid** development and the inspiration came from the article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows

---

```
docker pull mcr.microsoft.com/azure-sql-edge
```
```
docker run --cap-add SYS_PTRACE -e 'ACCEPT_EULA=1' -e 'MSSQL_SA_PASSWORD=s3cr3tP@$$' -p 1433:1433 --name azuresqledge -d mcr.microsoft.com/azure-sql-edge
```
---

### Check the System
- Run `dotnet --info` command to determine which SDK you're using.
### Create working space
- Be wise and choose/create **working directory** for each of the topics. Newer rely on `all-in-one` approach.