# Driver: Oracle Object Storage

Driver for Oracle Cloud Infrastructure (OCI) Object Storage. Ships in the `FileHub.OracleObjectStorage` package. A hub instance is scoped to a **single bucket**; an optional root path narrows visibility to a prefix.

```csharp
using FileHub.OracleObjectStorage;

using var hub = OracleObjectStorageFileHub.FromConfigFile(
    rootPath:   "archive/2026",
    bucketName: "reports");
```

Always `using` or register as a singleton — the hub owns the SDK HTTP client by default.

## Factories

Both a sync and async factory exist for each construction style. Sync delegates to async at the boundary; prefer the async variant under a `SynchronizationContext` (UI, ASP.NET classic) to avoid blocking.

| Sync | Async | Use |
|---|---|---|
| `FromConfigFile(rootPath, bucketName, configFilePath?, profile?, pathMode?)` | `FromConfigFileAsync(...)` | Reads `~/.oci/config` (or the file you pass). Region comes from the profile. |
| `FromProvider(rootPath, bucketName, IAuthenticationDetailsProvider, regionId, pathMode?)` | `FromProviderAsync(...)` | Explicit provider — instance/resource principals, custom auth. |
| `FromClient(bucketName, rootPath, ObjectStorageClient, regionId, namespace, pathMode?)` | `FromClientAsync(...)` | Reuse an existing SDK client. **Caller owns it**; hub disposal is a no-op on it. |

All factories default `pathMode` to `DirectoryPathMode.Direct` (see below). When `rootPath` is not empty, the factory ensures the prefix marker exists on the bucket (creating it if missing) before returning.

```csharp
var hub = await OracleObjectStorageFileHub.FromProviderAsync(
    rootPath:   "archive/2026",
    bucketName: "reports",
    provider:   new InstancePrincipalsAuthenticationDetailsProviderBuilder().Build(),
    regionId:   "sa-saopaulo-1");
```

## Interface

```csharp
public interface IOracleObjectStorageFileHub : IFileHub { }
public sealed class OracleObjectStorageFileHub
    : IOracleObjectStorageFileHub, IDisposable { ... }
```

## Bucket → filesystem mapping

OCI is a flat key-value store; the driver overlays a tree on it:

| Concept | Mapping |
|---|---|
| Object name | Path under the root (`/` separators) |
| Directory | Zero-byte marker with content-type `application/x-directory` and name ending in `/` |
| Listing | `ListObjects` with prefix + `delimiter = "/"` — `objects` become files, `prefixes` become subdirectories |
| Sandbox | Everything under `rootPath/` is visible; names outside it are rejected |

## Directory path mode

`CreateDirectory` and `TryOpenDirectory` accept nested paths (`"a/b/c"`, `"a\b\c"`). The hub's `DirectoryPathMode` controls how many API calls that takes:

| Mode | `CreateDirectory("a/b/c")` | `TryOpenDirectory("a/b/c")` | Default on |
|---|---|---|---|
| `Direct` | **1** `PUT` (leaf marker only) | **1** `HEAD` (+ optional 1 `LIST` on miss) | **OCI** |
| `OpenIntermediates` | 3 `PUT`s + 3 `HEAD`s + up to 3 `LIST`s | 3 `HEAD`s + up to 3 `LIST`s | Local, Memory |

```csharp
// Default — 1 PUT
hub.Root.CreateDirectory("2026/01/invoices");

// Opt into intermediate markers if downstream tooling expects them
var verbose = OracleObjectStorageFileHub.FromConfigFile(
    rootPath:   "tenants/acme",
    bucketName: "reports",
    pathMode:   DirectoryPathMode.OpenIntermediates);
```

Path-traversal guards (`..`, `.`, absolute paths) apply in both modes.

## ⚠️ Pagination

OCI paginates through a **string cursor**, not a numeric offset. Index offsets force the driver to walk object-by-object — billed per `ListObjects` call.

Use a named cursor for anything beyond the first ~1000 entries:

```csharp
hub.Root.GetFiles(offset: FileListOffset.FromName(lastSeen), limit: 100);
```

Full explanation in [Usage → Pagination](Usage#pagination).

## URLs

`OracleObjectStorageFile` implements [`IUrlAccessible`](API#iurlaccessible):

```csharp
var file = hub.Root.OpenFile("january.pdf");
if (file is IUrlAccessible url)
{
    var link = url.IsPublic
        ? url.GetPublicUrl()
        : await url.GetSignedUrlAsync(TimeSpan.FromMinutes(15), ct);
    return Redirect(link.ToString());
}
```

- `IsPublic` is derived from the bucket's `PublicAccessType`.
- `GetPublicUrl()` throws `InvalidOperationException` on private buckets.
- `GetSignedUrl(TimeSpan)` creates a pre-authenticated request (PAR) and returns the full URL.

## Metadata refresh

`OracleObjectStorageFile` and `OracleObjectStorageDirectory` implement [`IRefreshable`](API#irefreshable). Property getters (`Length`, `CreationTimeUtc`, `LastWriteTimeUtc`) return cached values and never do hidden I/O — call `Refresh()` / `RefreshAsync()` explicitly to re-sync with the bucket. Writes through this driver update the cached length as bytes buffer, so the common `SetBytes → file.Length` flow works without a refresh.

```csharp
var file = hub.Root.OpenFile("report.pdf");

// Stale — whatever was known at open / last write.
var known = file.Length;

// Round-trip a HEAD to re-sync from OCI.
await ((IRefreshable)file).RefreshAsync(ct);
```

## Streams

- `GetReadStream*` streams the `GetObject` response with ranged reads.
- `GetWriteStream*` buffers to memory, then issues a single `PutObject` on dispose.
- Only **one** stream open per file at a time — a second concurrent open throws `InvalidOperationException`.

## DI

```csharp
services.AddFileHub<IOracleObjectStorageFileHub>(sp =>
    OracleObjectStorageFileHub.FromConfigFile("reports", "2026"));
```

For multiple buckets, use named hubs — see [Dependency Injection](Dependency-Injection).

## Disposal

| Factory | Owns the SDK client? |
|---|---|
| `FromConfigFile`, `FromProvider` | Yes — `Dispose()` closes it. |
| `FromClient` | No — caller owns it; hub disposal is a no-op on it. |
