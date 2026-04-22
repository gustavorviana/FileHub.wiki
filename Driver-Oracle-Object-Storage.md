# Driver: Oracle Object Storage

Driver for Oracle Cloud Infrastructure (OCI) Object Storage. Distributed as a separate package:

A FileHub instance is **scoped to a single bucket**. An optional root path narrows visibility to objects under a given prefix, turning a sub-folder of the bucket into a sandbox.

## Factory methods

### `FromConfigFile` — using `~/.oci/config`

```csharp
using FileHub.OracleObjectStorage;

var hub = OracleObjectStorageFileHub.FromConfigFile(
    bucketName: "reports",
    rootPath:   "archive/2026",
    configFilePath: null,     // null = default (~/.oci/config)
    profile:    "DEFAULT");
```

Reads the region id from the profile.

### `FromProvider` — explicit authentication provider

```csharp
using Oci.Common.Auth;

IAuthenticationDetailsProvider provider =
    new InstancePrincipalsAuthenticationDetailsProviderBuilder().Build();

var hub = OracleObjectStorageFileHub.FromProvider(
    bucketName: "reports",
    rootPath:   "",
    provider:   provider,
    regionId:   "sa-saopaulo-1");
```

Use this for instance principal auth (workloads running on OCI compute), resource principal auth, or any custom provider.

### `FromClient` — reuse an existing `ObjectStorageClient`

```csharp
using Oci.ObjectstorageService;

var sdkClient = new ObjectStorageClient(provider, new ClientConfiguration());

var hub = OracleObjectStorageFileHub.FromClient(
    bucketName: "reports",
    rootPath:   "",
    client:     sdkClient,
    regionId:   "sa-saopaulo-1",
    @namespace: "mynamespace");
```

The caller retains ownership of `sdkClient`. Disposing the hub does **not** dispose it.

## Interface

```csharp
public interface IOracleObjectStorageFileHub : IFileHub { }

public sealed class OracleObjectStorageFileHub
    : IOracleObjectStorageFileHub, IDisposable { ... }
```

Always wrap in `using` or register as a singleton in DI — it owns the OCI HTTP client in the default factories.

```csharp
using var hub = OracleObjectStorageFileHub.FromConfigFile("reports");
```

## ⚠️ Pagination warning

The Oracle driver has **no native "skip N" primitive** — OCI paginates through a string cursor. Using an index-based offset (`GetFiles(offset: 5000, ...)`) forces the driver to iterate object-by-object through repeated `ListObjects` calls, which can blow up your API bill on large buckets.

**For pagination, always use a named cursor:** `FileListOffset.FromName("last-seen-name")`. The cursor is pushed straight to OCI's `start` parameter and costs no extra round-trips.

See [Listing and Pagination](Listing-And-Pagination) for the full breakdown.

## Bucket-as-filesystem mapping

OCI Object Storage is a flat key-value store. The driver overlays a directory hierarchy on top of it:

| Concept | How it maps |
|---|---|
| Object name | Path under the root, using `/` separators |
| Directory | Zero-byte marker object whose name ends with `/` and has content-type `application/x-directory` |
| Listing a directory | `ListObjects` with `prefix` + `delimiter = "/"`; `objects` become files, `prefixes` become subdirectories |
| Root prefix | Everything under `rootPath/` is visible; names outside it are sandboxed away |

This means a directory marker **exists as a real object** after you call `CreateDirectory`. Deleting an empty directory deletes that marker. Deleting a non-empty directory is a recursive operation — the driver enumerates and deletes each object.

## Everything you can do

