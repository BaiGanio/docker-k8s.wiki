Welcome to the docker-k8s wiki!

The main goal is to be shown how quickly to create and **containerize .NET 8** applications. Examples shown are suitable for **rapid** development and the inspiration came from the article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows

---


### Check the System
- Run `dotnet --info` command to determine which .NET SDK you're using.
- Run `docker info` for basic Docker system info
  - Shows version, storage driver, container count, network config, and more.
- Run `docker version` for version details
  - Displays client and server versions, API versions, build details.
- Run `docker ps` to check if Docker is running
  - If this errors out, Docker daemon might not be running.

---
