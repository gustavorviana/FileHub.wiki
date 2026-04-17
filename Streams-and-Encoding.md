# Streams and Encoding

`FileEntry` gives you four ways to move bytes in and out of a file:

1. Convenience helpers (`ReadAllText`, `SetBytes`, etc.)
2. A read stream (`GetReadStream` / `GetReadStreamAsync`)
3. A write stream (`GetWriteStream` / `GetWriteStreamAsync`)
4. Copy to another stream (`CopyToStream` / `CopyToStreamAsync`)

## Reading text

Default encoding is UTF-8:

```csharp
string text = file.ReadAllText();                 // UTF-8
string text = await file.ReadAllTextAsync(ct);    // UTF-8
```

Pass an encoding for anything else:

```csharp
string text = file.ReadAllText(Encoding.Latin1);
string text = await file.ReadAllTextAsync(Encoding.UTF32, ct);
```

## Writing text

Default encoding is UTF-8 here too:

```csharp
file.SetText("Hello");
file.SetText("Olá", Encoding.UTF8);

await file.SetTextAsync("Hello", cancellationToken: ct);
await file.SetTextAsync("Hello", Encoding.UTF8, ct);
```

`SetText` **truncates** the file. Use the stream API for append semantics if the driver supports it (the core drivers do not append — `GetWriteStream` also truncates).

## Reading bytes

```csharp
byte[] bytes = file.ReadAllBytes();
byte[] bytes = await file.ReadAllBytesAsync(ct);
```

## Writing bytes

```csharp
file.SetBytes(new byte[] { 1, 2, 3 });
await file.SetBytesAsync(buffer, ct);
```

## The read stream

```csharp
using (var stream = file.GetReadStream())
using (var reader = new StreamReader(stream, Encoding.UTF8))
{
    string line;
    while ((line = reader.ReadLine()) != null)
        Console.WriteLine(line);
}
```

Async:

```csharp
await using (var stream = await file.GetReadStreamAsync(ct))
{
    using var reader = new StreamReader(stream);
    while (await reader.ReadLineAsync() is { } line)
        Console.WriteLine(line);
}
```

### Driver-specific notes

| Driver | Read stream |
|---|---|
| `Local` | `FileStream(Path, FileMode.Open, FileAccess.Read, FileShare.Read)` |
| `Memory` | Non-disposable wrapper over an internal `MemoryStream`; multiple readers allowed |
| `OracleObjectStorage` | Wraps `GetObject` response; single open stream at a time |

## The write stream

`GetWriteStream` **always** truncates the target and returns a writable stream. Dispose before reading the file back.

```csharp
using (var stream = file.GetWriteStream())
using (var writer = new StreamWriter(stream, Encoding.UTF8))
{
    writer.WriteLine("line 1");
    writer.WriteLine("line 2");
}
```

Async:

```csharp
await using (var stream = await file.GetWriteStreamAsync(ct))
    await JsonSerializer.SerializeAsync(stream, payload, cancellationToken: ct);
```

### Write-stream semantics

| Driver | Behavior |
|---|---|
| `Local` | `FileStream(Path, FileMode.Create, FileAccess.Write, FileShare.None)` — truncates and exclusive-locks |
| `Memory` | Truncates the internal `MemoryStream`, blocks concurrent reads/writes until dispose |
| `OracleObjectStorage` | Buffered in memory, `PutObject` on dispose. Only one open stream per file; a second one throws `InvalidOperationException` |

## Copying to another stream

```csharp
using var dest = new FileStream("out.bin", FileMode.Create);
file.CopyToStream(dest);

await file.CopyToStreamAsync(dest, ct);
```

Buffer size is 81 920 bytes, matching the BCL default in `Stream.CopyTo`. The destination must be writable or the call throws `NotSupportedException`.

## Cross-driver copying

Because `CopyTo(FileDirectory, string)` runs through the public API, it works across drivers:

```csharp
var local = new LocalFileHub(@"C:\data");
var mem   = new MemoryFileHub();

local.Root.OpenFile("report.pdf").CopyTo(mem.Root, "report.pdf");
// local disk → in-memory

await oci.Root.OpenFile("report.pdf").CopyToAsync(local.Root, "report.pdf", ct);
// cloud → local disk
```

Same-driver copies are optimized when possible — the OCI driver uses `CopyObject` server-side when both ends live in the same bucket.

## Reading a big file incrementally

Don't `ReadAllBytes` a multi-gigabyte file — stream it instead:

```csharp
using var src = file.GetReadStream();
using var dst = new FileStream("copy.bin", FileMode.Create);

byte[] buffer = new byte[64 * 1024];
int read;
while ((read = src.Read(buffer, 0, buffer.Length)) > 0)
    dst.Write(buffer, 0, read);
```

Or the one-liner:

```csharp
file.CopyToStream(dst);
```

## Encoding gotchas

- The library never writes a BOM. If you need one, pass an encoding that emits it (`new UTF8Encoding(encoderShouldEmitUTF8Identifier: true)`).
- Reading assumes UTF-8 by default — files written with `Encoding.Latin1` and read back with the default will garble non-ASCII bytes.
- Always pair `SetText(x, enc)` with `ReadAllText(enc)` when working outside UTF-8.
