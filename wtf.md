<table align="center">
  <tr>
    <th align="center">
      <h1>𝔚𝔞𝔯𝔪 𝔘𝔭 🔥</h1>
      The Tutorial Area
    </th>
    <th align="center">
      <h1>𝔈𝔞𝔰𝔶 🟢</h1>
      Enemies still politely wait their turn
    </th>
  </tr>

  <tr>
    <!-- WARM UP LINKS -->
    <td align="">
      <a href="https://github.com/BaiGanio/docker-k8s/wiki/Containerize-a-.NET-console-app">
        𝗖𝗼𝗻𝘁𝗮𝗶𝗻𝗲𝗿𝗶𝘇𝗲 𝗮 .𝗡𝗘𝗧 𝗰𝗼𝗻𝘀𝗼𝗹𝗲 𝗮𝗽𝗽
      </a>
    </td>
    <td align="">
      <a href="https://github.com/BaiGanio/docker-k8s/wiki/Containerize-and-Run-SQL-Server">
        𝗖𝗼𝗻𝘁𝗮𝗶𝗻𝗲𝗿𝗶𝘇𝗲 𝗮𝗻𝗱 𝗥𝘂𝗻 𝗦𝗤𝗟 𝗦𝗲𝗿𝘃𝗲𝗿 (𝗚𝗲𝗼𝗴𝗿𝗮𝗽𝗵𝘆 𝗗𝗕)
      </a>
      <br>
      <a href="https://github.com/BaiGanio/docker-k8s/wiki/Containerize-a-.NET-Core-API-(Minimal-API-support)">
        𝗖𝗼𝗻𝘁𝗮𝗶𝗻𝗲𝗿𝗶𝘇𝗲 𝗮 .𝗡𝗘𝗧 𝗖𝗼𝗿𝗲 𝗔𝗣𝗜 (𝗠𝗶𝗻𝗶𝗺𝗮𝗹 𝗔𝗣𝗜) + 𝗚𝗲𝗼𝗴𝗿𝗮𝗽𝗵𝘆 𝗗𝗕
      </a>
    </td>
  </tr>
</table>



# 🚀 Containerizing a .NET Console App

A quick walkthrough showing how to build and containerize a .NET console application using a classic `Dockerfile`.

---

## 📘 Introduction

This demo highlights:

- ⚡ Rapid development workflow  
- 📄 Original article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows  
- 🧪 SDK & Runtime: `8.0-preview`  
- ⏱️ Estimated time: **3 minutes**

> **ℹ️ Note**  
> Console apps currently **do not** benefit from built‑in Docker support in .NET.  
> That’s why we use a traditional `Dockerfile`.

---

## 🖥️ Check the System

To verify your installed .NET SDK:

```powershell
dotnet --info
```

---

## 🛠️ Create the App

Choose or create a working directory for this walkthrough.

### 1. Create a new console project

```powershell
dotnet new console -n DotNet.Docker -o App
```

### 2. Run the app

```powershell
cd App
dotnet run
```

### 3. Open the project

- `code .` for **VS Code**
- or use **Notepad++**

### 4. Replace `Program.cs` with:

```csharp
var counter = 0;
var max = args.Length is not 0 ? Convert.ToInt32(args[0]) : -1;
while (max is -1 || counter < max)
{
    TextColorizer($"Counter: {++counter}");
    await Task.Delay(TimeSpan.FromMilliseconds(1_000));
}

static void TextColorizer(string text)
{
    var colors = Enum.GetValues(typeof(ConsoleColor));
    var color = (ConsoleColor)colors.GetValue(Random.Shared.Next(colors.Length));    
    Console.ForegroundColor = color;
    Console.WriteLine($"{text} -> {color}");
    Console.ResetColor();
}
```

### 5. Run with a parameter

```powershell
dotnet run -- 7
```

---

## 🐳 Dockerfile Explained

Create a file named `Dockerfile` inside the `App` directory:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0-preview AS build-env
WORKDIR /App

# Copy everything
COPY . ./
# Restore as distinct layers
RUN dotnet restore
# Build and publish a release. This command compiles the app into the out folder.
RUN dotnet publish -c Release -o out

# Build runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0-preview
WORKDIR /App
COPY --from=build-env /App/out .
ENTRYPOINT ["dotnet", "DotNet.Docker.dll"]
```

### Build the image

```powershell
docker build -t colorized-counter-image -f Dockerfile .
```

### Run it once with parameters

```powershell
docker run -it --rm colorized-counter-image 7
```

> **💡 Tip**  
> `-it` allows stopping the running process with **Ctrl+C**.  
> `--rm` removes the container automatically afterward.

---

## 📦 Working With the Container

Create a container named `core-counter`:

```powershell
docker create --name core-counter colorized-counter-image
docker start core-counter
```

List running containers:

```powershell
docker ps
```

---

## 🧹 Clean Up Resources

Stop and remove the container:

```powershell
docker stop core-counter
docker rm core-counter
```

Remove the image:

```powershell
docker rmi colorized-counter-image
```

---
