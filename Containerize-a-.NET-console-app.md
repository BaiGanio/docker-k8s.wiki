[[Home|Home]]

<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-The-First-Ember">The First Ember</a> ]
   · · ·
  [ <a href="#-dockerfile-explained">Dockerfile</a> ]
   · · ·
  [ <a href="#-awakening-the-vessel">Awakening The Vessel</a> ] 
   · · ·
  [ <a href="#-Clean">Cleansing the Ash</a> ] 
   · · ·
  [ <a href="#-choices-of-destiny">Choices Of Destiny</a> ] 
</p>

<h1 align="center"> 🚀 Challenge I [0] - Containerizing a .NET Console App</h1>
<p align="center">A chronicle describing how one may imprison a mortal console application inside a Docker container.<br>A ritual as old as the <b>First Flame 🔥</b>.</p>

---

## 📘 Highlights
### 🏗️ Project structure
```text
📂 warm-up/
└── 📂 Console/
    ├── 📄 Console.Docker.csproj
    ├── 🐳 Dockerfile
    ├── 🪐 Planet.cs
    ├── 📄 planets.json
    └── 📄 Program.cs 
```
### ⚡ You shall learn to:
- Create a .NET console app via CLI
- Forge multi-stage Docker image
- Summon container that prints the archaic knowledge of the celestial bodies
- Walk the path of build, run, and despair
- Cleanse the remnants of your failures
- ⏱️ Estimated suffering: **6.1 minutes** He-he ;/
> **❗A Warning to the Unkindled**  
> Console apps are currently **forsaken** by built‑in Docker support in .NET.  
> Thus, you must rely on the ancient rite of the **Dockerfile**.  
> The registry of Microsoft has not yet offered images for version 10.0.    
> Ensure your `.csproj` binds itself to `<TargetFramework>net8.0</TargetFramework>`.

---

## 🎇 The First Ember
#### I. Conjure a new console artifact

```powershell
dotnet new console -n Console.Docker -o Console
cd Console
```
#### II. Inscribe the runes of power

- make sure you use in the working directory an Artifact of The Ancients called [planets.json](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/dotnet/common/planets.json)
- create the model to bind the ancient artifact

```csharp
public class Planet
{
    public int PlanetID { get; set; }
    public string Name { get; set; }
    public double MassEarths { get; set; }
    public double RadiusKm { get; set; }
    public double DistanceAU { get; set; }
    public bool HasRings { get; set; }
    public string Atmosphere { get; set; }
    public string? DiscoveredBy { get; set; }
    public int? DiscoveryYear { get; set; }
}
```

- replace `Program.cs` with:

```csharp
using System.Text.Json;

string json = File.ReadAllText("planets.json");
List<Planet>? planets = JsonSerializer.Deserialize<List<Planet>>(json);

Entry(planets);

static void Entry(List<Planet>? planets)
{	
    Console.WriteLine("Choose your battle Unkindled:");
    Console.WriteLine("0. Print planets");

    Console.Write("\nEnter choice: ");
    var choice = Console.ReadLine();

    Console.WriteLine();

    switch (choice)
    {
        case "0":
            Print(planets); // <= Your fight Unkindled
            break;
        default:
            Console.WriteLine("Battle unavailable.");
            break;
    }
}

static void Print(List<Planet> planets)
{
    Console.WriteLine("ID   Name       Mass(E)   Distance(AU)");
    Console.WriteLine("---------------------------------------");

    foreach (var p in planets)
        Console.WriteLine($"{p.PlanetID}    {p.Name,-10} {p.MassEarths,-8} {p.DistanceAU}");
}
```

- match in `.csproj` with:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>

    <!-- code omitted for bravery -->

  </PropertyGroup>

 <ItemGroup>
    <None Update="planets.json">
      <CopyToOutputDirectory>Always</CopyToOutputDirectory>
    </None>
  </ItemGroup>

</Project>
```

#### 3. Invoke the spell with a parameter

```powershell
dotnet run -- 7
```

- expected omen
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/unkindled/master/files/images/cI1.png">
  <img width="320" src="https://raw.githubusercontent.com/BaiGanio/unkindled/master/files/images/cI1.png">
  </a>
</p>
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

## 📦 Awakening The Vessel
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