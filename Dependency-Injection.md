# Dependency Injection

The `FileHub.DependencyInjection` project adds `IServiceCollection` extensions for registering any `IFileHub` — local, memory, OCI, or a custom driver. No driver assembly is referenced by this project, so you pay for only what you use.

## Single-hub registration

### Register by driver type + factory

```csharp
using FileHub.DependencyInjection;
using FileHub.Local;

services.AddFileHub<ILocalFileHub>(sp => new LocalFileHub(@"C:\data"));
```

This registers exactly two services:

- `ILocalFileHub` — the generic type argument you passed
- `IFileHub` — forwards to the same instance

Inject either:

```csharp
public class ReportsController(IFileHub hub)    { ... }
public class LocalTool      (ILocalFileHub hub) { ... }
```

Pick the generic type based on which contract your consumers should see. Use the marker interface (`ILocalFileHub`, `IMemoryFileHub`, `IOracleObjectStorageFileHub`) when you want a driver-specific injection point; use the concrete class when consumers should bind directly to it; use plain `AddFileHub(factory)` below when `IFileHub` alone is enough.

### Choose the service lifetime

```csharp
services.AddFileHub<ILocalFileHub>(
    sp => new LocalFileHub(@"C:\data"),
    ServiceLifetime.Scoped);
```

For cloud drivers, you usually want singleton so the underlying HTTP client is reused:

```csharp
services.AddFileHub<IOracleObjectStorageFileHub>(sp =>
    OracleObjectStorageFileHub.FromConfigFile("reports"),
    ServiceLifetime.Singleton);
```

### Register a prebuilt instance

```csharp
IMemoryFileHub hub = new MemoryFileHub();
services.AddFileHub<IMemoryFileHub>(hub);
// registered as singleton under IMemoryFileHub and IFileHub
```

### Register `IFileHub` only (no driver-typed slot)

Use this when consumer code is driver-agnostic and nothing depends on the concrete type:

```csharp
services.AddFileHub(sp => new LocalFileHub(@"C:\data"));

services.AddFileHub(new MemoryFileHub());
```

## Named hubs

When you need **multiple hubs** side by side, register them through `AddNamedFileHubs`. The `configure` callback receives a `NamedFileHubsBuilder` — you add hubs on it, and the extension calls `Build()` before handing the resulting `INamedFileHubs` back as a singleton. **The registry is immutable after `AddNamedFileHubs` returns** — there is no way to register or remove hubs later. They are **not** exposed as keyed DI services.

### Register

```csharp
services.AddNamedFileHubs(builder =>
{
    builder.Register("reports", new MemoryFileHub());
    builder.Register("logs",    new LocalFileHub(@"C:\logs"));
});
```

`Register` is chainable:

```csharp
services.AddNamedFileHubs(builder => builder
    .Register("reports", new MemoryFileHub())
    .Register("logs",    new LocalFileHub(@"C:\logs")));
```

### Inject the registry and look hubs up

```csharp
public class JobRunner(INamedFileHubs hubs)
{
    public void Run()
    {
        var reports = hubs.GetByName("reports");   // IFileHub or null
        var logs    = hubs.GetByName("logs");

        reports?.Root.CreateFile("summary.pdf");
        logs?.Root.CreateFile("run.log");
    }
}
```

### Get the root directly

`GetRootByName` is a shortcut when you only need the root:

```csharp
var archive = hubs.GetRootByName("reports");  // FileDirectory or null
archive?.CreateFile("summary.pdf");
```

### Use the builder without DI

`NamedFileHubsBuilder` lives in the core `FileHub` assembly and can be used standalone. Call `Build()` to produce the immutable `NamedFileHubs`:

```csharp
INamedFileHubs hubs = new NamedFileHubsBuilder()
    .Register("reports", new MemoryFileHub())
    .Register("logs",    new LocalFileHub(@"C:\logs"))
    .Build();

var root = hubs.GetRootByName("reports");
```

### Construct hubs from other services

When a hub depends on something resolved from DI (e.g. `IOptions<T>`), use the overload that accepts an `IServiceProvider`:

```csharp
services.AddNamedFileHubs((sp, builder) =>
{
    var opts = sp.GetRequiredService<IOptions<StorageOptions>>().Value;
    builder.Register("reports", new LocalFileHub(opts.ReportsPath));
    builder.Register("logs",    new LocalFileHub(opts.LogsPath));
});
```

### Behavior

- **Immutable after build.** `INamedFileHubs` has no mutation methods. You must have every hub ready when `AddNamedFileHubs` runs.
- **Returns null** when the name is unknown, null, or empty — never throws on lookup.
- **Case-insensitive** name matching (ordinal ignore case).
- **Later registration wins** on the builder — registering the same name twice keeps the last hub in the built registry.
- **No keyed DI entries are created.** `provider.GetRequiredKeyedService<IFileHub>("reports")` will throw.

## Patterns

### Swap to in-memory for integration tests

```csharp
var builder = WebApplication.CreateBuilder(args);

if (builder.Environment.IsEnvironment("IntegrationTest"))
    builder.Services.AddFileHub(sp => (IFileHub)new MemoryFileHub());
else
    builder.Services.AddFileHub(sp => (IFileHub)new LocalFileHub(@"C:\data"));
```

Production code depending on `IFileHub` is unchanged.

### Per-tenant hub via `IServiceProvider`

```csharp
services.AddFileHub(sp =>
{
    var tenant = sp.GetRequiredService<ITenantContext>().TenantId;
    return new LocalFileHub($@"C:\tenants\{tenant}");
}, ServiceLifetime.Scoped);
```

### Configure through `IOptions`

```csharp
services.Configure<StorageOptions>(config.GetSection("Storage"));

services.AddFileHub<LocalFileHub>(sp =>
{
    var opts = sp.GetRequiredService<IOptions<StorageOptions>>().Value;
    return new LocalFileHub(opts.RootPath);
});
```

### Multiple drivers side by side

```csharp
services.AddNamedFileHubs(builder =>
{
    builder.Register("disk",  new LocalFileHub(@"C:\data"));
    builder.Register("cloud", OracleObjectStorageFileHub.FromConfigFile("reports"));
});

public class Mover(INamedFileHubs hubs)
{
    public async Task UploadAsync(string name, CancellationToken ct)
    {
        var source      = hubs.GetByName("disk");
        var destination = hubs.GetByName("cloud");
        if (source is null || destination is null)
            throw new InvalidOperationException("Storage not configured.");

        var src = source.Root.OpenFile(name);
        await src.CopyToAsync(destination.Root, name, ct);
    }
}
```

## What the extensions do NOT do

- **Do not register named hubs as keyed DI services.** Named hubs are only reachable via `INamedFileHubs`. This is deliberate — it keeps the storage catalogue explicit and prevents random code from pulling a specific hub through `FromKeyedServices`.
- No options pattern is provided — you pass the hub or factory directly, keeping the DI package free of driver-specific configuration.
- No assembly-scanning magic — only the factory you pass in runs.
- No built-in disposal wiring — the factory-created hub is owned by the container (default behavior: disposed when the container is disposed, assuming the hub implements `IDisposable`).
