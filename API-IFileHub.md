# API: IFileHub

Entry point for every driver. One property: `Root`.

```csharp
namespace FileHub;

public interface IFileHub
{
    FileDirectory Root { get; }
}
```

## Purpose

`IFileHub` is intentionally minimal — it exists so that code downstream can depend on the abstraction instead of a concrete driver class:

```csharp
public class ReportService(IFileHub hub)
{
    public void Save(string name, string body)
    {
        var file = hub.Root.CreateFile(name);
        file.SetText(body);
    }
}
```

The whole API surface lives on `FileDirectory` and `FileEntry`, reachable from `Root`.

## Marker interfaces

Each driver ships an empty interface that inherits `IFileHub`:

| Marker | Assembly |
|---|---|
| `ILocalFileHub` | `FileHub` |
| `IMemoryFileHub` | `FileHub` |
| `IOracleObjectStorageFileHub` | `FileHub.OracleObjectStorage` |

Use them when a consumer must bind to a specific backend:

```csharp
public class LocalReportPublisher(ILocalFileHub hub) { ... }
```

Use `IFileHub` directly when the consumer is backend-agnostic.

## Creating a hub

```csharp
// Local
IFileHub hub = new LocalFileHub(@"C:\data");

// Memory
IFileHub hub = new MemoryFileHub();

// Oracle Cloud (requires FileHub.OracleObjectStorage package)
IFileHub hub = OracleObjectStorageFileHub.FromConfigFile("my-bucket");
```

## Selecting at runtime

```csharp
IFileHub hub = env.IsDevelopment()
    ? new LocalFileHub(@"C:\temp\dev-data")
    : OracleObjectStorageFileHub.FromConfigFile("prod-bucket");

// Every downstream call works the same regardless of which driver is active.
var log = hub.Root.CreateFile("startup.log");
log.SetText("hub ready");
```

## DI registration

```csharp
services.AddFileHub<ILocalFileHub>(sp => new LocalFileHub(@"C:\data"));
// registers ILocalFileHub and IFileHub (both resolving to the same instance)
```

See [Dependency Injection](Dependency-Injection).

## Implementing your own

Any class that produces a `FileDirectory` can implement `IFileHub`. The only rule: the `Root.RootPath` you give to the base `FileDirectory` constructor becomes the sandbox — every relative path the consumer supplies is resolved against it. See [Custom Drivers](Custom-Drivers).
