[[Home|Home]]

<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-Highlights">Highlights</a> ]
   · · ·
  [ <a href="#-The-First-Ember">The First Ember</a> ]
   · · ·
  [ <a href="#-dockerfile-explained">Dockerfile</a> ]
   · · ·
  [ <a href="#-working-with-the-container">Container</a> ] 
   · · ·
  [ <a href="#-Clean">Cleansing the Ash</a> ] 
   · · ·
  [ <a href="#-choices-of-destiny">Choices Of Destiny</a> ] 
</p>

---

<h1 align="center"> 🚀 Challenge I [0] - Containerizing a .NET Console App</h1>
<h4 align="center"> A tale of a lone Unkindled who seeks to bind a humble .NET Console App within a vessel of iron and flame.</h4>
<p align="center">***</p>
<p align="center"><b>In the fading age of code,</b><br> even the humblest console app is vulnerable to chaos — broken dependencies, corrupted environments, and machines that forget their purpose.<br>
To bind such an app within a Docker container is to grant it form and stability.<br> A vessel untouched by the decay of the outside world.<br> Inside this iron shell, the app runs the same in every realm, immune to the whims of hosts and hardware.<br>
It becomes portable, reproducible, and ready to be summoned anywhere the flame of Docker still burns.
</p>
<p align="center">
<b>And in this binding, the Unkindled Developer finds peace — for what is containerization, if not a shield against the entropy of the digital abyss?<b>
</p>
<p align="center">***</p>
<p align="center">A chronicle describing how one may imprison a mortal console application inside a Docker container.<br>A ritual as old as the <b>First Flame 🔥</b>.</p>
<p align="center">***</p>

---

## 📘 Highlights
### 🏗️ Project structure
```text
📂 warm-up/
└── 📂 Console/
    ├── 🐳 Dockerfile
    ├── 📄 Console.Docker.csproj
    └── 📄 Program.cs 
```
### ⚡ You shall learn to:
- Conjure a .NET console app
- Forge multi-stage Docker image
- Summon container that prints a colorful counter
- Walk the path of build, run, and despair
- Cleanse the remnants of your failures
- ⏱️ Estimated suffering: **5 minutes**
> **❗A Warning to the Unkindled**  
> Console apps are currently **forsaken** by built‑in Docker support in .NET.  
> Thus, you must rely on the ancient rite of the **Dockerfile**.  
> The registry of Microsoft has not yet offered images for version 10.0.    
> Ensure your `.csproj` binds itself to `<TargetFramework>net8.0</TargetFramework>`.

---

## 🎇 The First Ember
#### 1. Conjure a new console artifact & run it

```powershell
dotnet new console -n Console.Docker -o Console
cd Console
dotnet run
```
#### 2. Inscribe the runes of power
- replace `Program.cs` with:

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

- replace in `.csproj` with:
```text
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

#### 3. Invoke the spell with a parameter

```powershell
dotnet run -- 7
```

- expected omen

``` text
Counter: 1 -> DarkYellow
Counter: 2 -> Green
Counter: 3 -> Cyan
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🐳 Dockerfile Explained
- Create a file named `Dockerfile` inside the `Console` directory:
```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build-env
WORKDIR /Console

# Copy everything
COPY . ./
# Restore as distinct layers
RUN dotnet restore
# Build and publish a release. This command will compiles the app into the out folder.
RUN dotnet publish -c Release -o out

# Build runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /Console
COPY --from=build-env /Console/out .
ENTRYPOINT ["dotnet", "Console.Docker.dll"]
```
- Why multi-stage builds?
  - Smaller final image
  - Faster rebuilds
  - Cleaner separation of build vs runtime

- Summon the image & awaken the container
```
docker build -t colorized-counter-image -f Dockerfile .
docker run -it --rm colorized-counter-image 7
```

- vision appears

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
#### Forge a named container `core-counter`:

```
docker create --name core-counter colorized-counter-image
docker start core-counter
```
- read the echoes of its soul

```powershell
docker logs core-counter
```
- see which vessels still wander

```
docker ps
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean

- When your journey ends::
```
docker stop core-counter
docker rm core-counter
docker rmi colorized-counter-image
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🌷 Choices Of Destiny
<p align=left>Congrats! You have endured the trial.<br>
Your soul, once that of a mere Pawn, now glimmers with the faint light of a Knight.
</p>

### 🏠 Your journey walks you to a lonely workstation. Fragments of two ancient scrolls await in front of you.
#### 📜 Scroll I - The First Docker Challenges
#### If you wish to bind a mighty SQL Server within a Docker vessel:
  - [→ Turn to Challenge I [1]](https://github.com/BaiGanio/docker-k8s/wiki/SQL-Server) (fragment 1/3)
#### 📜 Scroll II - Easy Or Not?
#### If you seek to containerize a .NET Core Web App:
  - [→ Turn to Challenge I [2]]()  (fragment 1/3)

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

<p align="center">[10]</p>