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

When you need **multiple hubs** side by side, register them through `AddNamedFileHubs`. The `configure` callback receives a `NamedFileHubsServiceBuilder` — you add entries on it (prebuilt instances or factories with a `ServiceLifetime`), and the extension wires up an `INamedFileHubs` registry for you. Hubs are **not** exposed as keyed DI services — access is only through `INamedFileHubs`.

The registry itself is registered as **scoped**, so scoped and transient hubs honour `IServiceScope` boundaries; singleton hubs are cached once at the root.

### Register prebuilt singletons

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

### Register a factory with a lifetime

The `Register(name, factory, lifetime)` overload accepts a `Func<IServiceProvider, IFileHub>` and a `ServiceLifetime`. The factory's `IServiceProvider` is the **current scope's provider** (or the root provider for singletons), so hub construction can pull other services.

```csharp
services.AddNamedFileHubs(builder =>
{
    // Singleton (default): factory runs once; instance shared across scopes.
    builder.Register(
        "reports",
        _ => new MemoryFileHub(),
        ServiceLifetime.Singleton);

    // Scoped: factory runs once per IServiceScope; reuse within the scope.
    builder.Register(
        "tenant",
        sp => new LocalFileHub($@"C:\tenants\{sp.GetRequiredService<ITenantContext>().Id}"),
        ServiceLifetime.Scoped);

    // Transient: factory runs on every GetByName call.
    builder.Register(
        "ephemeral",
        _ => new MemoryFileHub(),
        ServiceLifetime.Transient);
});
```

If you omit the lifetime argument, it defaults to `ServiceLifetime.Singleton`.

### Per-tenant named hub

A scoped `ITenantContext` typically gets populated per request (middleware, filters, etc.). Combine it with a scoped hub entry to get a tenant-aware hub per request:

```csharp
services.AddScoped<ITenantContext, HttpTenantContext>();

services.AddNamedFileHubs(builder => builder.Register(
    "tenant",
    sp =>
    {
        var tenant = sp.GetRequiredService<ITenantContext>().Id;
        return new LocalFileHub($@"C:\tenants\{tenant}");
    },
    ServiceLifetime.Scoped));
```

```csharp
public class UploadsController(INamedFileHubs hubs)
{
    public IActionResult Put(string name)
    {
        // Inside the request scope — returns the hub for this tenant.
        var hub = hubs.GetByName("tenant")!;
        hub.Root.CreateFile(name);
        return Ok();
    }
}
```

Two different request scopes → two different hub instances (each pointing at its own tenant path). Within a single scope, `GetByName("tenant")` always returns the same cached instance.

### Construct hubs from other services at startup

When the **setup** (not the per-request state) needs values from DI — e.g. reading `IOptions<T>` once — use the overload that accepts an `IServiceProvider` up front. You can still combine it with factory+lifetime inside:

```csharp
services.AddNamedFileHubs((sp, builder) =>
{
    var opts = sp.GetRequiredService<IOptions<StorageOptions>>().Value;

    builder.Register("reports", new LocalFileHub(opts.ReportsPath));

    builder.Register(
        "tenant",
        innerSp => new LocalFileHub(Path.Combine(
            opts.TenantsRoot,
            innerSp.GetRequiredService<ITenantContext>().Id)),
        ServiceLifetime.Scoped);
});
```

The outer `sp` is the root provider (evaluated once, at registry build time). The `innerSp` in a factory is the current scope's provider (evaluated on every lookup).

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

`GetRootByName` is a shortcut when you only need the root:

```csharp
var archive = hubs.GetRootByName("reports");  // FileDirectory or null
archive?.CreateFile("summary.pdf");
```

### Behavior

- **Registry is scoped.** `INamedFileHubs` should be injected into scoped or transient consumers. Injecting it into a singleton captures a specific scope — don't do that (MS DI's scope validation will flag it).
- **Per-entry lifetime honoured.** Singleton hubs are created once at the root and shared; scoped hubs are cached on the registry instance for the current scope; transient hubs are created on every `GetByName` call.
- **Disposal is managed.** Scoped hubs that implement `IDisposable` are disposed when the scope ends. Singleton hubs are disposed when the root container is disposed. Transient hubs are **not tracked** — callers own disposal.
- **Immutable after `AddNamedFileHubs` returns.** No mutation methods on `INamedFileHubs`; the entry table is fixed.
- **Returns null** when the name is unknown, null, or empty — `GetByName` never throws.
- **Case-insensitive** name matching (ordinal ignore case).
- **Later registration wins** on the builder — registering the same name twice keeps the last entry.
- **No keyed DI entries are created.** `provider.GetRequiredKeyedService<IFileHub>("reports")` will throw. This is deliberate — named hubs are only reachable through `INamedFileHubs`, which keeps the storage catalogue explicit.

### Use the builder without DI

The core `NamedFileHubsBuilder` (from the `FileHub` assembly) is standalone — no DI reference — and only supports prebuilt instances. Call `Build()` to produce the immutable `NamedFileHubs`:

```csharp
INamedFileHubs hubs = new NamedFileHubsBuilder()
    .Register("reports", new MemoryFileHub())
    .Register("logs",    new LocalFileHub(@"C:\logs"))
    .Build();

var root = hubs.GetRootByName("reports");
```

This standalone builder has no factory/lifetime overloads — use `AddNamedFileHubs` with `NamedFileHubsServiceBuilder` when you need those.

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

### Per-tenant single hub via `IServiceProvider`

If you only need *one* tenant-aware hub (no named registry), scope it on `AddFileHub` directly:

```csharp
services.AddFileHub(sp =>
{
    var tenant = sp.GetRequiredService<ITenantContext>().Id;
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
- No tracking for transient named hubs — callers are responsible for disposing them. Scoped and singleton named hubs are disposed with the scope / container.
