# Quick Start

A tour of the API in one page. Every snippet runs against the `LocalFileHub`, but works identically on any other driver.

## 1. Create a hub

```csharp
using FileHub.Local;

var hub = new LocalFileHub(@"C:\data");
// "C:\data" is the sandbox root. Nothing outside is reachable.
```

`hub.Root` is a `FileDirectory`. It is the only entry point — every file, every subdirectory, every listing comes from walking this root.

## 2. Write a file

```csharp
var file = hub.Root.CreateFile("hello.txt");
file.SetText("Hello, world!");
```

Write binary content:

```csharp
var bin = hub.Root.CreateFile("payload.dat");
bin.SetBytes(new byte[] { 0x01, 0x02, 0x03 });
```

Or stream:

```csharp
using var write = hub.Root.CreateFile("big.log").GetWriteStream();
await write.WriteAsync(buffer);
```

## 3. Read a file

```csharp
var file = hub.Root.OpenFile("hello.txt");

string text  = file.ReadAllText();
byte[] bytes = file.ReadAllBytes();

using var stream = file.GetReadStream();
```

`OpenFile` throws `FileNotFoundException` if missing. Use `TryOpenFile` for a non-throwing variant:

```csharp
if (hub.Root.TryOpenFile("maybe.txt", out var file))
    Console.WriteLine(file.ReadAllText());
```

Or open-or-create in one call:

```csharp
var file = hub.Root.OpenFile("config.json", createIfNotExists: true);
```

## 4. List files and subdirectories

```csharp
foreach (var f in hub.Root.GetFiles())
    Console.WriteLine(f.Name);

foreach (var f in hub.Root.GetFiles("*.log"))
    Console.WriteLine($"{f.Name}: {f.Length} bytes");

foreach (var d in hub.Root.GetDirectories())
    Console.WriteLine(d.Path);
```

On `net8.0`, the async versions yield one item at a time:

```csharp
await foreach (var f in hub.Root.GetFilesAsync("*.log"))
    Console.WriteLine(f.Name);
```

## 5. Subdirectories

```csharp
var logs    = hub.Root.CreateDirectory("logs");
var archive = logs.CreateDirectory("2026");

var log = archive.CreateFile("app.log");
log.SetText("log entry");
```

Open-or-create the same way:

```csharp
var uploads = hub.Root.OpenDirectory("uploads", createIfNotExists: true);
```

## 6. Rename, move, copy

```csharp
var file = hub.Root.OpenFile("report.pdf");

file.Rename("report-final.pdf");

var archive = hub.Root.CreateDirectory("archive");
file.MoveTo(archive, "report-final.pdf");

var copy = file.CopyTo("report-final-backup.pdf"); // same directory
var copy2 = file.CopyTo(archive, "report-final-v2.pdf"); // other directory
```

Directories support the same operations:

```csharp
var logs = hub.Root.OpenDirectory("logs");
logs.Rename("logs-archive");
logs.MoveTo(hub.Root.OpenDirectory("backup", createIfNotExists: true), "logs-archive");
logs.CopyTo(hub.Root, "logs-copy");
```

## 7. Delete

```csharp
hub.Root.OpenFile("obsolete.txt").Delete();

hub.Root.Delete("stale.txt"); // by name
hub.Root.DeleteIfExists("maybe.txt"); // no exception if absent

hub.Root.OpenDirectory("old").Delete(); // recursive
```

## 8. Async everywhere

Every sync method has an async sibling that takes an optional `CancellationToken`:

```csharp
var file = await hub.Root.CreateFileAsync("data.json");
await file.SetTextAsync("{\"ok\":true}");

string json = await file.ReadAllTextAsync();

await file.DeleteAsync();
```

Details in [Async and Sync](Async-and-Sync).

## 9. Read-only wrapping

```csharp
var config = hub.Root.OpenDirectory("config");
var ro = config.AsReadOnly();

var settings = ro.OpenFile("settings.json");
string json = settings.ReadAllText(); // OK

ro.CreateFile("new.txt");          // FileHubException
settings.SetText("changed");       // FileHubException
```

Details in [Read-Only Mode](Read-Only-Mode).

## 10. Sandbox protection

```csharp
hub.Root.CreateFile("file.txt");           // OK
hub.Root.OpenDirectory("subfolder");       // OK

hub.Root.OpenDirectory("../../Windows");   // FileHubException (".." is blocked)
hub.Root.CreateFile("../escape.txt");      // ArgumentException ("/" is not a valid file name char)
```

Details in [Sandbox and Path Security](Sandbox-and-Path-Security).

## 11. Swap drivers without touching consumer code

```csharp
IFileHub hub = environment == "test"
    ? new MemoryFileHub()
    : new LocalFileHub(@"C:\data");

// Any function that accepts IFileHub or FileDirectory works with both.
void WriteReport(FileDirectory dir, string content)
{
    var file = dir.CreateFile("report.txt");
    file.SetText(content);
}

WriteReport(hub.Root, "first report");
```

## Next

- [FileDirectory](API-FileDirectory) and [FileEntry](API-FileEntry) — full method reference
- [Driver-Local](Driver-Local), [Driver-Memory](Driver-Memory), [Driver-Oracle-Object-Storage](Driver-Oracle-Object-Storage)
