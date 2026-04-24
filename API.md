# API reference

All types live in the `FileHub` namespace. Each driver ships a marker interface (e.g. `ILocalFileHub`) that inherits from `IFileHub`.

- [IFileHub](#ifilehub)
- [FileDirectory](#filedirectory)
- [FileEntry](#fileentry)
- [FileSystemEntry](#filesystementry) (common base)
- [IUrlAccessible](#iurlaccessible)
- [IRefreshable](#irefreshable)
- [ILazyLoad](#ilazyload)
- [FileHubException](#filehubexception)

## IFileHub

```csharp
public interface IFileHub
{
    FileDirectory Root { get; }
}
```

Entry point. `Root` is the sandbox; everything else is reached from it.

| Marker | Assembly |
|---|---|
| `ILocalFileHub` | `FileHub` |
| `IMemoryFileHub` | `FileHub` |
| `IAmazonS3FileHub` | `FileHub.AmazonS3` |
| `IOracleObjectStorageFileHub` | `FileHub.OracleObjectStorage` |
| `IFtpFileHub` | `FileHub.Ftp` |

Use a marker when a consumer must bind to a specific backend; use `IFileHub` when it's backend-agnostic.

## FileDirectory

```csharp
public abstract class FileDirectory : FileSystemEntry
{
    public abstract FileDirectory Parent { get; }
}
```

### Files

| Sync | Async | Notes |
|---|---|---|
| `CreateFile(name)` | `CreateFileAsync(name, ct)` | Create or truncate. Accepts nested paths (`"a/b/c.txt"`). |
| `CreateFile(name, overwrite)` | `CreateFileAsync(name, overwrite, ct)` | `overwrite: true` ⇒ `DeleteIfExists` first. |
| `OpenFile(name)` | `OpenFileAsync(name, ct)` | Throws if missing. Accepts nested paths. |
| `OpenFile(name, createIfNotExists)` | `OpenFileAsync(name, createIfNotExists, ct)` | Open-or-create. Accepts nested paths. |
| `TryOpenFile(name, out FileEntry)` | `TryOpenFileAsync(name, ct)` → `(FileEntry, bool)` | Non-throwing. Async returns a tuple — `out` is unavailable across `await`. |
| `GetFiles(pattern, offset, limit)` | `GetFilesAsync(pattern, offset, limit, ct)` | See [Usage → Pagination](Usage#pagination). |

### Directories

| Sync | Async | Notes |
|---|---|---|
| `CreateDirectory(name)` | `CreateDirectoryAsync(name, ct)` | Accepts nested paths (`"a/b/c"`). |
| `OpenDirectory(name)` | `OpenDirectoryAsync(name, ct)` | Throws if missing. |
| `OpenDirectory(name, createIfNotExists)` | `OpenDirectoryAsync(name, createIfNotExists, ct)` | Open-or-create. |
| `TryOpenDirectory(name, out FileDirectory)` | `TryOpenDirectoryAsync(name, ct)` → `(FileDirectory, bool)` | Non-throwing. Accepts nested paths. Async returns a tuple. |
| `GetDirectories(pattern)` | `GetDirectoriesAsync(pattern, ct)` | |

### Common

| Sync | Async |
|---|---|
| `FileExists(name)` | `FileExistsAsync(name, ct)` |
| `DirectoryExists(name)` | `DirectoryExistsAsync(name, ct)` |
| `Delete()` / `Delete(name)` / `DeleteIfExists(name)` | `DeleteAsync` siblings |
| `Rename(newName)` | `RenameAsync(newName, ct)` |
| `MoveTo(dir, name)` / `CopyTo(dir, name)` | `MoveToAsync` / `CopyToAsync` |

`FileExists` and `DirectoryExists` are intentionally separate. In object-storage drivers (S3/OCI) a key `foo` and a prefix `foo/` can coexist, so a single combined check would be ambiguous; in every backend the split also collapses to a single round-trip per call. Callers that want either should call both.

### Nested paths in `CreateFile` / `OpenFile` / `TryOpenFile`

`CreateFile`, `OpenFile`, and `TryOpenFile` accept nested paths the same way `CreateDirectory` / `OpenDirectory` do. Both `/` and `\` are valid separators. `..` segments are still rejected with `FileHubException`.

```csharp
// Creates "reports/2026/q1.pdf", auto-creating intermediate directories.
hub.Root.CreateFile("reports/2026/q1.pdf").SetText("...");

// Same on the read side.
var file = hub.Root.OpenFile("reports/2026/q1.pdf");

if (hub.Root.TryOpenFile("reports/2026/q1.pdf", out var existing))
    Console.WriteLine(existing.Length);
```

On cost-optimised drivers (S3, OCI) intermediate directories are **not** materialised — the leaf write is a single PUT. See [Driver: Amazon S3 → Cost minimization](Driver-Amazon-S3#cost-minimization) and [Driver: Oracle Object Storage → Cost minimization](Driver-Oracle-Object-Storage#cost-minimization).

### `TryOpen*Async` tuple shape

Async can't return through an `out` parameter, so the async non-throwing variants return a tuple:

```csharp
var (file, exists) = await dir.TryOpenFileAsync("report.pdf", ct);
if (exists) await file.CopyToStreamAsync(output, ct);

var (sub, found) = await dir.TryOpenDirectoryAsync("2026/01", ct);
if (found) foreach (var f in sub.GetFiles()) Process(f);
```

The base implementation wraps the sync version; FTP / S3 / OCI override with native async. The same `FileNotFoundException` / `DirectoryNotFoundException` filtering rules apply — anything else still throws.

### Tiny example

```csharp
var logs = hub.Root.CreateDirectory("2026/01/logs");   // nested ⇒ creates intermediates
logs.CreateFile("app.log").SetText("ready");

foreach (var f in hub.Root.GetFiles("*.log"))
    Console.WriteLine(f.Path);
```

Nested-path behaviour is controlled by [`DirectoryPathMode`](Driver-Oracle-Object-Storage#directory-path-mode) on the hub (Local/Memory default to `OpenIntermediates`; OCI defaults to `Direct`).

## FileEntry

```csharp
public abstract class FileEntry : FileSystemEntry
{
    public          string Extension { get; }
    public abstract long   Length    { get; }
    public abstract FileDirectory Parent { get; }
}
```

### Content

| Sync | Async |
|---|---|
| `ReadAllText()` / `ReadAllText(Encoding)` | `ReadAllTextAsync(ct)` / `ReadAllTextAsync(Encoding, ct)` |
| `ReadAllBytes()` | `ReadAllBytesAsync(ct)` |
| `SetText(content, Encoding?)` | `SetTextAsync(content, Encoding?, ct)` |
| `SetBytes(buffer)` | `SetBytesAsync(buffer, ct)` |
| `GetReadStream()` | `GetReadStreamAsync(ct)` |
| `GetWriteStream()` | `GetWriteStreamAsync(ct)` |
| `CopyToStream(Stream)` | `CopyToStreamAsync(Stream, ct)` |

### Lifecycle

| Sync | Async |
|---|---|
| `Delete()` | `DeleteAsync(ct)` |
| `Rename(newName)` | `RenameAsync(newName, ct)` |
| `MoveTo(dir, name)` | `MoveToAsync(dir, name, ct)` |
| `CopyTo(newName)` / `CopyTo(dir, name)` | `CopyToAsync(...)` — cross-driver safe (falls back to stream copy) |

### Tiny example

```csharp
var file = hub.Root.OpenFile("report.pdf");
await file.CopyToAsync(otherHub.Root, "report.pdf", ct);  // works across any two drivers
```

## FileSystemEntry

Shared base for `FileEntry` and `FileDirectory`.

```csharp
public abstract class FileSystemEntry : IDisposable
{
    public abstract string   Path             { get; }
    public          string   Name             { get; protected set; }
    public          bool     IsReadOnly       { get; protected set; }
    public abstract DateTime CreationTimeUtc  { get; }
    public abstract DateTime LastWriteTimeUtc { get; }

    public abstract bool Exists();
    public virtual  Task<bool> ExistsAsync(CancellationToken ct = default);

    protected void        ThrowIfReadOnly();      // used by driver writes
    protected static void ValidateName(string);   // blocks empty, '.', '..', invalid chars
}
```

- `CreationTimeUtc` / `LastWriteTimeUtc` are cached values. Local/Memory read them straight from the in-process / OS state on access; cloud drivers (OCI, FTP) return whatever was last fetched and require [`Refresh()`](#irefreshable) for a round-trip. Writes through cloud drivers update the cached length locally so `file.Length` after `SetText` is correct without a refresh.
- `Exists()` may return `false` after `Delete()`; the object itself stays alive.
- `IsReadOnly = true` causes every write to throw `FileHubException` — see [Security → Read-only](Security#read-only).

## IUrlAccessible

Optional interface a `FileEntry` may implement when the file is reachable through a URL.

```csharp
public interface IUrlAccessible
{
    bool IsPublic { get; }

    Uri        GetPublicUrl();
    Uri        GetSignedUrl(TimeSpan expiresIn);
    Task<Uri>  GetSignedUrlAsync(TimeSpan expiresIn, CancellationToken ct = default);
}
```

| Driver | Implements? |
|---|---|
| `LocalFile`, `MemoryFile` | No |
| `OracleObjectStorageFile` | Yes |

### Tiny example

```csharp
if (file is IUrlAccessible url)
{
    var link = url.IsPublic
        ? url.GetPublicUrl()
        : await url.GetSignedUrlAsync(TimeSpan.FromMinutes(15), ct);
    return Redirect(link.ToString());
}
return PhysicalFile(file.Path, "application/octet-stream");
```

`GetPublicUrl()` throws `InvalidOperationException` if `IsPublic == false`. `GetSignedUrl` throws `ArgumentOutOfRangeException` when `expiresIn <= TimeSpan.Zero`.

## IRefreshable

Optional interface implemented by `FileEntry` / `FileDirectory` whose metadata is cached and must be re-fetched explicitly. Exists so property getters can stay cheap and non-blocking — hidden async-over-sync inside a getter risks deadlock under UI / ASP.NET (classic) `SynchronizationContext`s.

```csharp
public interface IRefreshable
{
    void Refresh();
    Task RefreshAsync(CancellationToken ct = default);
}
```

| Driver | File / Directory implement it? |
|---|---|
| `LocalFile`, `LocalDirectory` | No (OS tracks it — no cache) |
| `MemoryFile`, `MemoryDirectory` | No (state is authoritative) |
| `AmazonS3File`, `AmazonS3Directory` | Yes |
| `OracleObjectStorageFile`, `OracleObjectStorageDirectory` | Yes |
| `FtpFile`, `FtpDirectory` | Yes |

### Tiny example

```csharp
var file = hub.Root.OpenFile("data.csv");   // stat'd at open, metadata populated

// ... time passes, bucket mutated externally ...

if (file is IRefreshable r) await r.RefreshAsync(ct);
Console.WriteLine(file.Length);  // server-authoritative now
```

Writes through the driver update the cached length as bytes stream, so the common `SetText → file.Length` flow works without an explicit refresh. See [Usage → Refreshing metadata](Usage#refreshing-metadata).

## ILazyLoad

Optional capability interface implemented by `FileEntry` types whose handles can be returned in an *unloaded* state — i.e. constructed without a server round-trip. Lets consumers detect whether the cached state (`Length`, `LastWriteTimeUtc`, `Metadata`, …) was actually populated from the store.

```csharp
public interface ILazyLoad : IRefreshable
{
    bool IsLoaded { get; }
}
```

| Driver | File implements it? | Directory implements it? |
|---|---|---|
| `LocalFile`, `MemoryFile` | No (state is always authoritative) | No |
| `AmazonS3File` | Yes | No |
| `OracleObjectStorageFile` | Yes | No |
| `FtpFile` | No | No |

Where unloaded handles come from on S3/OCI:

- `OpenFile(name, createIfNotExists: true)` — returns a pending stub with `Length = -1`, default timestamps and an empty `Metadata`. No HEAD/PUT is fired until you write or call `Exists()`.
- `GetFiles(...)` — `LIST` doesn't return per-object metadata, so each entry starts unloaded.

`IsLoaded` flips to `true` after any of: `Refresh()` / `RefreshAsync()`, an `Exists()` HEAD that hits, `TryOpenFile` resolving the entry, or a successful write commit.

### Tiny example

```csharp
var file = hub.Root.OpenFile("report.pdf", createIfNotExists: true);

if (file is ILazyLoad lazy && !lazy.IsLoaded)
{
    // No HEAD has been fired yet — Length is -1, Metadata is empty.
    if (file.Exists())          // 1 HEAD; on hit, IsLoaded flips to true.
        Console.WriteLine(file.Length);
    else
        file.SetBytes(payload); // 1 PUT; commit also flips IsLoaded.
}
```

Reading from a stub that doesn't exist on the server returns 0 bytes silently — `Exists()` is the contract for "is there really something here".

## FileHubException

```csharp
public class FileHubException : IOException
{
    public FileHubException(string message);
    public FileHubException(string message, Exception innerException);
}
```

Extends `IOException` so callers that already catch I/O errors match it automatically.

| Thrown when… | Exception type |
|---|---|
| Sandbox escape (`..`, absolute path, symlink out of root) | `FileHubException` |
| Write on a read-only entry | `FileHubException` |
| Driver wraps an I/O-shaped backend failure | `FileHubException` |
| File missing and not creating | `FileNotFoundException` |
| Directory missing | `DirectoryNotFoundException` |
| `null` / empty / invalid name (`..`, `.`, path chars) | `ArgumentException` |
| Stream re-open on OCI while another is live | `InvalidOperationException` |

### Tiny example

```csharp
try
{
    hub.Root.OpenDirectory("../escape");
}
catch (FileHubException ex)
{
    logger.LogWarning(ex, "Blocked traversal attempt");
}
```

Driver authors writing their own backend: wrap SDK-level failures that look like an I/O problem in `FileHubException` — see [Custom Drivers](Custom-Drivers).