```csharp
using var hub = OracleObjectStorageFileHub.FromConfigFile("reports", rootPath: "2026");

// Writes go through PutObject
var report = hub.Root.CreateFile("january.pdf");
await report.SetBytesAsync(pdfBytes, cancellationToken);

// Reads stream a GetObject response
await using var stream = await report.GetReadStreamAsync(cancellationToken);

// List with a prefix pattern
await foreach (var f in hub.Root.GetFilesAsync("january*"))
    Console.WriteLine(f.Name);

// Server-side rename/copy inside the same bucket
var archived = report.Rename("january-final.pdf");
var copied   = await report.CopyToAsync(hub.Root.OpenDirectory("backup", createIfNotExists: true), "january.pdf");

// Subdirectories
var archive = hub.Root.CreateDirectory("archive");
archive.CreateFile("log.txt").SetText("archived");

// Timestamps — LastWriteTimeUtc is read-only and is refreshed automatically
// on every write (stored as an OPC metadata tag `_changedAt`).
```

## Signed and public URLs

`OracleObjectStorageFile` implements `IUrlAccessible`:

```csharp
var file = hub.Root.OpenFile("january.pdf");

if (file is IUrlAccessible url)
{
    if (url.IsPublic)
        Console.WriteLine(url.GetPublicUrl());
    else
        Console.WriteLine(await url.GetSignedUrlAsync(TimeSpan.FromMinutes(15)));
}
```

- `IsPublic` — derived from the bucket's `PublicAccessType` (`ObjectRead` / `ObjectReadWithoutList` → public)
- `GetPublicUrl` — throws `InvalidOperationException` on a private bucket
- `GetSignedUrl(TimeSpan)` — creates a pre-authenticated request (PAR) and returns the full URL

```
https://objectstorage.{region}.oraclecloud.com/n/{namespace}/b/{bucket}/o/{encoded-object}
```

See [IUrlAccessible](API-IUrlAccessible).

## Streams

- `GetReadStream` / `GetReadStreamAsync` — streams the `GetObject` response. Supports ranged reads internally through `OciObjectStream`.
- `GetWriteStream` / `GetWriteStreamAsync` — buffers into memory then issues a `PutObject` on dispose.
- Only **one** stream can be open per file at a time. Opening a second one before disposing the first throws `InvalidOperationException`.

```csharp
await using (var w = await file.GetWriteStreamAsync(ct))
    await JsonSerializer.SerializeAsync(w, payload, cancellationToken: ct);

// Second writer here is fine — the first is disposed
```

## Sandboxing (root path)

```csharp
var hub = OracleObjectStorageFileHub.FromConfigFile("reports", rootPath: "tenants/acme");

hub.Root.CreateFile("invoices/jan.pdf");
// stored as object "tenants/acme/invoices/jan.pdf"

hub.Root.OpenDirectory("../other");    // FileHubException
```

The root prefix is the sandbox — every path a caller supplies is resolved against it, just like with the Local driver.

## DI

```csharp
services.AddFileHub<IOracleObjectStorageFileHub>(sp =>
    OracleObjectStorageFileHub.FromConfigFile("reports", rootPath: "2026"));
```

Now injectable as `IOracleObjectStorageFileHub` and `IFileHub` (both resolve to the same instance). For multiple buckets, use `AddNamedFileHubs` — hubs are stored in an `INamedFileHubs` registry instead of keyed DI services:

```csharp
services.AddNamedFileHubs(builder =>
{
    builder.Register("reports", OracleObjectStorageFileHub.FromConfigFile("reports"));
    builder.Register("logs",    OracleObjectStorageFileHub.FromConfigFile("logs"));
});

// Inject the registry and look up by name:
public class JobRunner(INamedFileHubs hubs)
{
    public void Run()
    {
        var reports = hubs.GetByName("reports"); // IFileHub or null
        reports?.Root.CreateFile("summary.pdf");
    }
}
```

See [Dependency Injection](Dependency-Injection).

## Testing against this driver

The driver is built on an internal `IOciClient` abstraction. The included test suite uses an in-memory fake so the driver logic can be exercised end-to-end with zero network I/O. Consumer tests that want the same isolation should mock **your own** service instead of the driver; see [Testing](Testing).

## Disposal

```csharp
using var hub = OracleObjectStorageFileHub.FromConfigFile("reports");
```

- Default factories (`FromConfigFile`, `FromProvider`) — the hub owns the SDK client and disposes it
- `FromClient` — caller owns the SDK client; hub disposal is a no-op on it
