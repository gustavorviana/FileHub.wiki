# Writing a Custom Driver

Any storage backend — S3, Azure Blob, SFTP, HTTP, a database — can be surfaced through FileHub by deriving from three abstract base classes:

- `FileDirectory`
- `FileEntry`
- `IFileHub` (a factory that produces a root `FileDirectory`)

Optionally implement `IUrlAccessible` on the file class if items have URLs.

## Minimum viable driver

The smallest custom driver is one where the sync abstracts are implemented and async falls back to the base virtuals (which wrap sync on a `Task.FromResult`). Good for in-process backends.

```csharp
using FileHub;

public interface IMyFileHub : IFileHub { }

public class MyFileHub : IMyFileHub
{
    public FileDirectory Root { get; }

    public MyFileHub() => Root = new MyDirectory("root", null);
}

public class MyDirectory : FileDirectory
{
    public override string Path { get; }
    public override FileDirectory Parent { get; }
    public override DateTime CreationTimeUtc { get; } = DateTime.UtcNow;
    public override DateTime LastWriteTimeUtc => CreationTimeUtc;

    public MyDirectory(string name, MyDirectory parent) : base(name, rootPath: null)
    {
        Parent = parent;
        Path = parent == null ? name : System.IO.Path.Combine(parent.Path, name);
    }

    public override bool Exists() => true;
    public override bool ItemExists(string name) => /* ... */;

    public override FileEntry CreateFile(string name)
    {
        ThrowIfReadOnly();
        ValidateName(name);
        /* create the file in your backend */
        return new MyFile(this, name);
    }

    public override bool TryOpenFile(string name, out FileEntry file) { /* ... */ }
    public override IEnumerable<FileEntry> GetFiles(
        string searchPattern = "*",
        FileListOffset offset = default,
        int? limit = null) { /* ... */ }

    public override FileDirectory CreateDirectory(string name) { /* ... */ }
    public override bool TryOpenDirectory(string name, out FileDirectory directory) { /* ... */ }
    public override IEnumerable<FileDirectory> GetDirectories(string searchPattern = "*") { /* ... */ }

    public override void Delete() { ThrowIfReadOnly(); /* ... */ }
    public override void Delete(string name) { ThrowIfReadOnly(); /* ... */ }
    public override FileDirectory Rename(string newName) { ThrowIfReadOnly(); /* ... */ }
    public override FileDirectory MoveTo(FileDirectory dir, string name) { ThrowIfReadOnly(); /* ... */ }
    public override FileDirectory CopyTo(FileDirectory dir, string name) { /* ... */ }
    public override void SetLastWriteTime(DateTime date) { ThrowIfReadOnly(); /* ... */ }
}

public class MyFile : FileEntry
{
    public override string Path => System.IO.Path.Combine(Parent.Path, Name);
    public override FileDirectory Parent { get; }
    public override long Length => /* ... */;
    public override DateTime CreationTimeUtc => /* ... */;
    public override DateTime LastWriteTimeUtc => /* ... */;

    public MyFile(FileDirectory parent, string name) : base(name) => Parent = parent;

    public override bool Exists() => /* ... */;

    public override Stream GetReadStream() { /* ... */ }
    public override Stream GetWriteStream() { ThrowIfReadOnly(); /* ... */ }

    public override void Delete() { ThrowIfReadOnly(); /* ... */ }
    public override FileEntry Rename(string newName) { ThrowIfReadOnly(); /* ... */ }
    public override FileEntry MoveTo(FileDirectory dir, string name) { ThrowIfReadOnly(); /* ... */ }
    public override void SetLastWriteTime(DateTime date) { ThrowIfReadOnly(); /* ... */ }
}
```

## Rules to follow

1. **Call `ThrowIfReadOnly()` first on every write.** This is how the `AsReadOnly()` wrapper works — the base class flips a flag, and you honor it at the entry of each mutating method.
2. **Call `ValidateName(name)` before using caller-supplied leaf names.** Rejects `null`, empty, and invalid path characters.
3. **Enforce the sandbox.** If your driver exposes a real addressable namespace (disk path, URL, object key), resolve paths through `ResolveSafePath` / `EnsureWithinRoot` or equivalent. Never trust raw caller input to stay inside the root.
4. **Do not leak SDK types.** If you wrap an external SDK, keep its types inside the driver and expose only the three FileHub base types (+ `FileHubException`) to consumers. Wrap SDK exceptions into `FileHubException` when they represent I/O failure.
5. **Ship a marker interface.** `public interface IMyDriverFileHub : IFileHub { }` — lets DI consumers bind to your driver without widening to `IFileHub`.

## Override async when the backend is async

For cloud drivers, the sync rail should delegate to the async rail (not duplicate it). Do not implement both independently.

```csharp
public override void Delete() => DeleteAsync().GetAwaiter().GetResult();

public override async Task DeleteAsync(CancellationToken cancellationToken = default)
{
    ThrowIfReadOnly();
    await client.DeleteAsync(Key, cancellationToken).ConfigureAwait(false);
}
```

This matches the pattern used by the Oracle Object Storage driver and keeps the two rails in lockstep.

## Implement IUrlAccessible when applicable

If items can be served over HTTP, implement [IUrlAccessible](API-IUrlAccessible) on your `FileEntry`:

```csharp
public class MyFile : FileEntry, IUrlAccessible
{
    public bool IsPublic => /* ... */;

    public Uri GetPublicUrl() =>
        IsPublic
            ? new Uri($"https://cdn.example.com/{Path}")
            : throw new InvalidOperationException("Not public.");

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

## Abstracting the backend SDK for tests

Define an internal interface that covers the operations your driver needs; depend only on that interface from `MyDirectory` / `MyFile`; implement it once with the real SDK and once with an in-memory fake for unit tests. The Oracle Object Storage driver does exactly this with `IOciClient`.

```csharp
internal interface IMyBackendClient
{
    Task<Stream> GetAsync(string key, CancellationToken ct);
    Task PutAsync(string key, Stream body, CancellationToken ct);
    Task DeleteAsync(string key, CancellationToken ct);
    /* ... */
}
```

## DI registration for a custom driver

Your package consumers can use the standard helpers:

```csharp
services.AddFileHub<IMyFileHub>(sp => new MyFileHub(config));

// Multiple hubs keyed by name
services.AddNamedFileHubs(builder =>
{
    builder.Register("primary",   new MyFileHub(primaryConfig));
    builder.Register("secondary", new MyFileHub(secondaryConfig));
});
```

No work is required on the custom driver side — the DI package is driver-agnostic.

## Checklist

- [ ] `MyFileHub : IMyFileHub : IFileHub` with a `Root` directory
- [ ] `MyDirectory : FileDirectory` with all abstracts overridden
- [ ] `MyFile : FileEntry` with all abstracts overridden
- [ ] `ThrowIfReadOnly()` on every mutation
- [ ] `ValidateName(name)` on every caller-supplied leaf name
- [ ] Sandbox enforcement on paths (if the backend has a path/key namespace)
- [ ] SDK types/exceptions never leak — wrap in `FileHubException` when surfacing as I/O errors
- [ ] Optional: override async rail if the backend is network-bound
- [ ] Optional: implement `IUrlAccessible` on the file class
- [ ] Optional: `Dispose()` overridden to release unmanaged resources
