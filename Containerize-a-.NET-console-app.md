[[Home|Home]]

### Introduction
This demo aims to show you how quickly you can create and containerized .NET console application.  
- suitable for rapid development
- original article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows
- demo SDK and Runtime: `8.0-preview`
- time for completion: `3 mins`

NOTE: For now, `console` applications doesn't benefit from the `built-in docker support`. Thus why, standart old-school `Dockerfile` is used.


---

### Check the System
- To determine which SDK you're using, simply run: 
```powershell
dotnet --info
``` 

---

### Create the App
Be wise and choose/create working directory for this walkthrough.

- In your favorite shell execute: 
```powershell 
dotnet new console -n DotNet.Docker -o App
```
- To outputs in the terminal `Hello World!` switch to directory and run the application:
```
cd App
dotnet run
```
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

- To count to seven:
```
dotnet run -- 7
```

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
- Build the image by executing:
```
docker build -t colorized-counter-image -f Dockerfile .
```
- Single run with parameters: 
```
docker run -it --rm colorized-counter-image 7
```

NOTE: With `docker run -it`, the `Ctrl+C` command will stop the **process** that is running in the container, which in turn, stops the container. Since the `--rm` parameter was provided, the container is automatically deleted when the process is stopped.

---

### The Container
Now that we have an image that contains the console app, we can create a newly container. To create a container called `core-counter` based on the `colorized-counter-image` execute:

```
docker create --name core-counter colorized-counter-image
``` 
```
docker start core-counter
```
- To see the containers that are running:
```
docker ps
```

---

### Clean resources

- Stop and remove the container:
```
docker stop core-counter
docker rm core-counter
```
- Remove the image:
```
docker rmi colorized-counter-image
```

---