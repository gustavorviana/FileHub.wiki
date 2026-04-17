# Driver: Memory (in-process)

Stores files and directories in process memory using `Dictionary<string, ...>` + `MemoryStream`. Ships in the core `FileHub` package. Mainly useful for unit tests.

```csharp
using FileHub.Memory;

var hub = new MemoryFileHub();
```

## Constructors

### `MemoryFileHub(string rootName = "root")`

```csharp
var hub = new MemoryFileHub();        // Root.Name = "root", Root.Path = "root"
var hub = new MemoryFileHub("mnt");   // Root.Name = "mnt"
```

The root exists from the moment the hub is created. No path is written anywhere.

## Interface

```csharp
public interface IMemoryFileHub : IFileHub { }
public class MemoryFileHub : IMemoryFileHub { ... }
```

## Swap in for tests

Production code depending on `IFileHub` (or any driver contract) works unchanged when given a `MemoryFileHub`:

```csharp
public class ReportService(IFileHub hub) { ... }

// in a test
var hub = new MemoryFileHub();
var service = new ReportService(hub);
service.Save("report.pdf", body);

// assert on the in-memory state
var written = hub.Root.OpenFile("report.pdf").ReadAllText();
Assert.Equal(body, written);
```

## Everything you can do

The public API is identical to every other driver — see [FileDirectory](API-FileDirectory) and [FileEntry](API-FileEntry) for the full surface. Below is the Memory-specific behavior.

```csharp
var hub = new MemoryFileHub("fs");

var settings = hub.Root.CreateFile("settings.json");
settings.SetText("{\"env\":\"test\"}");

Console.WriteLine(settings.Path);   // "fs/settings.json"  (or "fs\settings.json" on Windows)

var logs = hub.Root.CreateDirectory("logs");
logs.CreateFile("app.log").SetText("boot");

foreach (var f in hub.Root.GetFiles("*.json"))
    Console.WriteLine(f.Name);

// All async methods available — execute synchronously under the hood
var async = await hub.Root.CreateFileAsync("async.txt", ct);
await async.SetTextAsync("hi", cancellationToken: ct);
```

## Name matching (wildcards)

`GetFiles` / `GetDirectories` support:

| Pattern | Behavior |
|---|---|
| `*` or `*.*` | everything |
| `*suffix` | ends-with, case-insensitive |
| `prefix*` | starts-with, case-insensitive |
| exact name | returns only items whose name matches exactly |

```csharp
hub.Root.GetFiles("*.log");    // ends-with ".log"
hub.Root.GetFiles("app*");     // starts-with "app"
hub.Root.GetFiles("report.pdf"); // exact match
```

(Contrast with the Local driver, which forwards the pattern to `DirectoryInfo.GetFiles` and therefore supports full Windows globbing.)

## State lifecycle

- Everything lives in process memory. Nothing is persisted.
- Two `MemoryFileHub` instances are independent — no shared state.
- Deleting a directory **clears** its collections and disposes the backing object. Existing `FileEntry` / `FileDirectory` references held by callers still exist in memory but `Exists()` returns `false`.
- `Rename` on a directory disposes the old `MemoryDirectory` instance and returns a new one. Hold on to the returned reference.

```csharp
var logs = hub.Root.CreateDirectory("logs");
var renamed = logs.Rename("logs-v2");

renamed.Exists(); // true
logs.Exists();    // false  ← old instance is dead
```

## Stream semantics

`MemoryFile` uses a private per-file `MemoryStream` shared between reads and writes, wrapped in `NonDisposableMemoryStream` so disposing a returned stream does not destroy the file's storage. It also tracks concurrent open streams:

- While a write stream is open, no other stream (read or write) can be opened — attempts throw
- Multiple concurrent read streams are permitted

```csharp
var f = hub.Root.CreateFile("a.txt");
using (var w = f.GetWriteStream())
{
    w.Write(bytes, 0, bytes.Length);
    // f.GetReadStream() here would throw — write lock held
}

// After the write stream is disposed, reads are allowed again:
using (var r = f.GetReadStream()) { ... }
```

## What it does NOT implement

- `IUrlAccessible` — in-process only, no URL
- Real last-write-time persistence — `SetLastWriteTime` on a directory is a no-op (files do store it)
