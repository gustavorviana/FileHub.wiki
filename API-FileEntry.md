# API: FileEntry

Represents a single file. Inherits [FileSystemEntry](API-FileSystemEntry). Concrete implementations: `LocalFile`, `MemoryFile`, `OracleObjectStorageFile`.

## Members

```csharp
public abstract class FileEntry : FileSystemEntry
{
    public virtual  string         Extension { get; }  // "." + extension
    public abstract long           Length    { get; }
    public abstract FileDirectory  Parent    { get; }

    // --- abstract sync ---
    public abstract Stream GetReadStream();
    public abstract Stream GetWriteStream();
    public abstract void   Delete();
    public abstract FileEntry Rename(string newName);
    public abstract FileEntry MoveTo(FileDirectory directory, string name);
    public abstract void   SetLastWriteTime(DateTime date);

    // --- sync convenience ---
    public string ReadAllText();
    public string ReadAllText(Encoding encoding);
    public byte[] ReadAllBytes();
    public void   SetText(string content, Encoding encoding = null);
    public void   SetBytes(byte[] buffer);
    public void   CopyToStream(Stream destination);
    public virtual FileEntry CopyTo(string newName);
    public virtual FileEntry CopyTo(FileDirectory directory, string name);

    // --- async (every sync has a CT-accepting sibling) ---
    public virtual Task<Stream>   GetReadStreamAsync(CancellationToken ct = default);
    public virtual Task<Stream>   GetWriteStreamAsync(CancellationToken ct = default);
    public virtual Task<string>   ReadAllTextAsync(CancellationToken ct = default);
    public virtual Task<string>   ReadAllTextAsync(Encoding encoding, CancellationToken ct = default);
    public virtual Task<byte[]>   ReadAllBytesAsync(CancellationToken ct = default);
    public virtual Task           SetTextAsync(string content, Encoding encoding = null, CancellationToken ct = default);
    public virtual Task           SetBytesAsync(byte[] buffer, CancellationToken ct = default);
    public virtual Task           CopyToStreamAsync(Stream destination, CancellationToken ct = default);
    public virtual Task           DeleteAsync(CancellationToken ct = default);
    public virtual Task<FileEntry> CopyToAsync(string newName, CancellationToken ct = default);
    public virtual Task<FileEntry> CopyToAsync(FileDirectory directory, string name, CancellationToken ct = default);
    public virtual Task<FileEntry> MoveToAsync(FileDirectory directory, string name, CancellationToken ct = default);
    public virtual Task<FileEntry> RenameAsync(string newName, CancellationToken ct = default);
    public virtual Task           SetLastWriteTimeAsync(DateTime date, CancellationToken ct = default);
}
```

## Properties

### `Extension`

Wraps `Path.GetExtension(Name)`. Always includes the dot.

```csharp
var file = hub.Root.OpenFile("report.final.pdf");
Console.WriteLine(file.Extension); // ".pdf"
```

### `Length`

Byte size. May perform I/O to read it (Local: `FileInfo.Refresh`; OCI: `HeadObject`; Memory: stream length).

```csharp
foreach (var f in hub.Root.GetFiles("*.log"))
    Console.WriteLine($"{f.Name}: {f.Length} bytes");
```

### `Parent`

The owning `FileDirectory`.

```csharp
var file = hub.Root.OpenDirectory("logs").OpenFile("app.log");
Console.WriteLine(file.Parent.Name); // "logs"
```

## Reading content

### As text

```csharp
string text = file.ReadAllText();                 // UTF-8
string text = file.ReadAllText(Encoding.Latin1);

string text = await file.ReadAllTextAsync();
string text = await file.ReadAllTextAsync(Encoding.UTF32, cancellationToken);
```

### As bytes

```csharp
byte[] data = file.ReadAllBytes();
byte[] data = await file.ReadAllBytesAsync(cancellationToken);
```

### As a stream

```csharp
using var stream = file.GetReadStream();
var reader = new StreamReader(stream);
while (!reader.EndOfStream)
    Console.WriteLine(reader.ReadLine());
```

Async:

```csharp
using var stream = await file.GetReadStreamAsync(cancellationToken);
```

### Copying to another stream

```csharp
using var target = new FileStream("out.bin", FileMode.Create);
file.CopyToStream(target);

await file.CopyToStreamAsync(target, cancellationToken);
```

## Writing content

### Text

```csharp
file.SetText("Hello");
file.SetText("Olá", Encoding.UTF8);

await file.SetTextAsync("Hello", cancellationToken: ct);
await file.SetTextAsync("Hello", Encoding.UTF8, ct);
```

### Bytes

```csharp
file.SetBytes(new byte[] { 0x01, 0x02 });
await file.SetBytesAsync(buffer, ct);
```

### Stream (full control)

`GetWriteStream` **truncates** the file and returns a writable stream. Write what you need, then dispose.

```csharp
using (var write = file.GetWriteStream())
{
    await JsonSerializer.SerializeAsync(write, model);
}
```

## Deleting

```csharp
file.Delete();
await file.DeleteAsync(cancellationToken);
```

Once deleted, `file.Exists()` returns `false`. The `FileEntry` object itself remains valid; operations on it after deletion throw whatever the driver would throw on a missing file (e.g. `FileNotFoundException` when reading).

## Renaming

Renames within the same parent directory.

```csharp
file.Rename("report-final.pdf");
await file.RenameAsync("report-final.pdf", cancellationToken);
```

The returned value is the renamed file (in most drivers, the same instance with its `Name` updated). `Path` reflects the new name.

## Moving

```csharp
var archive = hub.Root.CreateDirectory("archive");
var moved = file.MoveTo(archive, "report.pdf");
var moved = await file.MoveToAsync(archive, "report.pdf", cancellationToken);
```

`MoveTo` can cross directories — including across drivers, because the default implementation is `Copy + Delete` through the public API. An OCI-to-OCI move inside the same bucket uses the native rename/copy API for efficiency.

## Copying

```csharp
var copy = file.CopyTo("report-copy.pdf");                 // same directory
var copy = file.CopyTo(otherDir, "report-v2.pdf");         // another directory
var copy = await file.CopyToAsync("report-copy.pdf", ct);  // async
```

Cross-driver copy works out of the box:

```csharp
var local = new LocalFileHub(@"C:\data");
var mem   = new MemoryFileHub();

var src = local.Root.OpenFile("report.pdf");
src.CopyTo(mem.Root, "report.pdf"); // disk → memory
```

## Timestamps

```csharp
file.SetLastWriteTime(DateTime.UtcNow);
await file.SetLastWriteTimeAsync(DateTime.UtcNow, cancellationToken);
```

The Oracle driver stores this on an object metadata tag (`_changedAt`); Memory stores it in the in-memory record; Local delegates to `File.SetLastWriteTimeUtc`.

## Checking for URL access

```csharp
var file = hub.Root.OpenFile("report.pdf");

if (file is IUrlAccessible urlFile)
{
    if (urlFile.IsPublic)
    {
        var link = urlFile.GetPublicUrl();
    }
    else
    {
        var link = urlFile.GetSignedUrl(TimeSpan.FromMinutes(10));
    }
}
```

Details in [IUrlAccessible](API-IUrlAccessible).
