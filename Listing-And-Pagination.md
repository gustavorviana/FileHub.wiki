# Listing and Pagination

`FileDirectory` exposes two pairs of listing methods:

- `GetFiles` / `GetFilesAsync` — enumerate files in this directory
- `GetDirectories` / `GetDirectoriesAsync` — enumerate subdirectories

File listings additionally accept an **offset** and a **limit** so callers can page through large directories without materializing everything up front.

## Signatures

```csharp
IEnumerable<FileEntry> GetFiles(
    string         searchPattern = "*",
    FileListOffset offset        = default,
    int?           limit         = null);

IAsyncEnumerable<FileEntry> GetFilesAsync(
    string            searchPattern = "*",
    FileListOffset    offset        = default,
    int?              limit         = null,
    CancellationToken cancellationToken = default);
```

- `searchPattern` — driver-specific wildcard (`*.log`, `report*`, exact name, ...)
- `offset` — where to start: an **index** (int, implicit) or a **name cursor** (explicit factory)
- `limit` — maximum number of entries to yield; `null` means no cap

## The `FileListOffset` struct

`FileListOffset` is a tagged union over two offset styles. It exists so the same `GetFiles` signature works for both counting drivers (Local, Memory) and cursor-based drivers (Oracle Object Storage).

```csharp
// Index offset — implicit conversion from int
FileListOffset a = 0;           // start from the beginning
FileListOffset b = 50;          // skip the first 50

// Named cursor — explicit factory
FileListOffset c = FileListOffset.FromName("file-200.txt");
```

| Factory                            | Semantics                                                   |
|------------------------------------|-------------------------------------------------------------|
| `default` / `0`                    | Start from the beginning                                    |
| `int n` (implicit) / `FromIndex(n)`| Skip the first `n` entries (count-based)                    |
| `FromName("abc.txt")`              | Start from the first entry whose name is **>= `"abc.txt"`** (inclusive cursor) |

Validation:

- `FromIndex` with a negative value throws `ArgumentOutOfRangeException`.
- `FromName(null)` and `FromName("")` throw `ArgumentException`.

## Index offset — skip the first N

The intuitive model: give me entries `[offset, offset + limit)`.

```csharp
// First page
var page1 = hub.Root.GetFiles(offset: 0,  limit: 50).ToArray();

// Second page
var page2 = hub.Root.GetFiles(offset: 50, limit: 50).ToArray();
```

Each driver applies the skip efficiently given its primitives:

- **Memory / Local** — cheap LINQ-style `Skip(offset).Take(limit)`.
- **Oracle** — **see the warning below**. Index skipping is not free.

## Named cursor — resume from a key

When you page through a very large listing, carrying the last-seen name forward is cheaper and more stable than a numeric offset:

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

    foreach (var f in page)
        Process(f);

    // Resume from just after the last name on the next call.
    // (Semantics are >= so advance the cursor past the last yielded item.)
    cursor = page[^1].Name + "\0";
}
```

Named offsets are **inclusive** (`name >= cursor`) because that matches OCI's `start` semantics — drivers do not try to emulate exclusive cursors. Advance the cursor yourself if you need exclusive paging (appending `"\0"` is the usual trick).

## Driver notes

### Memory

Deterministic ordering by name (ordinal). Both index and named offset are in-memory filters over the underlying dictionary. Cheap — no I/O.

### Local

Wraps `DirectoryInfo.GetFiles(pattern)`. Results are ordered by name (ordinal). Index offset is a client-side skip; named offset is a filter on the name.

### Oracle Object Storage

> > > ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️
>
> ## 🚨 INDEX OFFSET ON ORACLE WILL BURN YOUR API BUDGET 🚨
>
> OCI Object Storage paginates through a **string cursor** (`start`), not a numeric offset.
> To honor `offset: 5000` the driver has to call `ListObjects` **over and over**,
> discarding every object it sees, until it has skipped 5 000. That's thousands
> of API requests (and the bandwidth they carry) for a single page of results.
>
> **For anything beyond a handful of entries, use a named cursor:**
>
> ```csharp
> // 👍 One ListObjects call. The cursor is pushed into OCI's `start` param.
> hub.Root.GetFiles(offset: FileListOffset.FromName(lastSeen), limit: 100);
>
> // 👎 Up to N/limit ListObjects calls, ALL billed, just to reach page N.
> hub.Root.GetFiles(offset: 5000, limit: 100);
> ```
>
> Rule of thumb:
> - Small offset (say, `< 1000`) — `int` is fine, the driver packs the request into a single page.
> - Pagination, deep scrolling, large buckets — **always** `FileListOffset.FromName(...)`.
>
> > > ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️ ⚠️

The driver also pushes the effective limit to OCI's own `limit` parameter when it is small enough to fit a single page (`< 1000`), which further reduces over-fetching.

## Directory listings

`GetDirectories` / `GetDirectoriesAsync` do **not** take offset/limit today — directory counts are typically small enough that pagination isn't needed. If you need it, open an issue.

```csharp
foreach (var d in hub.Root.GetDirectories())        Console.WriteLine(d.Name);
foreach (var d in hub.Root.GetDirectories("2026*")) Console.WriteLine(d.Name);

await foreach (var d in hub.Root.GetDirectoriesAsync(cancellationToken))
    Console.WriteLine(d.Name);
```
