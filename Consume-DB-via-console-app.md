[[Home|Home]]
<h1 align="center"> 🚀 Challenge I [3] - Consume DB via .NET Console App</h1>
<p align="center">...</b>.</p>

---

## 📘 Highlights
### 🏗️ Project structure
```text
📂 warm-up/  <---=  You are here 
└── 📂 ConsoleDb/
    ├── 📄 ConsoleDb.Docker.csproj
    ├── 🐳 Dockerfile
    └── 📄 Program.cs 
```
### ⚡ You shall learn to:
- Create a .NET console app via CLI
- Forge container that store the archaic knowledge of the celestial bodies
- Forge container that consume the archaic knowledge of the celestial bodies & prints them
- Keep cleaning ;/
- ⏱️ Estimated suffering: **7 minutes**
> **❗A Warning to the Unkindled**  
> Ensure `Challenge I [0]` is completed.   
> Ensure SQL server from `Challenge I [2]` is running.   
> Steps are not taken back here! 

---

## 🎇 The First Ember
#### I. The artifact of consumption
```powershell
dotnet new console -n ConsoleDb.Docker -o ConsoleDb
cd ConsoleDb
dotnet add package Microsoft.Data.SqlClient
```
#### II. Inscribe the runes of power
1. Replace `Program.cs` 
```csharp
using Microsoft.Data.SqlClient;

class Program
{
    static async Task Main()
    {
        var connectionString =
            "Server=localhost,1433;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True;";

        using var connection = new SqlConnection(connectionString);

        try
        {
            await connection.OpenAsync();
            Console.WriteLine("Connected to SQL Server in Docker!");

            using var cmd = new SqlCommand("SELECT @@VERSION", connection);
            var version = await cmd.ExecuteScalarAsync();
            Console.WriteLine(version);
        }
        catch (Exception ex)
        {
            Console.WriteLine("Error: " + ex.Message);
        }
    }
}
```

---

<p align="center"><b>[13]</b></p>