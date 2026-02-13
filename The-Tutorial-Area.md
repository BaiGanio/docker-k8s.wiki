[[Home|Home]]

<h1 align="center"> A tale of a lone Unkindled<br> who seeks to bind a humble .NET Console App within a vessel of iron and flame.</h1>
<p align="center">***</p>
<h3 align="center"><b>In the fading age of code,</b><br> even the humblest console app is vulnerable to chaos — broken dependencies, corrupted environments, and machines that forget their purpose.<br>
To bind such an app within a Docker container is to grant it form and stability.<br> A vessel untouched by the decay of the outside world.<br> Inside this iron shell, the app runs the same in every realm, immune to the whims of hosts and hardware.<br>
It becomes portable, reproducible, and ready to be summoned anywhere the flame of Docker still burns.
</h3>
<h4 align="center">
<b>And in this binding, the Unkindled Developer finds peace.<br> For what is containerization, if not a shield against the entropy of the digital abyss?<b>
</h4>
<p align="center">***</p>

## NET Mini‑Game (with subtle Pluto detection)
```csharp
using System.Text.Json;

var json = File.ReadAllText("planets.json");
var planets = JsonSerializer.Deserialize<List<Planet>>(json)!;

// Subtle Pluto detection: the farthest known planet should be ~39 AU.
// If the farthest is < 35 AU, the Solar Ledger is incomplete.
bool ledgerIncomplete = planets.Max(p => p.DistanceAU) < 35;

Console.WriteLine("Choose your calculation:");
Console.WriteLine("1. Total Solar System Diameter");
Console.WriteLine("2. Total Atmosphere Components");
Console.WriteLine("3. Average Planet Mass");
Console.WriteLine("4. Count Ringed Planets");

Console.Write("\nEnter choice: ");
var choice = Console.ReadLine();

Console.WriteLine();

switch (choice)
{
    case "1":
        CalculateDiameter(planets, ledgerIncomplete);
        break;
    case "2":
        CalculateAtmosphere(planets, ledgerIncomplete);
        break;
    case "3":
        CalculateAverageMass(planets, ledgerIncomplete);
        break;
    case "4":
        CountRings(planets, ledgerIncomplete);
        break;
    default:
        Console.WriteLine("The cosmos does not understand your choice.");
        break;
}

static void CalculateDiameter(List<Planet> planets, bool incomplete)
{
    var farthest = planets.Max(p => p.DistanceAU);
    var diameter = farthest * 2;

    Console.WriteLine($"Solar System Diameter (AU): {diameter}");
    if (incomplete) MissingPlanetWarning();
}

static void CalculateAtmosphere(List<Planet> planets, bool incomplete)
{
    int totalGases = planets
        .Select(p => p.Atmosphere.Split(',').Length)
        .Sum();

    Console.WriteLine($"Total atmospheric components: {totalGases}");
    if (incomplete) MissingPlanetWarning();
}

static void CalculateAverageMass(List<Planet> planets, bool incomplete)
{
    double avg = planets.Average(p => p.MassEarths);
    Console.WriteLine($"Average planet mass (Earths): {avg}");
    if (incomplete) MissingPlanetWarning();
}

static void CountRings(List<Planet> planets, bool incomplete)
{
    int count = planets.Count(p => p.HasRings);
    Console.WriteLine($"Ringed planets: {count}");
    if (incomplete) MissingPlanetWarning();
}

static void MissingPlanetWarning()
{
    Console.ForegroundColor = ConsoleColor.DarkRed;
    Console.WriteLine("\n⚠️  Omen of the Lost World");
    Console.WriteLine("The farthest planet lies too close to the Sun.");
    Console.WriteLine("A celestial body described in ancient scrolls is missing.");
    Console.WriteLine("The Solar Ledger is incomplete… the cosmos trembles.");
    Console.ResetColor();
}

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

<p align="center"><b>Page [4]</b></p>