### Introduction
This demo aims to show you how quickly you can create and containerized .NET Core API and benefit from **GraphQl** implementation
- suitable for rapid development
- demo SDK and Runtime: `8.0-preview`
- time for completion: `15` mins
- code: [coreapi](https://dev.azure.com/teamkepler/docker-k8s/_git/docker-k8s?path=/tutorials/coreapi&version=GBmaster)

---

### Create **Core API** project
- In your favorite shell execute:
```
dotnet new webapiaot -n GraphQL.Docker -o Api
```
- Switch to directory with `cd Api` and open in **VS Code** with `code .`

---

### Include packages
- In `.csproj` add the following packages:

```
<Project>
  <PropertyGroup>
    ...
    // code ommited for bravery
    ...
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="HotChocolate.AspNetCore" Version="13.5.1" />
    <PackageReference Include="HotChocolate.Data" Version="13.5.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="7.0.10" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="7.0.4" />
    <PackageReference Include="Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore" Version="7.0.10" />
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>
</Project>
```

NOTE: Versions may varay!

---

### Configure services
- In `Program.cs` replace all with

```csharp
using GraphQL.Docker;
using Microsoft.EntityFrameworkCore;
using System.Text.Json.Serialization;

var builder = WebApplication.CreateSlimBuilder(args);

builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonSerializerContext.Default);
});

/* -- custom lines -- */
builder.Services.AddDbContext<DbCtx> (o => o.UseInMemoryDatabase("GraphQLDemo"));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();

//GraphQL Config
builder.Services
    .AddGraphQLServer()
    .AddQueryType<Queries>()
    .AddMutationType<Mutations>()
    .AddFiltering();
/* -- end of custom lines -- */

var app = builder.Build();

/* -- custom lines -- */
app.InitializeDb();
//GraphQL
app.MapGraphQL();
/* -- end of custom lines -- */

app.Run();

[JsonSerializable(typeof(Country[]))]
[JsonSerializable(typeof(Continent[]))]
[JsonSerializable(typeof(Currency[]))]
[JsonSerializable(typeof(Monastery[]))]
internal partial class AppJsonSerializerContext : JsonSerializerContext { }
```

NOTE: In `Properties -> launchSettings.json`. Under `http` profile update `launchUrl` to have value `graphql`. Your `applicationUrl` **port**value might vary:
```json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "graphql",
      "applicationUrl": "http://localhost:5076",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```
---

### Create **Geography.cs** and copy the code nelow: 
```csharp
namespace GraphQL.Docker;

public class Continent
{
    public string ContinentCode { get; set; }
    public string ContinentName { get; set; }
    public ICollection<Country> Countries { get; set; } = new HashSet<Country>();
}

public class Country
{
    public string CountryCode { get; set; }
    public string IsoCode { get; set; }
    public string CountryName { get; set; }
    public int Population { get; set; }
    public int AreaInSqKm { get; set; }
    public string Capital { get; set; }

    public string ContinentCode { get; set; }
    public Continent Continent { get; set; }
    public string? CurrencyCode { get; set; }
    public Currency? Currency { get; set; }
    public ICollection<Monastery> Monasteries { get; set; } = new HashSet<Monastery>();
    public ICollection<CountriesRiver> CountriesRivers { get; set; } = new HashSet<CountriesRiver>();
}
public class Currency
{
    public string CurrencyCode { get; set; }
    public string Description { get; set; }
    public ICollection<Country> Countries { get; set; } = new HashSet<Country>();
}

public class Monastery
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string CountryCode { get; set; }
    public Country Country { get; set; }
}

public class River
{
    public int Id { get; set; }
    public string RiverName { get; set; }
    public int Length { get; set; }
    public int? DrainageArea { get; set; }
    public int? AverageDischarge { get; set; }
    public string Outflow { get; set; }

    public ICollection<CountriesRiver> CountriesRivers { get; set; }
        = new HashSet<CountriesRiver>();
}

public class CountriesRiver
{
    public int RiverId { get; set; }
    public string CountryCode { get; set; }

    public Country Country { get; set; }
    public River River { get; set; }
}
```

---

### Add **StartUp.cs** file
- Your namespace might differ from the one in the example below

```csharp
using Microsoft.EntityFrameworkCore;
using Newtonsoft.Json;

namespace GraphQL.Docker;

public class DbCtx : DbContext
{
    public DbCtx(DbContextOptions<DbCtx> options) : base(options) { }
    public DbSet<Country> Countries { get; set; }
    public DbSet<Continent> Continents { get; set; }
    public DbSet<Currency> Currencies { get; set; }
    public DbSet<Monastery> Monasteries { get; set; }
    public DbSet<CountriesRiver> CountriesRivers { get; set; }
    public DbSet<River> Rivers { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Continent>(entity =>
        {
            entity.HasKey(c => c.ContinentCode);
            entity.HasMany(c => c.Countries).WithOne(c => c.Continent);
        });
        modelBuilder.Entity<Country>(entity =>
        {
            entity.HasKey(c => c.CountryCode);
            entity.HasOne(c => c.Continent).WithMany(c => c.Countries).HasForeignKey(c => c.ContinentCode);
            entity.HasOne(c => c.Currency).WithMany(c => c.Countries).HasForeignKey(c => c.CurrencyCode).IsRequired(false);
            entity.HasMany(c => c.Monasteries).WithOne(c => c.Country);
            entity.HasMany(c => c.CountriesRivers).WithOne(c => c.Country).HasForeignKey(c => c.CountryCode).IsRequired(false); ;
        });
        modelBuilder.Entity<Currency>(entity =>
        {
            entity.HasKey(c => c.CurrencyCode);
            entity.HasMany(c => c.Countries).WithOne(c => c.Currency);
        });
        modelBuilder.Entity<Monastery>(entity =>
        {
            entity.HasKey(m => m.Id);
            entity.HasOne(m => m.Country).WithMany(c => c.Monasteries).HasForeignKey(c => c.CountryCode).IsRequired(false);
        });
        modelBuilder.Entity<River>(entity =>
        {
            entity.HasKey(r => r.Id);
            entity.HasMany(r => r.CountriesRivers).WithOne(c => c.River).HasForeignKey(r => r.RiverId).IsRequired(false);
        });
        modelBuilder.Entity<CountriesRiver>(entity =>
        {
            entity.HasKey(x => new { x.RiverId, x.CountryCode });
            entity.HasOne(r => r.Country).WithMany(c => c.CountriesRivers).HasForeignKey(r => r.CountryCode).IsRequired(false);
            entity.HasOne(r => r.River).WithMany(c => c.CountriesRivers).HasForeignKey(r => r.RiverId).IsRequired(false);
        });
        base.OnModelCreating(modelBuilder);
    }
}

public static class StartUp
{
    public static void InitializeDb(this WebApplication app)
    {
        string json = "";

        json = File.ReadAllText($"{AppDomain.CurrentDomain.BaseDirectory}\\files\\countries.json");
        List<Country> countries = JsonConvert.DeserializeObject<List<Country>>(json);
        json = File.ReadAllText($"{AppDomain.CurrentDomain.BaseDirectory}\\files\\continents.json");
        List<Continent> continents = JsonConvert.DeserializeObject<List<Continent>>(json);
        json = File.ReadAllText($"{AppDomain.CurrentDomain.BaseDirectory}\\files\\currencies.json");
        List<Currency> currenciesList = JsonConvert.DeserializeObject<List<Currency>>(json);
        json = File.ReadAllText($"{AppDomain.CurrentDomain.BaseDirectory}\\files\\monasteries.json");
        List<Monastery> monasteriesList = JsonConvert.DeserializeObject<List<Monastery>>(json);
        json = File.ReadAllText($"{AppDomain.CurrentDomain.BaseDirectory}\\files\\rivers.json");
        List<River> riversList = JsonConvert.DeserializeObject<List<River>>(json);
        json = File.ReadAllText($"{AppDomain.CurrentDomain.BaseDirectory}\\files\\countries-rivers.json");
        List<CountriesRiver> countriesRiversList = JsonConvert.DeserializeObject<List<CountriesRiver>>(json);
        // Seed the DB
        using (var scope = app.Services.CreateScope())
        {
            var serviceProvider = scope.ServiceProvider;
            using var context = new DbCtx(serviceProvider.GetRequiredService<DbContextOptions<DbCtx>>());
            if (context.Countries.Any()) return;

            context.Rivers.AddRange(riversList);
            context.CountriesRivers.AddRange(countriesRiversList);
            foreach (var currency in currenciesList)
            {
                var list = countries.Where(c => c.CurrencyCode == currency.CurrencyCode);
                if (list.Any())
                {
                    currency.Countries.ToList().AddRange(list);
                }
                context.Currencies.Add(currency);
            }

            foreach (var continent in continents)
            {
                foreach (var country in countries)
                {
                    foreach (var l in countriesRiversList)
                    {
                        if (country.CountryCode == l.CountryCode)
                        {
                            country.CountriesRivers.Add(l);
                        }
                        else
                        {
                            country.CountriesRivers = new List<CountriesRiver>();
                        }
                    }
                    if (country.ContinentCode == continent.ContinentCode)
                    {
                        continent.Countries.Add(country);
                        country.Continent = continent;
                    }
                    var monasteries = monasteriesList.Where(m => m.CountryCode == country.CountryCode);
                    if (monasteries.Any())
                    {
                        country.Monasteries = monasteries.ToList();
                    }
                    context.Countries.Add(country);
                }
                context.Continents.Add(continent);
            }
            context.Rivers.AddRange(riversList);
            context.CountriesRivers.AddRange(countriesRiversList);
            foreach (var monastery in monasteriesList)
            {
                var country = countries.SingleOrDefault(c => c.CountryCode == monastery.CountryCode);
                if (country != null)
                {
                    monastery.Country = country;
                }
                context.Monasteries.Add(monastery);
            }
            context.SaveChanges();
        }
    }
}
```

---

### Knowladge check

If you get yourself so far, then it's time to test what's been done so far.
-  Execute `dotnet run`, navigate to **graphql** page and play some with the endpoints.

NOTE: Thus how can be verified that the application is working before containerized it.

---

### The 'old way' of building a Docker image
Previously, withouth Dockerfile, we had to execute something like the command below:
- `dotnet publish --os linux --arch x64 -p:PublishProfile=DefaultContainer -p:ContainerImageName=coreapi-graphql-image`

---

### **Built in** container support
- In `.csproj` file in the corresponding section add the following:
```csharp
<Project>
  <PropertyGroup>
    ...
    // code immited for bravery
    ...
    <ContainerBaseImage>mcr.microsoft.com/dotnet/aspnet:8.0-preview</ContainerBaseImage>
    <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
    <ContainerImageName>coreapi-graphql-image</ContainerImageName>
    <PublishProfile>DefaultContainer</PublishProfile>
    ...
    // code immited for bravery
    ...
  </PropertyGroup>
  <ItemGroup>
    <ContainerEnvironmentVariable Include="ASPNETCORE_URLS" Value="http://*57238" />
    <ContainerPort Include="80" Type="tcp" />
  </ItemGroup>
  ...
  // code immited for bravery
  ...
</Project>
```

- Build Docker image the old way - `dotnet publish`
- Run interactively - `docker run -it -p 57238:80 --rm coreapi-graphql-image`

---

### The Container 
- `docker create --name coreapi-graphql-container coreapi-graphql-image`
- `docker start  coreapi-graphql-container`

---

### Clean resources 
- Stop and remove the container:
```
docker stop coreapi-graphql-container
docker rm coreapi-grqphql-container
```
- Remove the image:
```
docker rmi coreapi-graphql-image
```

---

### Complete **.csproj**

```csproj
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <ServerGarbageCollection>false</ServerGarbageCollection>
    <InvariantGlobalization>true</InvariantGlobalization>

    <ContainerBaseImage>mcr.microsoft.com/dotnet/aspnet:8.0-preview</ContainerBaseImage>
    <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
    <ContainerImageName>coreapi-graphql-image</ContainerImageName>
    <PublishProfile>DefaultContainer</PublishProfile>
    <!-- <ContainerImageTags>1.0.0</ContainerImageTags>   -->
  </PropertyGroup>
  <ItemGroup>
    <ContainerEnvironmentVariable Include="ASPNETCORE_URLS" Value="http://*57238" />
    <ContainerPort Include="80" Type="tcp" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="HotChocolate.AspNetCore" Version="13.5.1" />
    <PackageReference Include="HotChocolate.Data" Version="13.5.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="7.0.10" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="7.0.4" />
    <PackageReference Include="Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore" Version="7.0.10" />
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>

</Project>
```

NOTE: Package versions might need updates.

---