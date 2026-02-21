[[Home|Home]]
<h1 align="center"> 🚀 Challenge I [4] - BOSS FIGHT</h1>
<p align="center">THE SKIES ARE TREMBLING, UNKINDLED...</b></p>

---

## 📘 Highlights
### 🏗️ Project structure
```text
📂 unkindled/  <---=  You are here 
└──📂 warm-up/
   └── 📂 C1Boss/
       ├── 📄 C1Boss.Docker.csproj
       ├── 🐳 Dockerfile
       ├── 📄 HelpMe.cs
       ├── 🪐 Planet.cs
       └── 📄 Program.cs 
```
> **❗A Warning to the Unkindled**  
> Completion of Challenge I [0] covers basic setup   
> Completion of Challenge II [1] covers the omen     
> Running SQL server with Planets data   

### I
```powershell
mkdir warm-up
cd warm-up
dotnet new console -n C1Boss.Docker -o C1Boss
cd C1Boss
```

### II
```powershell
dotnet add package Microsoft.Data.SqlClient
```

### III
1. Make sure you have `HelpMe.cs` missing lines
2. Make sure you have `Planet.cs`
3. Make sure you have `Dockerfile` adjusted with the project namings

### IV
```
docker create --name c1boss planetarium-image
docker start c1boss
```

### V
```powershell
docker stop c1boss
docker rm c1boss
docker rmi planetarium-image
```

---

<p align="center"><b>[14]</b></p>