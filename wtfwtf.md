# 🕯️ *Challenge I [0] — The Container of Ash*  
*A tale of a lone Unkindled who seeks to bind a humble .NET Console App within a vessel of iron and flame.*

<p align="center">A chronicle describing how one may imprison a mortal console application inside a Docker container — a ritual as old as the First Flame.</p>

<p align="center">
  [ <a href="#-quick-setup">The First Steps</a> ]
   · · ·
  [ <a href="#-dockerfile-explained">The Docker Grimoire</a> ]
   · · ·
  [ <a href="#-working-with-the-container">Awakening the Vessel</a> ] 
   · · ·
  [ <a href="#-clean-up-resources">Cleansing the Ash</a> ] 
   · · ·
  [ <a href="#-choices-of-destiny">Paths Yet Untaken</a> ] 
</p>

---

## 📘 *Highlights of the Pilgrimage*
### 🏗️ *The Shrine Layout*
```text
📂 warm-up/
└── 📂 Console/
    ├── 🐳 Dockerfile
    ├── 📄 Console.Docker.csproj
    └── 📄 Program.cs 
```

### ⚡ *You Shall Learn To:*
- Conjure a .NET console incantation  
- Forge a multi‑stage Docker image in the Kiln of Build  
- Summon a container that chants a chromatic counter  
- Walk the path of build, run, and despair  
- Cleanse the remnants of your failures  
- ⏱️ Estimated suffering: **3 minutes**

> **❗ A Warning to the Unkindled**  
> Console apps are forsaken by built‑in Docker blessings.  
> Thus, you must rely on the ancient rite of the **Dockerfile**.  
> The registry of Microsoft has not yet offered images for version 10.0.  
> Ensure your `.csproj` binds itself to `<TargetFramework>net8.0</TargetFramework>`.

---

## 🎇 *Quick Setup — The First Ember*
#### 1. Conjure a new console artifact

```powershell
dotnet new console -n Console.Docker -o Console
cd Console
dotnet run
```

#### 2. Inscribe the runes of power  
Replace `Program.cs` with:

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

Replace `.csproj` with:

```xml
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

Expected omen:

```
Counter: 1 -> DarkYellow
Counter: 2 -> Green
Counter: 3 -> Cyan
```

---

## 🐳 *The Dockerfile — A Grimoire of Binding*
Place a `Dockerfile` within the `Console` sanctum:

```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build-env
WORKDIR /Console

COPY . ./
RUN dotnet restore
RUN dotnet publish -c Release -o out

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /Console
COPY --from=build-env /Console/out .
ENTRYPOINT ["dotnet", "Console.Docker.dll"]
```

### Why multi‑stage rituals?
- The final vessel is lighter, like a hollowed husk  
- Rebuilds are swifter  
- The separation of build and runtime is clean, like a blade through bone  

### Summon the image & awaken the container

```
docker build -t colorized-counter-image -f Dockerfile .
docker run -it --rm colorized-counter-image 7
```

A vision appears:

```
Counter: 1 -> Blue
Counter: 2 -> Red
Counter: 3 -> Magenta
```

---

## 📦 *Working With the Vessel*
#### Forge a named container:

```
docker create --name core-counter colorized-counter-image
docker start core-counter
```

#### Read the echoes of its soul

```powershell
docker logs core-counter
```

#### See which vessels still wander

```
docker ps
```

---

## 🧹 *Cleansing the Ash*
When your journey ends:

```
docker stop core-counter
docker rm core-counter
docker rmi colorized-counter-image
```

---

## 🌷 *Choices of Destiny*
You have endured the trial.  
Your soul, once that of a mere Pawn, now glimmers with the faint light of a Knight.

### 🏠 At a lonely workstation, two ancient scrolls await.
Choose your fate.

### 📜 *Scroll I — The SQL Server Forge (1/3)*
If you wish to bind a mighty SQL Server within a Docker vessel:  
→ Turn to Page [11]

### 📜 *Scroll II — The Web App Pilgrimage (1/3)*
If you seek to containerize a .NET Core Web App:  
→ Turn to Page [20]

<p align="center">[10]</p>
