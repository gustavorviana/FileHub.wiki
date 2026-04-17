# Driver: Local (disk)

Wraps `System.IO.File` / `System.IO.Directory`. Ships in the core `FileHub` package.

```csharp
using FileHub.Local;

var hub = new LocalFileHub(@"C:\data");
```

## Constructors

### `LocalFileHub(string rootPath)`

```csharp
var hub = new LocalFileHub(@"C:\data");

// Relative paths are resolved against the current working directory:
var hub = new LocalFileHub("data");

// "~" resolves against AppDomain.CurrentDomain.BaseDirectory:
var hub = new LocalFileHub("~/app-data");
// => <BaseDirectory>/app-data
```

The root directory is created automatically if it does not exist.

### `LocalFileHub(string rootPath, Func<string, string> pathResolver)`

Supply a custom resolver to map the passed-in path to a physical path:

```csharp
var hub = new LocalFileHub("data", path =>
    Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
        "MyApp",
        path));

// "data" → "C:\Users\<user>\AppData\Local\MyApp\data"
```

Useful for XDG / per-user / per-tenant roots without embedding logic in the hub itself.

## Interface

```csharp
public interface ILocalFileHub : IFileHub { }

public class LocalFileHub : ILocalFileHub { ... }
```

Inject `ILocalFileHub` when you want to bind to the local driver specifically; `IFileHub` when backend-agnostic.

## Sandbox and path traversal

Every relative path passed to `CreateFile`, `OpenFile`, `CreateDirectory`, etc. is resolved to an absolute path and checked against the root. Anything outside throws `FileHubException`:

```csharp
var hub = new LocalFileHub(@"C:\data");

hub.Root.CreateFile("file.txt");             // OK
hub.Root.OpenDirectory("subfolder");         // OK
hub.Root.OpenDirectory("../../Windows");     // FileHubException (".." is blocked)
hub.Root.CreateFile("../escape.txt");        // ArgumentException ("/" is not a valid file name char)
```

More in [Sandbox and Path Security](Sandbox-and-Path-Security).

## Symlinks and reparse points

Windows reparse points — symbolic links, junctions, mount points — are **always skipped** while enumerating directory contents:

```csharp
foreach (var f in hub.Root.GetFiles())     { /* never reparse points */ }
foreach (var d in hub.Root.GetDirectories()) { /* never reparse points */ }
```

The rationale: a symlink inside the sandbox can point anywhere on disk, which would silently defeat the root isolation.

On `net8.0`, the driver additionally calls `FileSystemInfo.ResolveLinkTarget(returnFinalTarget: true)` when resolving a path, so even a symlink that a consumer tries to open by name is rejected if its final target falls outside the root.

## Everything you can do

```csharp
var hub = new LocalFileHub(@"C:\data");

// --- Files ---
var f = hub.Root.CreateFile("a.txt");
var f = hub.Root.CreateFile("a.txt", overwrite: true);
var f = hub.Root.OpenFile("a.txt");
var f = hub.Root.OpenFile("a.txt", createIfNotExists: true);
if (hub.Root.TryOpenFile("a.txt", out var file)) { ... }

foreach (var g in hub.Root.GetFiles("*.log")) { ... }

f.SetText("hi");
f.SetText("hi", Encoding.UTF8);
f.SetBytes(bytes);

string s = f.ReadAllText();
byte[] b = f.ReadAllBytes();

using (var rs = f.GetReadStream()) { ... }
using (var ws = f.GetWriteStream()) { ... }

f.CopyToStream(destination);
f.Rename("b.txt");
f.MoveTo(otherDir, "b.txt");
f.CopyTo("b-copy.txt");
f.CopyTo(otherDir, "b.txt");
f.Delete();
f.SetLastWriteTime(DateTime.UtcNow);

Console.WriteLine(f.Name);
Console.WriteLine(f.Extension);
Console.WriteLine(f.Length);
Console.WriteLine(f.Path);
Console.WriteLine(f.Parent.Path);
Console.WriteLine(f.CreationTimeUtc);
Console.WriteLine(f.LastWriteTimeUtc);

// --- Directories ---
var d = hub.Root.CreateDirectory("logs");
var d = hub.Root.OpenDirectory("logs");
var d = hub.Root.OpenDirectory("logs", createIfNotExists: true);
if (hub.Root.TryOpenDirectory("logs", out var dir)) { ... }

foreach (var sub in hub.Root.GetDirectories("202*")) { ... }

hub.Root.ItemExists("logs");
hub.Root.Delete("logs");
hub.Root.DeleteIfExists("logs");

d.Rename("logs-old");
d.MoveTo(other, "logs");
d.CopyTo(other, "logs-copy");
d.Delete();         // recursive
d.SetLastWriteTime(DateTime.UtcNow);

// --- Async ---
await f.ReadAllTextAsync();
await f.SetTextAsync("hi", cancellationToken: ct);
await hub.Root.CreateFileAsync("a.txt", ct);
await hub.Root.OpenFileAsync("a.txt", createIfNotExists: true, ct);
await foreach (var g in hub.Root.GetFilesAsync("*.log", cancellationToken: ct)) { ... } // net8.0
```

## Performance notes

- `Length`, `CreationTimeUtc`, `LastWriteTimeUtc` call `FileInfo.Refresh()` before returning — repeated reads hit the filesystem each time
- `GetReadStream` opens with `FileShare.Read`; `GetWriteStream` opens with `FileShare.None` and truncates (`FileMode.Create`)
- `Delete()` on a directory is recursive (`Directory.Delete(path, recursive: true)`)
- `MoveTo` on a directory is implemented as `CopyTo + Delete`. If the delete fails, the driver rolls back by deleting the just-created copy, so state stays consistent

## What it does NOT implement

- `IUrlAccessible` — files live on disk, no URL
