# API: FileDirectory

Represents a directory. Inherits [FileSystemEntry](API-FileSystemEntry). Concrete implementations: `LocalDirectory`, `MemoryDirectory`, `OracleObjectStorageDirectory`.

## Members

```csharp
public abstract class FileDirectory : FileSystemEntry
{
    public abstract FileDirectory Parent   { get; }
    protected       string        RootPath { get; } // sandbox

    // --- Files (abstract) ---
    public abstract FileEntry CreateFile(string name);
    public abstract bool      TryOpenFile(string name, out FileEntry file);
    public abstract IEnumerable<FileEntry> GetFiles(
        string         searchPattern = "*",
        FileListOffset offset        = default,
        int?           limit         = null);

    // --- Directories (abstract) ---
    public abstract FileDirectory CreateDirectory(string name);
    public abstract bool          TryOpenDirectory(string name, out FileDirectory directory);
    public abstract IEnumerable<FileDirectory> GetDirectories(string searchPattern = "*");

    // --- Common (abstract) ---
    public abstract bool   ItemExists(string name);
    public abstract void   Delete();
    public abstract void   Delete(string name);
    public abstract FileDirectory Rename(string newName);
    public abstract FileDirectory MoveTo(FileDirectory directory, string name);
    public abstract FileDirectory CopyTo(FileDirectory directory, string name);
    public abstract void   SetLastWriteTime(DateTime date);

    // --- Sync convenience ---
    public FileEntry     CreateFile(string name, bool overwrite);
    public FileEntry     OpenFile(string name);
    public FileEntry     OpenFile(string name, bool createIfNotExists);
    public FileDirectory OpenDirectory(string name);
    public FileDirectory OpenDirectory(string name, bool createIfNotExists);
    public void          DeleteIfExists(string name);

    // --- Async (every sync has a CT-accepting sibling) ---
    public virtual Task<FileEntry>     CreateFileAsync(string name, CancellationToken ct = default);
    public virtual Task<FileEntry>     CreateFileAsync(string name, bool overwrite, CancellationToken ct = default);
    public virtual Task<FileEntry>     OpenFileAsync(string name, CancellationToken ct = default);
    public virtual Task<FileEntry>     OpenFileAsync(string name, bool createIfNotExists, CancellationToken ct = default);
    public virtual Task<FileDirectory> CreateDirectoryAsync(string name, CancellationToken ct = default);
    public virtual Task<FileDirectory> OpenDirectoryAsync(string name, CancellationToken ct = default);
    public virtual Task<FileDirectory> OpenDirectoryAsync(string name, bool createIfNotExists, CancellationToken ct = default);
    public virtual Task<bool>          ItemExistsAsync(string name, CancellationToken ct = default);
    public virtual Task                DeleteAsync(CancellationToken ct = default);
    public virtual Task                DeleteAsync(string name, CancellationToken ct = default);
    public virtual Task                DeleteIfExistsAsync(string name, CancellationToken ct = default);
    public virtual Task<FileDirectory> RenameAsync(string newName, CancellationToken ct = default);
    public virtual Task<FileDirectory> MoveToAsync(FileDirectory directory, string name, CancellationToken ct = default);
    public virtual Task<FileDirectory> CopyToAsync(FileDirectory directory, string name, CancellationToken ct = default);
    public virtual Task                SetLastWriteTimeAsync(DateTime date, CancellationToken ct = default);

    // net8.0:
    public virtual IAsyncEnumerable<FileEntry>     GetFilesAsync(
        string            searchPattern = "*",
        FileListOffset    offset        = default,
        int?              limit         = null,
        CancellationToken ct            = default);
    public virtual IAsyncEnumerable<FileDirectory> GetDirectoriesAsync(string searchPattern = "*", CancellationToken ct = default);

    // netstandard2.0:
    // public virtual Task<IEnumerable<FileEntry>>     GetFilesAsync(string, FileListOffset, int?, CancellationToken);
    // public virtual Task<IEnumerable<FileDirectory>> GetDirectoriesAsync(string, CancellationToken);
}
```

## Creating files

### `CreateFile(name)` — fails if exists on some drivers

```csharp
var file = hub.Root.CreateFile("report.pdf");
var file = await hub.Root.CreateFileAsync("report.pdf", cancellationToken);
```

The `Local` driver truncates an existing file (`File.Create` is `FileMode.Create`). `Memory` always creates a fresh record. `OracleObjectStorage` overwrites the object. Prefer the `overwrite` overload below when intent matters.

### `CreateFile(name, overwrite)`

```csharp
var file = hub.Root.CreateFile("report.pdf", overwrite: true);
// = DeleteIfExists + CreateFile

var file = await hub.Root.CreateFileAsync("report.pdf", overwrite: true, cancellationToken);
```

## Opening files

### `OpenFile(name)` — throws if missing

```csharp
var file = hub.Root.OpenFile("report.pdf"); // FileNotFoundException if missing
```

### `OpenFile(name, createIfNotExists)`

```csharp
var file = hub.Root.OpenFile("config.json", createIfNotExists: true);
var file = await hub.Root.OpenFileAsync("config.json", createIfNotExists: true, ct);
```

### `TryOpenFile(name, out file)` — non-throwing

```csharp
if (hub.Root.TryOpenFile("maybe.txt", out var file))
{
    Console.WriteLine(file.ReadAllText());
}
```

## Listing files

Wildcards use the native driver semantics:

