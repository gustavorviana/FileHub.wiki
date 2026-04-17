# FileHub Wiki

A .NET library that abstracts file and directory access through a unified API. Install and it works with local files out of the box — no configuration needed. Other storage backends can be plugged in as custom drivers using the same contract.

## Navigation

### Getting Started
- [Installation](Installation)
- [Quick Start](Quick-Start)

### API reference
- [IFileHub](API-IFileHub)
- [FileSystemEntry](API-FileSystemEntry)
- [FileEntry](API-FileEntry)
- [FileDirectory](API-FileDirectory)
- [IUrlAccessible](API-IUrlAccessible)
- [FileHubException](API-FileHubException)

### Drivers
- [Local (disk)](Driver-Local)
- [Memory (in-process)](Driver-Memory)
- [Oracle Object Storage](Driver-Oracle-Object-Storage)
- [Writing a Custom Driver](Custom-Drivers)

### Topics
- [Async and Sync](Async-and-Sync)
- [Listing and Pagination](Listing-And-Pagination)
- [Streams and Encoding](Streams-and-Encoding)
- [Read-Only Mode](Read-Only-Mode)
- [Sandbox and Path Security](Sandbox-and-Path-Security)
- [Dependency Injection](Dependency-Injection)
- [Testing](Testing)

## At a glance

```csharp
using FileHub.Local;

var hub = new LocalFileHub(@"C:\data");

var file = hub.Root.CreateFile("hello.txt");
file.SetText("Hello, world!");

Console.WriteLine(file.ReadAllText());
```

- **Unified API** — same contract for local disk, in-memory, cloud (OCI), or any custom backend
- **Sync + async** on every operation
- **Sandboxed by default** — nothing outside `Root` is reachable
- **Read-only wrapper** — `AsReadOnly()` blocks writes at runtime
- **Multi-target** — `netstandard2.0` + `net8.0` (IAsyncEnumerable on net8)
