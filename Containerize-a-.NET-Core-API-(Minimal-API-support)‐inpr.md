[[Home|Home]]

<h1 align="center"> 🚀 Challenge II [1] - Containerize and run .NET API, seed the database & apply migrations</h1>
<p align="center">This demo aims to show you how quickly you can create and containerize .NET 8 Core API with `built in` Docker support. </p>
<a id="top"></a>
<!-- HEADER --> 
<p align="center">
  [ <a href="#-quick-setup">Quick Setup</a> ]
   · · ·
  [ <a href="#-dockerfile">Build Image & Run Container</a> ]
   · · ·
  [ <a href="#-clean">Clean</a> ] 
   · · ·
  [ <a href="#-choices-of-destiny">Choices Of Destiny</a> ] 
</p>

## 📘 Highlights
### 🏗️ Project structure
```text
📂 2easy/  <---=  You are here 
└── 📂 PlanetariumApi/
    └── 🐳 Dockerfile
```
### ⚡ You will:
- 📦 Create SQL Server
- 📄 Configure Dockerfile
- :scroll: Acknowledge the two quick ways to spin SQL Server container
- 🧹 Know how to clean your mess
- ⏱️ Estimated time for completion: **4 minutes**
---

### Create **Core Api** project

- Be wise and choose/create working directory for this walkthrough
- in your favorite shell execute `dotnet new api -n CoreApi.Docker -o Api`
- switch to directory with `cd Api` then `dotnet run`. This will outputs in the terminal: 

```powershell
Building...
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5294
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

### Include packages

- In `.csproj` file include Swagger and in memory database support

```

<Project>
  <PropertyGroup>
    ...
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="8.0.0-preview.5.23302.2" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" /> 
    <PackageReference Include="Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore" Version="7.0.9" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="7.0.9" />
  </ItemGroup>
</Project>

```

### Configure services
- In `Program.cs` replace all with
```csharp
using CoreApi.Docker;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateSlimBuilder(args);

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext<DbCtx>(opt => opt.UseInMemoryDatabase("TodoListDb"));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();

var app = builder.Build();

app.UseSwagger();
app.UseSwaggerUI();   

# This extension method allow us to extract core logic. Keeping the workspace clean.
app.UseMinimalApi();

app.Run();
```

- In `Properties -> launchSettings.json`. Under `http` profile update `launchUrl` to have value `swagger`

### Update **Todo.cs** 
- Replace `Id` with  `public Guid Id { get; set; } = Guid.NewGuid();`
- Remove it from the `yeld return` as well

### Add **StartUp.cs** file

- Your namespace might differ from the one in the example below

```csharp
using Microsoft.EntityFrameworkCore;
namespace CoreApi.Docker
{
     /// <summary>
    /// Database context
    /// </summary>
    public class DbCtx : DbContext
    {
        public DbCtx(DbContextOptions<DbCtx> options) : base(options) { }

        public DbSet<Todo> TodoList => Set<Todo>();
    }
    
    public static class StartUp
    {
        /// <summary>
        /// Minimal API example with basic CRUD configuration
        /// </summary>
         public static void UseMinimalApi(this WebApplication app)
         {
            var sampleTodos = TodoGenerator.GenerateTodos().ToArray();
            app.MapGet("/", () => sampleTodos);

            var todosApi = app.MapGroup("/todos");

            todosApi.MapGet("/", async (DbCtx db) => Results.Ok(await db.TodoList.ToListAsync()));

            todosApi.MapGet("/{id}", (DbCtx db, Guid id) =>
                db.TodoList.FirstOrDefault(a => a.Id == id) is { } todo
                    ? Results.Ok(todo)
                    : Results.NotFound());

            todosApi.MapPost("/", async (Todo todo, DbCtx db) =>
            {
                db.TodoList.Add(todo);
                await db.SaveChangesAsync();

                return Results.Created($"/{todo.Id}", todo);
            });
            
            todosApi.MapGet("/complete", async (DbCtx db) =>
                await db.TodoList.Where(t => t.IsComplete).ToListAsync());
           

            todosApi.MapPut("/{id}", async (Guid id, Todo inputTodo, DbCtx db) =>
            {
                var todo = await db.TodoList.FindAsync(id);

                if (todo is null) return Results.NotFound();

                todo.Title = inputTodo.Title;
                todo.IsComplete = inputTodo.IsComplete;

                await db.SaveChangesAsync();

                return Results.NoContent();
            });

            todosApi.MapDelete("/{id}", async (Guid id, DbCtx db) =>
            {
                if (await db.TodoList.FindAsync(id) is Todo todo)
                {
                    db.TodoList.Remove(todo);
                    await db.SaveChangesAsync();
                    return Results.Ok(todo);
                }

                return Results.NotFound();
            });
            
        }
    }
}
```

### Add **Built in** container support
- In `.csproj` file in `<PropertyGroup>` section add the following:
```csharp
<Project>
  <PropertyGroup>
    ...
    <ContainerBaseImage>mcr.microsoft.com/dotnet/aspnet:8.0-preview</ContainerBaseImage>
    <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
    <ContainerImageName>coreapidocker</ContainerImageName>
    <PublishProfile>DefaultContainer</PublishProfile>
    <ContainerImageTags>1.1.0;latest</ContainerImageTags>  
    ...
  </PropertyGroup>
</Project>
```