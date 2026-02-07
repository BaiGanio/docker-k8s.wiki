[[Home|Home]]

<h1 align="center"> 🚀 Containerizing a .NET Console App</h1>

<p align="center">A quick walkthrough showing how to build and containerize a .NET console application using a classic <b>Dockerfile</b>.</p>
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#%EF%B8%8F-create-the-app">Create The App</a> ]
   · · ·
  [ <a href="#-dockerfile-explained">Dockerfile Explained</a> ]
   · · ·
  [ <a href="#-working-with-the-container">Working With The Container</a> ] 
   · · ·
  [ <a href="#-clean-up-resources">Clean Up</a> ] 
</p>

---

## 📘 Introduction
### Highlights

- ⚡ Rapid development workflow  
- 📄 Original article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows  
- 🧪 SDK & Runtime: `8.0-preview`  
- ⏱️ Estimated time: **3 minutes**

> **ℹ️ Note**  
> Console apps currently **do not** benefit from built‑in Docker support in .NET.  
> That’s why we use a traditional **Dockerfile**.

### Before You Begin

#### Make Sure You Have:
- Docker Desktop
- .NET SDK 8.0-preview
- A terminal (PowerShell, Bash, etc.)
- Optional: VS Code

### What You Will Build

#### You will create:

- A .NET console app
- A multi-stage Docker image
- A runnable container that prints a colorful counter
- A clean workflow for building, running, and cleaning up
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

### 6. Expected output

```
Counter: 1 -> DarkYellow
Counter: 2 -> Green
Counter: 3 -> Cyan
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🐳 Dockerfile Explained
Create a file named `Dockerfile` inside the `App` directory:
```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0-preview AS build-env
WORKDIR /App

# Copy everything
COPY . ./
# Restore as distinct layers
RUN dotnet restore
# Build and publish a release. This command will compiles the app into the out folder.
RUN dotnet publish -c Release -o out

# Build runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0-preview
WORKDIR /App
COPY --from=build-env /App/out .
ENTRYPOINT ["dotnet", "DotNet.Docker.dll"]
```
#### Why multi-stage builds?

- Smaller final image
- Faster rebuilds
- Cleaner separation of build vs runtime

### Build & Run
#### Build the image
```
docker build -t colorized-counter-image -f Dockerfile .
```
#### Run it once with parameters
```
docker run -it --rm colorized-counter-image 7
```
#### Expected output inside Docker

```
Counter: 1 -> Blue
Counter: 2 -> Red
Counter: 3 -> Magenta
```

> **💡 Tip**  
> `-it` allows stopping the running process with **Ctrl+C**.  
> `--rm` removes the container automatically afterward.

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 📦 Working With the Container
### Create a container named `core-counter`:

```
docker create --name core-counter colorized-counter-image
docker start core-counter
```
### View logs

```powershell
docker logs core-counter
```
### List running containers

```
docker ps
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## Passing Environment Variables (Optional)

```powershell
docker run -e MAX=10 colorized-counter-image:1.0
```

Modify your app to read:

```csharp
var max = Environment.GetEnvironmentVariable("MAX");
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean Up Resources

- Stop and remove the container:
```
docker stop core-counter
docker rm core-counter
```
- Remove the image:
```
docker rmi colorized-counter-image
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---