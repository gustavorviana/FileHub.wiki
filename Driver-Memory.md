# Driver: Memory (in-process)

In-memory storage backed by `Dictionary<string, ...>` + `MemoryStream`. Ships in the core `FileHub` package. Primary use case: tests.

```csharp
using FileHub.Memory;

var hub = new MemoryFileHub();          // Root.Name = "root"
var hub = new MemoryFileHub("mnt");     // Root.Name = "mnt"
```

The `DirectoryPathMode` overload is accepted for symmetry with cloud drivers but has no practical effect — intermediate directories always materialise in the dictionary hierarchy.

```csharp
var hub = new MemoryFileHub("mnt", DirectoryPathMode.Direct);  // same as default
```

## Interface

```csharp
public interface IMemoryFileHub : IFileHub { }
public class    MemoryFileHub : IMemoryFileHub { ... }
```

## Swap in for tests

```csharp
public class ReportService(IFileHub hub) { ... }

// in a test
var hub = new MemoryFileHub();
var svc = new ReportService(hub);
svc.Save("report.pdf", body);

Assert.Equal(body, hub.Root.OpenFile("report.pdf").ReadAllText());
```

More patterns: [Testing](Testing).

## Name matching

`GetFiles` / `GetDirectories` understand:

| Pattern | Behaviour |
|---|---|
| `*`, `*.*` | everything |
| `*suffix` | ends-with (case-insensitive) |
| `prefix*` | starts-with (case-insensitive) |
| `name` (exact) | strict equality |

Local uses `DirectoryInfo.GetFiles` globbing — more expressive, but different. Write tests to match the driver you ship against.

## Existence probes

`FileExists(name)` and `DirectoryExists(name)` are simple dictionary lookups.

## Nested paths in `CreateFile` / `OpenFile` / `TryOpenFile`

`CreateFile("a/b/c.txt")` (and `OpenFile` / `TryOpenFile`) creates the file at the nested location, auto-creating the intermediate `MemoryDirectory` instances. Both `/` and `\` separators work; `..` is rejected with `FileHubException`.

```csharp
hub.Root.CreateFile("reports/2026/q1.pdf").SetText("...");
```

## Stream semantics

`MemoryFile` shares one `MemoryStream` between reads and writes, wrapped so callers' `Dispose` doesn't destroy the storage. Concurrent-access rules:

- While a write stream is open, no other stream can be opened (throws).
- Multiple concurrent read streams are allowed.

```csharp
var f = hub.Root.CreateFile("a.txt");
using (var w = f.GetWriteStream())
{
    w.Write(bytes, 0, bytes.Length);
    // f.GetReadStream() here would throw — write lock held
}
using (var r = f.GetReadStream()) { /* ok */ }
```

## Lifecycle notes

- Everything lives in process memory; nothing persists. Two hubs are independent.
- `Delete()` clears collections and disposes the backing object — callers holding the old reference will see `Exists()` return `false`.
- `Rename` on a directory disposes the old instance and returns a new one. Keep the returned reference.

## Does not implement

- `IUrlAccessible` — in-process only, no URL.
