### Introduction
This demo aims to show you how quickly you can create and containerized .NET console application.  
- suitable for rapid development
- original article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows
- demo SDK and Runtime: `8.0-preview`
- time for completion: **3** mins

NOTE: **Console** applications doesn't benefit from the **built-in docker support**. Thus why, standart old-school **Dockerfile** is used.


---

### Check the System
- run `dotnet --info` command to determine which SDK you're using

---

### Create the App
Be wise and choose/create working directory for this walkthrough.

- in your favorite shell execute `dotnet new console -n DotNet.Docker -o App`
- switch to directory with `cd App` then `dotnet run`. This will outputs in the terminal `Hello World!`
- `code .` for **VS Code** or optionally use **Notepad++**
- replace within `Program.cs` file the following code that counts numbers every second:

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

- execute `dotnet run -- 7` to count to seven

---

### Dockerfile debunked
Create `Dockerfile` within the `App` directory and copy/paste the example from below:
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
- Execute `docker build -t counter-image -f Dockerfile .`
- Single run with parameters: `docker run -it --rm counter-image 7`

NOTE: With `docker run -it`, the `Ctrl+C` command will stop the **process** that is running in the container, which in turn, stops the container. Since the `--rm` parameter was provided, the container is automatically deleted when the process is stopped.

---

### The Container
Now that we have an image that contains the console app, we can create a newly container. To create a container called `core-counter` based on the `counter-image` image execute:
- `docker create --name core-counter counter-image` 
- `docker start core-counter`
- `docker ps` to see the containers that are running

---

### Clean resources

- stop and remove the container - `docker stop core-counter` then `docker rm core-counter`
- remove the image - `docker rmi counter-image`

---