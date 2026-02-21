[[Home|Home]]
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-The-First-Ember">The First Ember</a> ]
   · · ·
  [ <a href="#-dockerfile-explained">Dockerfile</a> ]
   · · ·
  [ <a href="#-awakening">Awakening</a> ] 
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
📂 unkindled/  <---=  You are here 
└── 📂 warm-up/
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
> Ensure your `.csproj` binds itself to `net8.0`.

---

## 🎇 The First Ember
#### I. Conjure a new console artifact & place yourself in it
```powershell
mkdir warm-up
cd warm-up
dotnet new console -n Console.Docker -o Console
cd Console
```
#### II. Inscribe the runes of power
1. Make sure the Artifact of The Ancients called [planets.json](https://raw.githubusercontent.com/BaiGanio/docker-k8s/master/tools/json/planets.json) is in your pocket
2. Create the model to bind the ancient artifact
 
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
    public string? ImgUrl { get; set; }
}
```

3. Replace `Program.cs` with:

```csharp
using System.Text.Json;

string json = File.ReadAllText("planets.json");
List<Planet>? planets = JsonSerializer.Deserialize<List<Planet>>(json);

Console.WriteLine(new string('-', 90));
// Column headers
Console.WriteLine(
    $"{ "ID",-4}  " +
    $"{ "Name",-10}  " +
    $"{ "Mass(E)",-8}  " +
    $"{ "Radius(km)",-12}  " +
    $"{ "Dist(AU)",-8}  " +
    $"{ "Rings",-6}  " +
    $"{ "Atmosphere",-30}"
    // $"{ "Discovered By",-20}  " +
    // $"{ "Year",-6}"
);

Console.WriteLine(new string('-', 90));

foreach (var p in planets)
{
    Console.WriteLine(
        $"{p.PlanetID,-4}  " +
        $"{p.Name,-10}  " +
        $"{p.MassEarths,-8:0.###}  " +
        $"{p.RadiusKm,-12:0.##}  " +
        $"{p.DistanceAU,-8:0.##}  " +
        $"{(p.HasRings.Value ? "Yes" : "No"),-6}  " +
        $"{p.Atmosphere,-30}"
        // $"{(p.DiscoveredBy ?? "Unknown"),-20}  " +
        // $"{(p.DiscoveryYear?.ToString() ?? "----"),-6}"
    );
}
Console.WriteLine(new string('-', 90));
```

4. Match in `.csproj` with:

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

#### III. Invoke the spell & see the omen
```powershell
dotnet run
```
```txt
------------------------------------------------------------------------------------------
ID    Name        Mass(E)   Radius(km)    Dist(AU)  Rings   Atmosphere                    
------------------------------------------------------------------------------------------
1     Mercury     0,055     2439,7        0,39      No      Oxygen, Sodium, Hydrogen      
2     Venus       0,815     6051,8        0,72      No      CO2, Nitrogen                 
3     Earth       1         6371          1         No      Nitrogen, Oxygen              
4     Mars        0,107     3389,5        1,52      No      CO2, Nitrogen, Argon          
5     Jupiter     317,8     69911         5,2       Yes     Hydrogen, Helium              
6     Saturn      95,16     58232         9,58      Yes     Hydrogen, Helium              
7     Uranus      14,54     25362         19,22     Yes     Hydrogen, Helium, Methane     
8     Neptune     17,15     24622         30,05     Yes     Hydrogen, Helium, Methane     
------------------------------------------------------------------------------------------
```
<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🐳 Dockerfile Explained
#### Create a file named `Dockerfile` inside the `Console` directory
```Dockerfile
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
#### 1️⃣ Stage 1 — The Build Environment
```Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build-env
WORKDIR /Console

COPY . ./
RUN dotnet restore
RUN dotnet publish -c Release -o out
```
- What’s happening here?
  - You start from the .NET SDK image — this image contains the compiler, build tools, NuGet, etc.
  - You copy your source code into the container.
  - `dotnet restore` downloads all NuGet packages.
  - `dotnet publish` compiles your app and outputs the final build into `/Console/out`.
- Why do this in a separate stage?
  - Because the SDK image is huge.
  - You only need it to build the app — not to run it.
  - Keep only the compiled output for clean, optimized images.

#### 2️⃣ Stage 2 — The Runtime Environment
```Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /Console
COPY --from=build-env /Console/out .
ENTRYPOINT ["dotnet", "Console.Docker.dll"]
```
- What’s happening here?
  - You switch to a lightweight ASP.NET runtime image.
  - This image does not include the SDK — only what’s needed to run the app.
  - You copy the compiled output from the first stage.
  - You set the entry point to run your app.
- Why is this good?
  - Because your final image becomes: smaller, faster to build, more secure, easier to deploy.
  - Multistage builds produce slimmer, cleaner, production‑ready images.

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

## 😴 Awakening
#### 1️⃣ Path 1 — Nameless vessel
```
docker build -t planetarium-image -f Dockerfile .
docker run -it --rm planetarium-image
```
> **💡 Tip**  
> `-it` allows stopping the running process with **Ctrl+C**.  
> `--rm` removes the container automatically afterward.   
> hence, no chance to name the vessel

#### 2️⃣ Path 2 — Forge a named container `planetarium`
```
docker create --name planetarium planetarium-image
docker start planetarium
```
#### 🎨 Vision appears
```txt
------------------------------------------------------------------------------------------
ID    Name        Mass(E)   Radius(km)    Dist(AU)  Rings   Atmosphere                    
------------------------------------------------------------------------------------------
1     Mercury     0,055     2439,7        0,39      No      Oxygen, Sodium, Hydrogen      
2     Venus       0,815     6051,8        0,72      No      CO2, Nitrogen                 
3     Earth       1         6371          1         No      Nitrogen, Oxygen              
4     Mars        0,107     3389,5        1,52      No      CO2, Nitrogen, Argon          
5     Jupiter     317,8     69911         5,2       Yes     Hydrogen, Helium              
6     Saturn      95,16     58232         9,58      Yes     Hydrogen, Helium              
7     Uranus      14,54     25362         19,22     Yes     Hydrogen, Helium, Methane     
8     Neptune     17,15     24622         30,05     Yes     Hydrogen, Helium, Methane     
------------------------------------------------------------------------------------------
```

<p align="right" style="font-size: 90%; opacity: 0.7;">
  [<a href="#top">Back to top ↑</a>]
</p>

---

## 🧹 Clean
> When your journey ends   
```
docker stop planetarium
docker rm planetarium
docker rmi planetarium-image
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