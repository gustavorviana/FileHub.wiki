# Usage patterns

Three things every caller hits eventually: sync/async pairing, streams, and pagination.

## Sync and async

Every operation has both shapes. Async is the source of truth; sync just does `GetAwaiter().GetResult()` on it.

```csharp
// Sync
var file = hub.Root.CreateFile("a.txt");
file.SetText("hi");
var text = file.ReadAllText();

// Async
var file = await hub.Root.CreateFileAsync("a.txt", ct);
await file.SetTextAsync("hi", cancellationToken: ct);
var text = await file.ReadAllTextAsync(ct);
```

Every async method accepts a `CancellationToken`. Cloud drivers honour it on every network call.

### Driver override points

| Driver | Overrides async? |
|---|---|
| Memory | No — sync is instant, async wraps it. |
| Local | No — `System.IO` is already fast; async wraps sync. |
| OCI | Yes — async is truly async (SDK returns `Task`); sync waits on it. |
| FTP | Yes — async talks FluentFTP's async client; sync waits on it. |

### `TryOpen*` async returns a tuple

The sync `TryOpenFile` / `TryOpenDirectory` use an `out` parameter; the async siblings can't (no `out` across `await`) and return a tuple instead:

```csharp
var (file, exists) = await dir.TryOpenFileAsync("report.pdf", ct);
if (exists) await file.CopyToStreamAsync(output, ct);

var (sub, found) = await dir.TryOpenDirectoryAsync("2026/01", ct);
```

The base implementation wraps the sync call; FTP / S3 / OCI override with native async.

## Streams

Four ways in and out of a file:

| What | Sync | Async |
|---|---|---|
| Text (UTF-8 by default) | `ReadAllText()` / `SetText(s)` | `ReadAllTextAsync(ct)` / `SetTextAsync(s, ct)` |
| Bytes | `ReadAllBytes()` / `SetBytes(b)` | `ReadAllBytesAsync(ct)` / `SetBytesAsync(b, ct)` |
| Read stream | `GetReadStream()` | `GetReadStreamAsync(ct)` |
| Write stream | `GetWriteStream()` | `GetWriteStreamAsync(ct)` |

### Large-file streaming

```csharp
using var read  = await hub.Root.OpenFile("big.bin").GetReadStreamAsync(ct);
using var write = await otherHub.Root.CreateFile("big.bin").GetWriteStreamAsync(ct);
await read.CopyToAsync(write, ct);
```

`GetWriteStream()` truncates (FileMode.Create semantics on Local, replace on Memory/OCI). Append is not supported — read it all, stream through, write back.

### Cross-driver copy

`FileEntry.CopyToAsync(dir, name, ct)` detects same-credential OCI endpoints and uses server-side `CopyObject`. Anything else falls back to streaming bytes end-to-end. Works for every pair of drivers.

### Encoding

`SetText` defaults to UTF-8 without BOM. Override:

```csharp
file.SetText("olá", Encoding.Latin1);
var text = file.ReadAllText(Encoding.Latin1);
```

## Pagination

```csharp
IEnumerable<FileEntry> GetFiles(
    string         searchPattern = "*",
    FileListOffset offset        = default,
    int?           limit         = null);

IAsyncEnumerable<FileEntry> GetFilesAsync(
    string            searchPattern = "*",
    FileListOffset    offset        = default,
    int?              limit         = null,
    CancellationToken ct            = default);
```

### `FileListOffset`

Two forms, implicit or explicit:

| Form | Semantics |
|---|---|
| `default` / `0` | Start from the beginning. |
| `int n` / `FileListOffset.FromIndex(n)` | Skip the first `n` entries. |
| `FileListOffset.FromName("abc.txt")` | Start from the first entry with `Name >= "abc.txt"` (inclusive cursor). |

### Index offset — small pages

```csharp
var page1 = hub.Root.GetFiles(limit: 50).ToList();
var page2 = hub.Root.GetFiles(offset: 50, limit: 50).ToList();
```

### Named cursor — deep paging

```csharp
string cursor = null;
while (true)
{
    var page = hub.Root
        .GetFiles(
            offset: cursor is null ? default : FileListOffset.FromName(cursor),
            limit:  100)
        .ToList();

    if (page.Count == 0) break;
    foreach (var f in page) Process(f);

    // Advance past the last name (offset is inclusive).
    cursor = page[^1].Name + "\0";
}
```

### ⚠️ OCI and index offset

OCI pages by a string cursor, not a numeric offset. An `int` offset of `N` forces the driver to walk `N` objects from the start — billed, slow, bandwidth-heavy. **Use `FromName` for anything beyond the first ~1000 entries.**

### Directory listings

`GetDirectories` / `GetDirectoriesAsync` don't accept offset/limit — directory counts are typically small. Pattern and async support are symmetric with files.

## Refreshing metadata

Cloud drivers (OCI, FTP) cache `Length`, `CreationTimeUtc`, and `LastWriteTimeUtc` locally and **never do hidden I/O inside property getters**. The cached values come from:

- the stat call that opened the file (`TryOpenFile`, `OpenFile`) or listed it (`GetFiles`),
- the create call (length 0 at creation),
- the write pipeline (length is updated as bytes stream).

That means `file.Length` immediately after `SetText("hi")` is `2` — no refresh needed for the common write-then-read flow.

When you need to re-sync with the server (someone mutated the object out-of-band, or you want the server-authoritative timestamp instead of a client-side estimate), cast to [`IRefreshable`](API#irefreshable):

```csharp
if (file is IRefreshable refresh)
    await refresh.RefreshAsync(ct);
```

A sync `Refresh()` is also on the interface — it just does `RefreshAsync().GetAwaiter().GetResult()` at the top-level boundary. Use the async variant under a `SynchronizationContext` (UI, ASP.NET classic) to avoid blocking.

> Local and Memory drivers don't implement `IRefreshable` — OS / in-process state is already authoritative. Cast-check is the portable pattern.
