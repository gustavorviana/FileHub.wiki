# Async and Sync

Every operation has a sync form and an async form on the same class. The pattern is modeled on `Stream.Read` / `Stream.ReadAsync` — there is no separate `IAsyncFileHub` to learn, just pick the shape that fits the caller.

## The rule

> Async is the source of truth. Sync delegates to async when it matters.

For in-process drivers (`Local`, `Memory`), an async call is essentially a wrapped sync call, so there is no performance reason to prefer one over the other. For cloud drivers (`OracleObjectStorage`), async is a real non-blocking I/O call, and the sync sibling is implemented as `asyncCall.GetAwaiter().GetResult()`.

## Pairing

| Sync | Async |
|---|---|
| `CreateFile(name)` | `CreateFileAsync(name, ct)` |
| `CreateFile(name, overwrite)` | `CreateFileAsync(name, overwrite, ct)` |
| `OpenFile(name)` | `OpenFileAsync(name, ct)` |
| `OpenFile(name, createIfNotExists)` | `OpenFileAsync(name, createIfNotExists, ct)` |
| `TryOpenFile(name, out file)` | no async equivalent — patterns below |
| `CreateDirectory(name)` | `CreateDirectoryAsync(name, ct)` |
| `OpenDirectory(name)` | `OpenDirectoryAsync(name, ct)` |
| `OpenDirectory(name, createIfNotExists)` | `OpenDirectoryAsync(name, createIfNotExists, ct)` |
| `TryOpenDirectory(name, out dir)` | no async equivalent — patterns below |
| `ItemExists(name)` | `ItemExistsAsync(name, ct)` |
| `GetFiles(pattern, offset, limit)` | `GetFilesAsync(pattern, offset, limit, ct)` |
| `GetDirectories(pattern)` | `GetDirectoriesAsync(pattern, ct)` |
| `Delete()` | `DeleteAsync(ct)` |
| `Delete(name)` | `DeleteAsync(name, ct)` |
| `DeleteIfExists(name)` | `DeleteIfExistsAsync(name, ct)` |
| `Rename(newName)` | `RenameAsync(newName, ct)` |
| `MoveTo(dir, name)` | `MoveToAsync(dir, name, ct)` |
| `CopyTo(name)` / `CopyTo(dir, name)` | `CopyToAsync(name, ct)` / `CopyToAsync(dir, name, ct)` |
| `GetReadStream()` | `GetReadStreamAsync(ct)` |
| `GetWriteStream()` | `GetWriteStreamAsync(ct)` |
| `ReadAllText()` / `ReadAllText(enc)` | `ReadAllTextAsync(ct)` / `ReadAllTextAsync(enc, ct)` |
| `ReadAllBytes()` | `ReadAllBytesAsync(ct)` |
| `SetText(content, enc)` | `SetTextAsync(content, enc, ct)` |
| `SetBytes(buffer)` | `SetBytesAsync(buffer, ct)` |
| `CopyToStream(dest)` | `CopyToStreamAsync(dest, ct)` |
| `SetLastWriteTime(date)` | `SetLastWriteTimeAsync(date, ct)` |
| `Exists()` | `ExistsAsync(ct)` |

## Streaming listing on net8.0

```csharp
await foreach (var file in hub.Root.GetFilesAsync("*.log", cancellationToken: ct))
    Console.WriteLine(file.Name);
```

On `netstandard2.0`, the same method returns `Task<IEnumerable<FileEntry>>`:

```csharp
var files = await hub.Root.GetFilesAsync("*.log", cancellationToken: ct);
foreach (var file in files)
    Console.WriteLine(file.Name);
```

## Cancellation

Every async method takes an optional `CancellationToken`. Drivers throw `OperationCanceledException` if the token fires.

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

try
{
    var text = await file.ReadAllTextAsync(cts.Token);
}
catch (OperationCanceledException)
{
    // handle timeout
}
```

## Replacing `TryOpen` in async code

Both `TryOpenFile` and `TryOpenDirectory` are sync-only. In async code, you have two options:

### 1. `OpenFileAsync(name, createIfNotExists: true)` — when you do want to create

```csharp
var file = await hub.Root.OpenFileAsync("config.json", createIfNotExists: true, ct);
```

### 2. `ItemExistsAsync` + `OpenFileAsync` — when you just want to check

```csharp
if (await hub.Root.ItemExistsAsync("config.json", ct))
{
    var file = await hub.Root.OpenFileAsync("config.json", ct);
    // ...
}
```

## Mixing sync and async

You can freely mix shapes, as long as you do not deadlock on sync-over-async in UI frameworks. When in doubt, stay on one rail:

```csharp
// Pure async path (cloud-safe)
var file = await hub.Root.CreateFileAsync("report.json", ct);
await file.SetTextAsync(JsonSerializer.Serialize(payload), cancellationToken: ct);

// Pure sync path (console, local-only)
var file = hub.Root.CreateFile("report.json");
file.SetText(JsonSerializer.Serialize(payload));
```

## Driver override points

When writing a custom driver:

- Override the sync abstracts and let the base async virtuals wrap them — fine for in-process drivers
- Override both rails when the underlying API is async — the `OracleObjectStorage` driver does this, and has its sync methods call `...Async().GetAwaiter().GetResult()` to avoid duplication

See [Custom Drivers](Custom-Drivers).
