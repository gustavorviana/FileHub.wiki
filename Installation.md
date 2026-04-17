# Installation

FileHub is not published to NuGet yet. Use it as a source / project reference for now.

## Projects in the repository

| Project | What it contains |
|---|---|
| `src/FileHub/FileHub.csproj` | Core abstractions + `Local` and `Memory` drivers. Always required. |
| `src/FileHub.DependencyInjection/FileHub.DependencyInjection.csproj` | `IServiceCollection` registration helpers. |
| `src/FileHub.OracleObjectStorage/FileHub.OracleObjectStorage.csproj` | Driver for Oracle Cloud Infrastructure (OCI) Object Storage. |

## Option 1 — Clone and reference by `ProjectReference`

Clone the repo alongside your own solution:

```
/your-workspace
  /FileHub            <- this repo
  /YourApp            <- your solution
```

Then reference the project(s) you need from your `.csproj`:

```xml
<ItemGroup>
  <ProjectReference Include="..\FileHub\src\FileHub\FileHub.csproj" />

  <!-- Optional -->
  <ProjectReference Include="..\FileHub\src\FileHub.DependencyInjection\FileHub.DependencyInjection.csproj" />
  <ProjectReference Include="..\FileHub\src\FileHub.OracleObjectStorage\FileHub.OracleObjectStorage.csproj" />
</ItemGroup>
```

Restore / build as usual:

```bash
dotnet build
```

## Option 2 — Add to the same solution

If your app lives in the same repo / solution as FileHub, add the projects directly:

```bash
dotnet sln add src/FileHub/FileHub.csproj
dotnet sln add src/FileHub.DependencyInjection/FileHub.DependencyInjection.csproj
dotnet sln add src/FileHub.OracleObjectStorage/FileHub.OracleObjectStorage.csproj
```

Then from your app project:

```bash
dotnet add reference ../FileHub/src/FileHub/FileHub.csproj
```

## Option 3 — Build local NuGet packages

If you prefer NuGet packages in your internal feed, pack from source:

```bash
dotnet pack src/FileHub/FileHub.csproj -c Release -o ./artifacts
dotnet pack src/FileHub.DependencyInjection/FileHub.DependencyInjection.csproj -c Release -o ./artifacts
dotnet pack src/FileHub.OracleObjectStorage/FileHub.OracleObjectStorage.csproj -c Release -o ./artifacts
```

Point a local feed at `./artifacts` (or push to an internal server) and consume them like any other package.

## What the core gives you

Referencing just `FileHub.csproj` is enough for most apps:

- `IFileHub` abstraction and base classes (`FileSystemEntry`, `FileEntry`, `FileDirectory`)
- `LocalFileHub` — disk-backed implementation
- `MemoryFileHub` — in-memory implementation (great for unit tests)
- `AsReadOnly()` wrapper
- `IUrlAccessible` optional interface for URL-producing drivers
- `FileHubException`

The core has **no runtime dependencies beyond the BCL** — no logger, no config library. Optional integrations live in their own projects so you opt in only where you need them.

## Target frameworks

| TFM | Behavior |
|---|---|
| `netstandard2.0` | Broad compatibility. `GetFilesAsync` / `GetDirectoriesAsync` return `Task<IEnumerable<T>>`. |
| `net8.0` | Native `IAsyncEnumerable<T>` for streaming listing. Symlink-escape detection in the Local driver uses `FileSystemInfo.ResolveLinkTarget`. |

Both target frameworks expose the exact same public API surface; only the async enumeration shape differs.

## Smoke test

```csharp
using FileHub;
using FileHub.Memory;

var hub = new MemoryFileHub();
var file = hub.Root.CreateFile("sample.txt");
file.SetText("no disk, no leaks");

Console.WriteLine(file.ReadAllText());
```

If this builds and prints the text, you're set.