- `Local` — delegates to `DirectoryInfo.GetFiles(pattern)`; supports full Windows glob
- `Memory` — supports `*` (all), `prefix*`, `*suffix`, or an exact name
- `OracleObjectStorage` — same as `Memory` (prefix / suffix matching on the object name)

```csharp
foreach (var f in hub.Root.GetFiles())              Console.WriteLine(f.Name);
foreach (var f in hub.Root.GetFiles("*.log"))       Console.WriteLine(f.Name);
foreach (var f in hub.Root.GetFiles("report*"))     Console.WriteLine(f.Name);
```

Async, `net8.0`:

```csharp
await foreach (var f in hub.Root.GetFilesAsync("*.log", cancellationToken: ct))
{
    Console.WriteLine(f.Name);
}
```

### Pagination: `offset` and `limit`

Both listing methods accept an `offset` (index or named cursor) and a `limit`:

```csharp
// Skip the first 50, take the next 50
foreach (var f in hub.Root.GetFiles(offset: 50, limit: 50))
    Console.WriteLine(f.Name);

// Resume from a name cursor (preferred for large buckets / Oracle)
foreach (var f in hub.Root.GetFiles(offset: FileListOffset.FromName("report-100.pdf"), limit: 50))
    Console.WriteLine(f.Name);
```

See [Listing and Pagination](Listing-And-Pagination) for the full semantics and a **very important warning** about the cost of index offsets on the Oracle driver.

## Creating directories

```csharp
var logs = hub.Root.CreateDirectory("logs");
var logs = await hub.Root.CreateDirectoryAsync("logs", cancellationToken);
```

## Opening directories

```csharp
var logs = hub.Root.OpenDirectory("logs");                          // throws if missing
var logs = hub.Root.OpenDirectory("logs", createIfNotExists: true); // open-or-create

if (hub.Root.TryOpenDirectory("logs", out var logs))
{
    // ...
}

var logs = await hub.Root.OpenDirectoryAsync("logs", createIfNotExists: true, ct);
```

## Listing subdirectories

```csharp
foreach (var d in hub.Root.GetDirectories())             Console.WriteLine(d.Path);
foreach (var d in hub.Root.GetDirectories("2026*"))      Console.WriteLine(d.Path);

await foreach (var d in hub.Root.GetDirectoriesAsync())  Console.WriteLine(d.Path);
```

## Walking recursively

The library does not offer a recursive walker out of the box — use a depth-first loop:

```csharp
static IEnumerable<FileEntry> Walk(FileDirectory dir)
{
    foreach (var f in dir.GetFiles()) yield return f;
    foreach (var d in dir.GetDirectories())
        foreach (var f in Walk(d)) yield return f;
}

foreach (var f in Walk(hub.Root))
    Console.WriteLine(f.Path);
```

## ItemExists

Returns true if a file **or** a directory with the given name exists in this directory.

```csharp
if (hub.Root.ItemExists("report.pdf"))
    hub.Root.OpenFile("report.pdf").Delete();

if (await hub.Root.ItemExistsAsync("logs", cancellationToken))
    await hub.Root.OpenDirectoryAsync("logs", cancellationToken);
```

## Deleting

```csharp
// Delete this directory (recursive)
hub.Root.OpenDirectory("old").Delete();

// Delete a specific child by name (file or directory)
hub.Root.Delete("report.pdf");
hub.Root.Delete("logs");         // recursive

// Safe variant
hub.Root.DeleteIfExists("maybe.txt");

// Async
await (await hub.Root.OpenDirectoryAsync("old", ct)).DeleteAsync(ct);
await hub.Root.DeleteAsync("report.pdf", ct);
await hub.Root.DeleteIfExistsAsync("maybe.txt", ct);
```

`Delete(name)` throws `FileNotFoundException` when the name is absent; `DeleteIfExists` swallows that case.

## Renaming

```csharp
var logs = hub.Root.OpenDirectory("logs");
logs.Rename("logs-archive");

await logs.RenameAsync("logs-archive", cancellationToken);
```

## Moving / copying directories

```csharp
var src = hub.Root.OpenDirectory("logs");
var dst = hub.Root.OpenDirectory("backup", createIfNotExists: true);

src.MoveTo(dst, "logs-2026");
src.CopyTo(dst, "logs-snapshot");

await src.MoveToAsync(dst, "logs-2026", cancellationToken);
await src.CopyToAsync(dst, "logs-snapshot", cancellationToken);
```

For Local and Memory, the move is implemented as `Copy + Delete`. For OCI, child objects are re-keyed on the server.

## Cross-driver copy

Because `CopyTo` calls into the public API, it works regardless of source/destination type:

```csharp
var local = new LocalFileHub(@"C:\data").Root;
var mem   = new MemoryFileHub().Root;

local.OpenDirectory("reports").CopyTo(mem, "reports"); // disk → memory
```

## Sandbox guarantees

Every name you pass to `CreateFile`, `OpenFile`, `CreateDirectory`, etc. is validated by `ValidateName` (no invalid characters) and — for drivers with a real root path — resolved through `ResolveSafePath`. Paths that escape the root throw `FileHubException`. See [Sandbox and Path Security](Sandbox-and-Path-Security).

## Cancellation

Every async method accepts a `CancellationToken`. Drivers throw `OperationCanceledException` when it fires.

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
await foreach (var f in hub.Root.GetFilesAsync("*.log", cancellationToken: cts.Token))
    Console.WriteLine(f.Name);
```
