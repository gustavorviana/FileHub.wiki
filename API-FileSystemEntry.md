# API: FileSystemEntry

Abstract base for [FileEntry](API-FileEntry) and [FileDirectory](API-FileDirectory). Holds everything common to files and directories: name, path, read-only flag, timestamps, existence checks, disposal, and the `ThrowIfReadOnly` / `ValidateName` helpers used by drivers.

```csharp
namespace FileHub;

public abstract class FileSystemEntry : IDisposable
{
    public abstract string   Path              { get; }
    public          string   Name              { get; protected set; }
    public          bool     IsReadOnly        { get; protected set; }
    public abstract DateTime CreationTimeUtc   { get; }
    public abstract DateTime LastWriteTimeUtc  { get; }

    public abstract bool Exists();
    public virtual Task<bool> ExistsAsync(CancellationToken cancellationToken = default);

    protected void ThrowIfReadOnly();
    protected static void ValidateName(string name);

    public virtual void Dispose();
}
```

## Members

### `Path`

Absolute path in whatever namespace the driver uses. For the local driver it is a `C:\...` or `/home/...` path; for Memory it is a virtual path built from `name` components; for Oracle Object Storage it is a `/`-rooted display path built from the object prefix.

```csharp
var file = hub.Root.CreateFile("a.txt");
Console.WriteLine(file.Path); // "C:\data\a.txt" on Local
```

### `Name`

Leaf name (no separators).

```csharp
var file = hub.Root.CreateDirectory("logs").CreateFile("app.log");
Console.WriteLine(file.Name); // "app.log"
```

### `IsReadOnly`

When true, every write operation calls `ThrowIfReadOnly()` and throws `FileHubException`.

```csharp
if (!file.IsReadOnly) file.Delete();
```

Use `.AsReadOnly()` to wrap an existing entry as read-only. See [Read-Only Mode](Read-Only-Mode).

### `CreationTimeUtc` / `LastWriteTimeUtc`

UTC timestamps. Drivers refresh these lazily — reading them may perform I/O.

```csharp
var file = hub.Root.OpenFile("report.pdf");
Console.WriteLine($"Last modified: {file.LastWriteTimeUtc:O}");
```

Memory driver keeps them fully in process memory; Local calls `FileInfo.Refresh`; OCI calls `HeadObject`.

### `Exists()` / `ExistsAsync(CancellationToken)`

Whether the entry currently exists in the backing store.

```csharp
if (!file.Exists()) return;
if (!await file.ExistsAsync(cancellationToken)) return;
```

Note that a `FileEntry` or `FileDirectory` **object** can outlive the backing item — after a `Delete()` the object still exists in memory but `Exists()` returns `false`.

### `ThrowIfReadOnly()` (protected)

Driver authors call this at the start of every write operation. Example:

```csharp
public override void Delete()
{
    ThrowIfReadOnly();
    File.Delete(Path);
}
```

### `ValidateName(string)` (protected static)

Rejects null/empty names and names containing any character in `Path.GetInvalidFileNameChars()`. Used by drivers before touching a file-system API with a user-supplied leaf name.

### `Dispose()`

Sets the protected `Disposed` flag. Drivers override when they hold unmanaged or pooled resources.

```csharp
using var file = hub.Root.OpenFile("data.txt"); // disposed at scope exit
```

## Typical usage

`FileSystemEntry` itself is rarely referenced by consumer code; you work with `FileEntry` and `FileDirectory`. It is useful when writing helpers that accept either:

```csharp
void PrintName(FileSystemEntry entry) => Console.WriteLine(entry.Name);

PrintName(hub.Root);
PrintName(hub.Root.OpenFile("a.txt"));
```
