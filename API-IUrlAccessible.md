# API: IUrlAccessible

Optional interface a `FileEntry` can implement when the file is reachable through a URL. Consumer code type-tests for it to produce download links without knowing which driver is behind the file.

```csharp
namespace FileHub;

public interface IUrlAccessible
{
    bool IsPublic { get; }

    Uri GetPublicUrl();
    Uri GetSignedUrl(TimeSpan expiresIn);
    Task<Uri> GetSignedUrlAsync(TimeSpan expiresIn, CancellationToken cancellationToken = default);
}
```

## Who implements it

| Driver | Implements `IUrlAccessible`? |
|---|---|
| `LocalFile` (Local) | No — files live on disk, not behind a URL |
| `MemoryFile` (Memory) | No — in-process only |
| `OracleObjectStorageFile` | Yes |

Custom drivers may opt in when appropriate.

## Usage

### Detect and use at the call site

```csharp
var file = hub.Root.OpenFile("report.pdf");

if (file is IUrlAccessible urlFile)
{
    Uri link = urlFile.IsPublic
        ? urlFile.GetPublicUrl()
        : urlFile.GetSignedUrl(TimeSpan.FromMinutes(15));

    return Redirect(link.ToString());
}
return PhysicalFile(file.Path, "application/pdf");
```

### Async variant (avoid `GetAwaiter().GetResult()`)

Drivers that hit the network when signing URLs override `GetSignedUrlAsync`. Prefer the async call in server code:

```csharp
if (file is IUrlAccessible urlFile)
{
    var link = await urlFile.GetSignedUrlAsync(TimeSpan.FromMinutes(15), cancellationToken);
    return Redirect(link.ToString());
}
```

## Members

### `IsPublic`

True when the backend exposes the item to anonymous HTTP. For Oracle, this is derived from bucket `PublicAccessType`:

- `ObjectRead` → `IsPublic = true`
- `ObjectReadWithoutList` → `IsPublic = true`
- `NoPublicAccess` → `IsPublic = false`

### `GetPublicUrl()`

Returns the permanent URL. Throws `InvalidOperationException` if `IsPublic == false`.

```csharp
if (urlFile.IsPublic)
    var permanent = urlFile.GetPublicUrl();
```

For OCI, this is:

```
https://objectstorage.{region}.oraclecloud.com/n/{namespace}/b/{bucket}/o/{encoded-object-name}
```

### `GetSignedUrl(TimeSpan expiresIn)`

Returns a time-limited URL. Works for both public and private items. Throws `ArgumentOutOfRangeException` if `expiresIn` is not positive.

```csharp
var link = urlFile.GetSignedUrl(TimeSpan.FromMinutes(15));
```

For OCI, this creates a pre-authenticated request (PAR) on the object and returns the full signed URL.

### `GetSignedUrlAsync(TimeSpan, CancellationToken)`

Async version. Drivers that make an HTTP call to generate the URL should override this.

## Example: serving files from an ASP.NET Core controller

```csharp
[HttpGet("/files/{name}")]
public async Task<IActionResult> Get(string name, CancellationToken ct)
{
    var file = hub.Root.OpenFile(name);

    // If URL-accessible, redirect so the browser fetches directly from storage
    if (file is IUrlAccessible url)
    {
        var link = await url.GetSignedUrlAsync(TimeSpan.FromMinutes(10), ct);
        return Redirect(link.ToString());
    }

    // Otherwise stream through the API process
    var stream = await file.GetReadStreamAsync(ct);
    return File(stream, "application/octet-stream", file.Name);
}
```

## Implementing IUrlAccessible in a custom driver

```csharp
public class MyFile : FileEntry, IUrlAccessible
{
    // ...

    public bool IsPublic => /* your rule */;

    public Uri GetPublicUrl() =>
        IsPublic ? new Uri($"https://cdn.example.com/{Path}")
                 : throw new InvalidOperationException("File is not public.");

    public Uri GetSignedUrl(TimeSpan expiresIn)
        => GetSignedUrlAsync(expiresIn).GetAwaiter().GetResult();

    public async Task<Uri> GetSignedUrlAsync(TimeSpan expiresIn, CancellationToken ct = default)
    {
        if (expiresIn <= TimeSpan.Zero)
            throw new ArgumentOutOfRangeException(nameof(expiresIn));

        var signed = await signer.SignAsync(Path, expiresIn, ct);
        return signed;
    }
}
```
