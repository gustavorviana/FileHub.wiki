# API: FileHubException

```csharp
namespace FileHub;

public class FileHubException : IOException
{
    public FileHubException(string message);
    public FileHubException(string message, Exception innerException);
}
```

The single domain-specific exception the library throws. It extends `System.IO.IOException` so callers that already handle `IOException` catch it for free.

## When is it thrown?

- **Sandbox violation** — a path resolves outside the hub's root:
  ```
  Access denied: path "C:\Windows\System32" is outside the root directory.
  ```
- **Read-only writes** — any write on an entry whose `IsReadOnly` is true:
  ```
  This item is read-only.
  ```
- **Driver-specific I/O failures** that should look like an I/O problem to the caller (wrapped from the underlying SDK). Drivers decide what to surface this way.

## What is NOT wrapped

The library still uses BCL exceptions where they are already the idiomatic choice:

| Condition | Exception |
|---|---|
| File missing and not creating | `FileNotFoundException` |
| Directory missing | `DirectoryNotFoundException` |
| `null`/empty name | `ArgumentException` / `ArgumentNullException` |
| Invalid cancellation | `OperationCanceledException` |
| Invalid `TimeSpan` on signed URL | `ArgumentOutOfRangeException` |
| Stream re-open on OCI while another is live | `InvalidOperationException` |

## Usage

### Catching it specifically

```csharp
try
{
    hub.Root.OpenDirectory("../escape");
}
catch (FileHubException ex)
{
    logger.LogWarning(ex, "Blocked path traversal attempt");
    return BadRequest();
}
```

### Catching it as IOException

Any code that already has a generic I/O handler works:

```csharp
try
{
    hub.Root.CreateFile("report.pdf").SetText(body);
}
catch (IOException ex) // matches FileHubException too
{
    logger.LogError(ex, "Could not write report");
}
```

### Wrapping driver failures

Driver authors writing their own backend should throw `FileHubException` for errors that fit the "I/O problem" shape — e.g. a cloud backend returning an unexpected status code. See [Custom Drivers](Custom-Drivers).

```csharp
try
{
    await client.DeleteObjectAsync(objectName, ct);
}
catch (HttpRequestException ex)
{
    throw new FileHubException($"Failed to delete \"{objectName}\".", ex);
}
```
