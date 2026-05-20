# Driver: Amazon S3

Driver for AWS S3 **General Purpose Buckets**. Ships in the `FileHub.AmazonS3` package. A hub instance is scoped to a **single bucket**; an optional root path narrows visibility to a prefix.

> **Bucket type — General Purpose only.** This driver targets the standard, multi-AZ S3 service. **S3 Express One Zone (Directory Buckets — names ending in `--x-s3`) is not supported** and a hub bound to one will fail at construction with `Access Denied` on the first `HEAD`. Directory buckets use a different auth flow (`CreateSession` / `s3express:CreateSession`), are single-AZ, and lack several features the driver depends on: cross-region `CopyObject`, object tagging / user metadata, presigned URLs with the same TTL semantics, storage classes, versioning, and `GetBucketPolicyStatus`. If you need that storage tier, use the AWS SDK directly — it falls outside the FileHub abstraction.

```csharp
using Amazon.Runtime;
using FileHub.AmazonS3;

using var hub = AmazonS3FileHub.FromCredentials(
    bucketName:  "reports",
    rootPath:    "archive/2026",
    credentials: new BasicAWSCredentials(key, secret),
    region:      "us-east-1");
```

Always `using` or register as a singleton — the hub owns the AWSSDK HTTP client by default.

## Factories

Each construction style has a sync and an async variant. Sync delegates to async at the boundary; prefer the async variant under a `SynchronizationContext` to avoid blocking.

All factories follow the convention `(bucketName, rootPath, …)` — bucket is required, rootPath is a refinement that defaults to empty (whole bucket).

| Sync | Async | Use |
|---|---|---|
| `FromProfile(bucketName, rootPath?, profile?, region?, pathMode?)` | `FromProfileAsync(...)` | Reads `~/.aws/credentials` (+ `~/.aws/config` for the region if absent). |
| `FromCredentials(bucketName, rootPath, AWSCredentials, region, pathMode?)` | `FromCredentialsAsync(...)` | Explicit `AWSCredentials` — IAM role, instance profile, env vars, STS. |
| `FromClient(bucketName, rootPath, IAmazonS3, region, pathMode?)` | `FromClientAsync(...)` | Reuse an existing SDK client. **Caller owns it**; hub disposal is a no-op on it. |
| `FromClient(bucketName, rootPath, AmazonS3Client, pathMode?)` | `FromClientAsync(...)` | Same as above but takes an `AmazonS3Client` directly — region is read from the client's `Config.RegionEndpoint`, so you don't repeat it. |

All factories default `pathMode` to `DirectoryPathMode.Direct`. When `rootPath` is not empty the factory ensures the prefix marker exists on the bucket (creating it if missing) before returning.

```csharp
var hub = await AmazonS3FileHub.FromProfileAsync(
    bucketName: "reports",
    rootPath:   "archive/2026",
    profile:    "prod",
    region:     "sa-east-1");
```

## Interface

```csharp
public interface IAmazonS3FileHub : IFileHub { }
public sealed class AmazonS3FileHub : IAmazonS3FileHub, IDisposable { ... }
```

## Bucket → filesystem mapping

S3 is a flat key/value store; the driver overlays a tree on it:

| Concept | Mapping |
|---|---|
| Object key | Path under the root (`/` separators) |
| Directory | Zero-byte marker with content-type `application/x-directory` and key ending in `/` |
| Listing | `ListObjectsV2` with prefix + `delimiter = "/"` — objects become files, common prefixes become subdirectories |
| Sandbox | Everything under `rootPath/` is visible; names outside it are rejected |

### Existence semantics — three variants, one name

Because directories are a convention (keys ending in `/`), an item named `foo` inside a given prefix can live in three different places. Asking "does `foo` exist?" is ambiguous, so the driver exposes two specific probes:

| Variant | Key in bucket | Created by |
|---|---|---|
| **File** | `prefix/foo` (no trailing slash) | `CreateFile("foo")` or a writer that PUTs the exact key |
| **Explicit directory** | `prefix/foo/` (zero-byte marker) | `CreateDirectory("foo")` |
| **Implicit directory** | no marker, but `prefix/foo/bar.ext` exists | Any tool that puts nested keys without creating the parent first (e.g., `aws s3 cp` on the CLI, some third-party uploaders) |

```csharp
hub.Root.FileExists("foo");        // 1 HEAD on prefix/foo
hub.Root.DirectoryExists("foo");   // 1 LIST(prefix/foo/, limit=1) — covers explicit + implicit
```

- `FileExists(name)` — single `HEAD prefix/name`.
- `DirectoryExists(name)` — single `LIST prefix/name/ limit=1`. Covers both marker-backed and implicit prefixes in one call; no HEAD-first probe.
- `dir.Exists()` and `TryOpenDirectory(name)` use the same single-LIST probe.

Callers that legitimately want either ("anything called `foo` here?") should call both — see [API → FileDirectory](API#filedirectory).

`IsPublic` / `GetBucketAsync` is probed once via `GetBucketPolicyStatus` and memoized per hub, so URL-related calls don't repeat round-trips per file.

## Lazy stubs (zero-call open-or-create)

`OpenFile(name, createIfNotExists: true)` and `OpenDirectory(name, createIfNotExists: true)` defer **all** server calls. They return a handle synthesised entirely client-side — no HEAD, no LIST, no PUT.

### File stub

```csharp
var file = hub.Root.OpenFile("reports/2026/q1.pdf", createIfNotExists: true);
// 0 server calls. file.Length == -1, default timestamps, empty Metadata.

if (file is ILazyLoad lazy)
    Console.WriteLine(lazy.IsLoaded);  // false
```

- `Length = -1`, default timestamps, empty `Metadata`.
- `((ILazyLoad)file).IsLoaded == false`.
- Writing materialises the object — **1 `PutObject`** (`SetBytes` / stream / multipart). On a successful commit, `IsLoaded` flips to `true`.
- `Exists()` fires **1 HEAD**. On hit, the response populates `Length` / timestamps / `Metadata` and `IsLoaded` flips to `true`. On miss, the stub stays unloaded.
- Reading bytes from a missing stub silently returns 0 bytes — call `Exists()` first if uncertain.
- `TryOpenFileAsync` / `OpenFile(name)` (strict) return a *loaded* file: 1 HEAD up-front, `IsLoaded == true`.

### Directory handle

`OpenDirectory(name, createIfNotExists: true)` is symmetric — zero server calls. The "directory" is purely a virtual prefix on the bucket; no marker is written until you explicitly ask:

```csharp
var dir = hub.Root.OpenDirectory("reports/2026", createIfNotExists: true);
// 0 server calls. The prefix is virtual.

dir.CreateFile("q1.pdf").SetBytes(bytes);   // 1 PutObject — writes only the leaf.
hub.Root.CreateDirectory("reports/2026");   // explicit ask → 1 PutObject for the marker.
```

Same shape as nested-path `CreateFile("a/b/c.txt")`: intermediate "directories" are never materialised unless you call `CreateDirectory` on them by name.

## Nested paths in `CreateFile` / `OpenFile` / `TryOpenFile`

The file APIs accept nested paths (`/` and `\` are both valid). `..` segments are still rejected with `FileHubException`.

```csharp
hub.Root.CreateFile("reports/2026/q1.pdf").SetBytes(bytes);
// Exactly 1 PutObject — no markers for "reports/" or "reports/2026/".

var file = hub.Root.OpenFile("reports/2026/q1.pdf", createIfNotExists: true);
// 0 calls — stub returned. SetBytes/SetText/stream then issues the 1 PutObject.

if (hub.Root.TryOpenFile("reports/2026/q1.pdf", out var existing))
    Console.WriteLine(existing.Length);  // 1 HEAD up-front.
```

## Cost minimization

The driver never makes a request that isn't strictly needed. The rules:

- `OpenFile(name, true)` / `OpenDirectory(name, true)` / nested-path `CreateFile("a/b/c.txt")` / `CreateDirectory("a/b/c")` (in `Direct` mode) **never create intermediate markers**. Result: a single `PutObject` for the leaf; everything else is virtual.
- `FileExists(name)`: 1 HEAD.
- `DirectoryExists(name)` / `dir.Exists()` / `TryOpenDirectory(name)`: single `LIST(prefix, limit=1)`. Covers marker-backed and implicit prefixes in one call.
- `CopyAllObjects` (`dir.CopyTo` / `dir.MoveTo` / `dir.Rename`): no post-loop marker enforcement. If the source had a marker it's copied along; if not, the destination prefix stays implicit.
- `CreateDirectory(name)` still does the marker `PutObject` — caller explicitly asked for an empty visible directory.

So the canonical workflow

```csharp
hub.Root.CreateFile("reports/2026/q1.pdf").SetBytes(bytes);
```

costs exactly **1 `PutObject`** end-to-end, regardless of nesting depth.

## Behavior matrix

| Operation | Server calls |
|---|---|
| `OpenFile(name)` / `OpenFile(name, false)` exists | 1 HEAD |
| `OpenFile(name)` / `OpenFile(name, false)` missing | 1 HEAD (404) → `FileNotFoundException` |
| `OpenFile(name, createIfNotExists: true)` | 0 (lazy stub) |
| `OpenDirectory(name, createIfNotExists: true)` | 0 (lazy handle) |
| `OpenDirectory(name)` / strict | 1 LIST(limit=1) |
| `TryOpenFile(name)` / `TryOpenFileAsync(name)` | 1 HEAD |
| `TryOpenDirectory(name)` / `TryOpenDirectoryAsync(name)` | 1 LIST(limit=1) |
| `CreateFile(name)` | 1 PUT (empty) |
| `CreateFile("a/b/c.txt")` | 1 PUT (no markers) |
| `CreateDirectory(name)` | 1 PUT (marker) |
| `FileExists(name)` | 1 HEAD |
| `DirectoryExists(name)` / `dir.Exists()` | 1 LIST(limit=1) |
| `GetFiles()` | LIST pages only; entries unloaded (`IsLoaded = false`) |
| Stub `Exists()` hit | 1 HEAD; flips `IsLoaded = true` |
| Stub `SetBytes` / write | 1 PUT |

## Directory path mode

`CreateDirectory` and `TryOpenDirectory` accept nested paths (`"a/b/c"`, `"a\b\c"`). The hub's `DirectoryPathMode` controls the API cost:

| Mode | `CreateDirectory("a/b/c")` | `TryOpenDirectory("a/b/c")` | Default on |
|---|---|---|---|
| `Direct` | **1** `PUT` (leaf marker only) | **1** `HEAD` (+ optional 1 `LIST` on miss) | **S3** |
| `OpenIntermediates` | 3 `PUT`s + 3 `HEAD`s + up to 3 `LIST`s | 3 `HEAD`s + up to 3 `LIST`s | Local, Memory |

Path-traversal guards (`..`, `.`, absolute paths) apply in both modes.

## Pagination

S3 paginates through an **opaque continuation token**. Index offsets force the driver to walk object-by-object — billed per `ListObjectsV2` call. Prefer named offsets past the first ~1000 entries:

```csharp
hub.Root.GetFiles(offset: FileListOffset.FromName(lastSeen), limit: 100);
```

Full explanation in [Usage → Pagination](Usage#pagination).

## URLs

`AmazonS3File` implements [`IUrlAccessible`](API#iurlaccessible):

```csharp
var file = hub.Root.OpenFile("january.pdf");
if (file is IUrlAccessible url)
{
    var link = url.IsPublic
        ? url.GetPublicUrl()
        : await url.GetSignedUrlAsync(TimeSpan.FromMinutes(15), ct);
    return Redirect(link.ToString());
}
```

- `IsPublic` is probed once via `GetBucketPolicyStatus` and memoized per hub.
- `GetPublicUrl()` returns the virtual-hosted-style URL `https://<bucket>.s3.<region>.amazonaws.com/<key>`. Throws `InvalidOperationException` on private buckets.
- `GetSignedUrl(TimeSpan)` returns a pre-signed GET URL via AWS SigV4.

## Metadata refresh

`AmazonS3File` and `AmazonS3Directory` implement [`IRefreshable`](API#irefreshable). `AmazonS3File` additionally implements [`ILazyLoad`](API#ilazyload) so callers can detect handles whose state was never populated from the bucket (lazy stubs from `OpenFile(..., createIfNotExists: true)` and entries returned by `GetFiles` — LIST doesn't return per-object metadata). Property getters (`Length`, `CreationTimeUtc`, `LastWriteTimeUtc`) and the `file.Metadata` snapshot return cached values and never do hidden I/O — call `Refresh()` / `RefreshAsync()` explicitly to re-sync. Writes update the cached length/timestamp client-side and clear `Metadata.IsModified` so the common `SetBytes → file.Length` flow works without a refresh.

`LastWriteTimeUtc` reads S3's native `LastModified` header from the last `HEAD`/`LIST` response. `Refresh()` fires a `HEAD` and reloads: `Length`, `CreationTimeUtc`, `LastWriteTimeUtc`, `Metadata.ContentType`, `Metadata.StorageClass`, `Metadata.ServerSideEncryption`, `Metadata.Tags` — all from the same HEAD response, no extra round-trips. After `Refresh`, `Metadata.IsModified` is `false`.

```csharp
var file = hub.Root.OpenFile("report.pdf");
var known = file.Length; // whatever was known at open / last write
await ((IRefreshable)file).RefreshAsync(ct);
```

## Operations reference

This section documents exactly what each operation does — the AWS calls issued, how metadata flows, and every edge case. The "metadata behavior" column cross-references the [Metadata](#metadata) section for the `IsModified` flag.

S3 has **no atomic rename primitive**. Every name-changing operation in this driver boils down to **copy + delete**.

### File operations

| Operation | S3 calls | Metadata on destination |
|---|---|---|
| `CreateFile(name)` | 1 × `PutObject` (empty body, no metadata headers) | Destination created with bucket defaults (no SC, no SSE, no Content-Type, no user-metadata). |
| `SetBytes(bytes)` / `SetText(...)` / `GetWriteStream()` | 1 × `PutObject` (on stream dispose / method return) | If `file.Metadata.IsModified` → values applied via `PutObject` headers (`Content-Type`, `x-amz-storage-class`, `x-amz-server-side-encryption`, `x-amz-meta-*`). If not → headers omitted, bucket defaults apply. After success, `IsModified` resets to `false`. |
| `Rename("new.txt")` | 1 × `CopyObject` (same bucket) + 1 × `DeleteObject` (old key) | If `IsModified` → `MetadataDirective = REPLACE` with staged values. If not → `CopyObject` default (`COPY`): destination **inherits source metadata** (including source SC/SSE/Content-Type/user-metadata). After success, `IsModified` resets. |
| `CopyTo(dir, name)` — same credentials, any bucket/region | 1 × `CopyObject` issued by the **destination client** | Same rule as Rename: `IsModified` gates `REPLACE` vs default `COPY` (inherit). Destination file returned has a **fresh, empty metadata snapshot** (not populated from source) — call `Refresh()` on the returned file if you need its state. |
| `CopyTo(dir, name)` — **different credentials** | Base fallback: 1 × `GetObject` + 1 × `PutObject` on destination (stream copy through client) | No `REPLACE` path. `IsModified` on the source is **ignored**. Destination is created via `CreateFile` + `PutObject` with no metadata headers → bucket defaults. |
| `MoveTo(dir, name)` — same credentials | Same as `CopyTo` + 1 × `DeleteObject` on source | Same as CopyTo. |
| `MoveTo(dir, name)` — different credentials | Base fallback: stream copy + `DeleteObject` | Same as cross-credential CopyTo + delete. |
| `Delete()` | 1 × `DeleteObject` | N/A — metadata snapshot stays on the handle (stale), `Length` resets to -1. |

**Cross-region note.** `CopyObject` is always issued through the **destination's** client so the request hits the destination's region endpoint. Required for cross-region routing, harmless for same-region. Copying `us-east-1` → `eu-west-1` under same credentials is still server-side (no byte transfer through your process).

```csharp
// Rename in place — 1 CopyObject + 1 DeleteObject.
hub.Root.OpenFile("old.txt").Rename("new.txt");

// Move between directories in the same bucket — same two calls.
srcDir.OpenFile("report.pdf").MoveTo(dstDir, "report.pdf");

// Cross-bucket with same credentials — still server-side CopyObject.
hubA.Root.OpenFile("report.pdf").MoveTo(hubB.Root, "report.pdf");

// Update metadata of existing object without re-uploading bytes:
var file = (AmazonS3File)hub.Root.OpenFile("doc.pdf");
file.Refresh();                          // load current metadata
file.Metadata.StorageClass = "GLACIER";  // stage change (IsModified = true)
file.CopyTo(file.Parent, file.Name);     // self-copy with REPLACE → metadata updated
```

**Atomicity.** None of the copy+delete paths are atomic. Between the copy and the delete the object exists at both keys; a crash in that window leaves the source behind. Readers should treat the new key as the source of truth once the call returns.

### Directory operations

Directories are just a prefix (see [bucket → filesystem mapping](#bucket--filesystem-mapping)). Name-changing operations expand to per-object copies + deletes.

| Operation | S3 calls | Metadata on destination objects |
|---|---|---|
| `CreateDirectory(name)` | 1 × `PutObject` (empty body, key ending in `/`, `Content-Type: application/x-directory`) | Marker object only. No user-metadata applied. |
| `dir.Rename("newName")` | For each object N under the prefix: 1 × `CopyObject`. Then N+1 × `DeleteObject` (all objects under old prefix + old marker). | Each object's copy uses `CopyObject` default (`COPY`) — destination objects inherit their source's metadata. The driver does **not** apply `file.Metadata` for the children. |
| `dir.MoveTo(parent, "name")` — same credentials | Same mechanic as Rename, destination prefix under the target parent. | Same: per-object `COPY` (inherit). |
| `dir.MoveTo(parent, "name")` — different credentials | Recursive: for each child → base fallback stream copy. Then source deleted. | No metadata forwarded — all destinations created with bucket defaults. |
| `dir.CopyTo(parent, "name")` | N × `CopyObject` (same-credentials) or recursive stream copy (cross-credentials). | Same as MoveTo (per-object inherit for same-credentials; defaults for cross-credentials). |
| `dir.Delete()` | List all objects under prefix + N × `DeleteObject`. | N/A. |
| `dir.Delete(name)` | 1 × `DeleteObject` (if file) or recursive delete (if directory). | N/A. |

Directory-level operations **do not** inspect `file.Metadata` for their children — there's no efficient way to know if each child has dirty state. If you need to apply metadata across many objects, iterate and call per-file operations.

A directory move with N files costs **N × `CopyObject` + N × `DeleteObject` + 1 × `DeleteObject`** (marker). Plan accordingly for large trees.

### Recursive delete cost — avoid for large prefixes

`dir.Delete()`, `dir.Delete(name)` on a directory, and the cleanup phase of `dir.Rename` / `dir.MoveTo` all walk every object under the prefix and issue **one `DeleteObject` per key**. S3 charges per request, and the driver does not batch — there is no native "delete prefix" primitive on S3, and `DeleteObjects` (the multi-key batch endpoint) is not used by this driver.

Practical implications:

- **Cost grows linearly with object count.** A prefix with 100 000 files becomes 100 001 `DeleteObject` calls + at least 100 `ListObjectsV2` pages — easily dollars of API spend per call.
- **Latency grows linearly too.** Calls are issued sequentially; expect minutes-to-hours for large prefixes.
- **Throttling.** S3 may return `SlowDown` / 503 when delete velocity is too high; the driver does not retry — the operation surfaces the failure (see partial-failure section below).

If you need to wipe a large prefix, prefer one of these out-of-band paths instead of `dir.Delete()`:

- **S3 Lifecycle rule** with an `Expiration` action targeting the prefix — S3 deletes objects in the background at no per-object request cost.
- **Bucket-level `DeleteBucket` + recreate** when the entire bucket is disposable.
- **AWS CLI / SDK script** using `DeleteObjects` (batch up to 1000 keys per call) when you need synchronous behaviour without paying per single delete.

Reach for `dir.Delete()` only when you know the directory is small (think tens to a few hundred objects) or when the cost is acceptable for the use case (manual ops, occasional cleanup).

### Partial-failure reporting on directory delete

When per-object deletes fail mid-walk (granular IAM denial, transient throttle), the driver does **not** abort on the first error. It collects every failure, finishes deleting what it can, and finally throws an `AggregateException` carrying every per-object error:

```csharp
try
{
    dir.Delete();
}
catch (AggregateException ex)
{
    // ex.InnerExceptions — one entry per failed DeleteObject.
    // The directory is partially deleted; remediate the failing keys
    // (fix IAM, wait out the throttle) and retry, or fall back to a
    // lifecycle rule.
}
```

The same applies to the cleanup phase of `dir.Rename` and `dir.MoveTo` — when those wrap a delete failure into `PartialMoveException`, the underlying `AggregateException` is exposed via `PartialMoveException.InnerException`.

### Partial move failures

When a delete after a successful copy fails (permission revoked mid-op, transient network, partial directory delete), `file.MoveTo` and `dir.MoveTo` throw `FileHub.PartialMoveException`:

```csharp
try
{
    file.MoveTo(otherHub.Root, "name.txt");
}
catch (PartialMoveException ex)
{
    // ex.DestinationPath — copy succeeded, file is here.
    // ex.SourcePath      — original still exists, delete manually.
    // ex.InnerException  — the underlying S3 error from DeleteObject
    //                     (AggregateException for directory moves).
}
```

- `PartialMoveException : FileHubException : IOException`, so `IOException` handlers catch it.
- `FileNotFoundException` on the delete step is **not** treated as partial move — source is already gone, move is effectively complete.
- `Rename` (file or directory) does **not** wrap — if the delete step fails, the raw exception propagates (`AggregateException` for directories, `AmazonS3Exception` / `IOException` for files). Remediation is the same: delete source manually.

## Streams

### Read stream (`GetReadStream` / `GetReadStreamAsync`)

Each read pulls a 10 MiB window via `GetObject` with a `Range` header; the stream transparently advances to the next window as you read. Seeking within the stream jumps to the right offset without downloading the full object. No local caching — each `Read` may hit S3 again.

### Write stream (`GetWriteStream` / `GetWriteStreamAsync`) — single PUT

Writes go into an in-memory `MemoryStream`. On `Flush`/`Dispose` the buffer is issued as a single `PutObject`. Implications:

- **Whole file is held in memory** until dispose. A 2 GB write holds 2 GB of managed memory.
- **5 GB hard limit** — S3 rejects single `PutObject` above 5 GB. Use multipart (below) for larger payloads.
- `Flush` is the commit — calling `Flush` mid-write issues the `PutObject` and the stream remains open for more writes (each subsequent `Flush` fires another `PutObject` that overwrites the object).
- Metadata: on `PutObject`, if `file.Metadata.IsModified` is true, the values are applied as headers and the flag clears. Otherwise no metadata headers are sent — bucket defaults apply.

### Write stream via multipart (`IMultipartUploadable.GetMultipartWriteStream`) — chunked

See the [Multipart upload](#multipart-upload) section for the full contract. Key differences from the regular write stream:

- **Constant memory** — local buffer caps at 5 MiB; data rolls over to `UploadPart` as soon as the buffer fills.
- **Up to 5 TiB** per object (10,000 parts × 5 GiB each).
- `Flush` is a **no-op**. S3 rejects intermediate parts below 5 MiB, so partial buffers can't be pushed; the auto-rollover inside `WriteAsync` handles part uploads at the right boundary. `Dispose` flushes the trailing (possibly < 5 MiB) part and calls `CompleteMultipartUpload`.
- Errors during writes call `AbortMultipartUpload` so no orphan parts are billed.

### One stream at a time

Only **one** stream open per file at a time — a second `GetReadStream` / `GetWriteStream` / `GetMultipartWriteStream` call before the first is disposed throws `InvalidOperationException`. Mixed read and write are the same restriction — dispose before opening another.

## Multipart upload

`AmazonS3File` implements two optional capabilities for large uploads, both living in the core (`FileHub` package) so they're reusable across future drivers.

### Backend streams bytes — `IMultipartUploadable`

Use when the backend has the bytes (server-side generation, long-running import). Opens a write stream that chunks data into 5 MiB parts as bytes arrive, uploads each part, and commits on dispose:

```csharp
var file = hub.Root.CreateFile("dataset.parquet");
if (file is IMultipartUploadable mp)
{
    using var stream = await mp.GetMultipartWriteStreamAsync(ct);
    await someLargeSource.CopyToAsync(stream, ct);
    // Dispose commits via CompleteMultipartUpload. Any exception aborts.
}
```

Constant memory usage (~5 MiB buffer) regardless of total size, and S3 allows up to 5 TiB per multipart object. If the stream is disposed with an error, `AbortMultipartUpload` fires to avoid orphan parts being billed.

### Backend hands off via presigned URLs — `IMultipartUploadSignable`

Use when the backend should not touch the bytes — typical for large web/mobile uploads where the client pushes directly to S3:

```csharp
var file = hub.Root.CreateFile("big.zip");
if (file is not IMultipartUploadSignable signable) throw new NotSupportedException();

// Describe the upload. Pick one of the factories:
var spec = MultipartUploadSpec.FromPartSize(totalBytes: 1_000_000_000, partSize: 10_000_000);
// or:  MultipartUploadSpec.FromPartCount(totalBytes: 1_000_000_000, partCount: 100);

// 1. Backend initiates, returns session.Parts to the client.
var session = await signable.BeginSignedMultipartUploadAsync(spec, TimeSpan.FromHours(1));

// 2. Client PUTs each SignedPart.ContentLength bytes to SignedPart.UploadUrl,
//    collects the ETag from each response, returns the list to the backend.

// 3. Backend finalizes.
await signable.CompleteSignedMultipartUploadAsync(session.UploadId, clientReportedEtags);

// If the client gives up:
// await signable.AbortSignedMultipartUploadAsync(session.UploadId);
```

`MultipartUploadSpec` validates your intent against backend limits when `BeginSignedMultipartUpload` runs — S3 requires parts ≥ 5 MiB (except the last) and at most 10,000 parts per upload.

Metadata behavior on signed multipart:

- `BeginSignedMultipartUploadAsync` — if `file.Metadata.IsModified` is true, the staged values are sent on `CreateMultipartUpload` (so the final object picks them up on Complete). `IsModified` is **not** cleared here — only after `CompleteSignedMultipartUploadAsync` succeeds. If the remote client never completes and the backend calls `AbortSignedMultipartUploadAsync`, the dirty flag stays true (correctly reflecting "not synced yet") so the next op can retry.
- `CompleteSignedMultipartUploadAsync` — calls `CompleteMultipartUpload` with the client-returned ETags and clears `IsModified`.
- `AbortSignedMultipartUploadAsync` — calls `AbortMultipartUpload`. `IsModified` is **not** touched (staged values were never applied).

## Metadata

`AmazonS3File` implements [`IMetadataAware`](API#imetadataaware) with a typed `AmazonS3FileMetadata` surface. The snapshot is **mutable** and **dirty-tracked**: mutate the properties you want, and the driver applies them on the next alteration operation.

### Exposed fields

| Property | S3 mapping | Notes |
|---|---|---|
| `file.Metadata.Tags` | `x-amz-meta-*` user-metadata | Free-form key/value. Case-insensitive keys. Mutations (add/remove/`[key] = ...`/clear) set `IsModified`. Up to ~2 KB total per AWS limits (driver doesn't enforce). |
| `file.Metadata.ContentType` | `Content-Type` header | Any MIME type string. `null` = bucket default / omitted. |
| `file.Metadata.StorageClass` | `x-amz-storage-class` header | `"STANDARD"`, `"STANDARD_IA"`, `"ONEZONE_IA"`, `"INTELLIGENT_TIERING"`, `"GLACIER"`, `"DEEP_ARCHIVE"`, `"GLACIER_IR"`. `null` = bucket default (typically `STANDARD`). |
| `file.Metadata.ServerSideEncryption` | `x-amz-server-side-encryption` header | `"AES256"` (SSE-S3) or `"aws:kms"` (SSE-KMS). `null` = bucket default / no explicit header. |

### Dirty tracking

`FileMetadata` (base) exposes `IsModified`. It is set to `true` when any property setter changes a value or the `Tags` dict is mutated. Drivers clear it back to `false` after a successful apply on PutObject / CopyObject-with-REPLACE / CreateMultipartUpload.

### When the snapshot is populated

| Moment | `file.Metadata` contents |
|---|---|
| `Directory.CreateFile(name)` | Empty snapshot (`IsModified = false`). Destination was just created with bucket defaults. |
| `Directory.TryOpenFile(name)` / `OpenFile(name)` | Populated from the HEAD the driver already fires to build the file entry — no extra round-trip. `IsModified = false`. |
| `file.Refresh()` / `RefreshAsync()` | Re-fires HEAD, overwrites the snapshot from the server state. `IsModified = false`. |
| After a successful write / copy / rename | `IsModified` is cleared (the staged values just shipped). Other fields stay at their last-known value until a `Refresh`. |
| `GetFiles()` enumeration result | Snapshot is **not** populated — `ListObjectsV2` doesn't return per-object metadata. Call `Refresh` on the items you care about. |

### How each alteration op applies metadata

See the [Operations reference](#operations-reference) for the per-operation table. The rule is uniform:

- **`IsModified == false`** → driver sends no metadata headers. `PutObject` uses bucket defaults; `CopyObject` uses `MetadataDirective = COPY` and the destination **inherits source metadata**.
- **`IsModified == true`** → driver sends the staged values. `PutObject` applies them as headers; `CopyObject` uses `MetadataDirective = REPLACE` with the staged values (and `StorageClass`/`ServerSideEncryption` are set on the destination independently of the directive). After success, `IsModified` resets to `false`.

### Update metadata of an existing object (without re-uploading bytes)

S3's canonical way to change metadata is a **self-copy** with `MetadataDirective = REPLACE`. This driver exposes it as a natural `CopyTo`:

```csharp
var file = (AmazonS3File)hub.Root.OpenFile("report.pdf");
// Snapshot already loaded from the HEAD inside OpenFile.

file.Metadata.StorageClass = "GLACIER";
file.Metadata.Tags["archived"] = "2026-04";

// Self-copy — same bucket, same key. Driver sees IsModified, issues
// CopyObject with REPLACE. Zero byte transfer.
file.CopyTo(file.Parent, file.Name);
```

After this call: the object at `report.pdf` has `StorageClass = GLACIER` and the new tag. `file.Metadata.IsModified` is `false` again.

### What flows where — quick reference

| Source of change | Destination picks up metadata how |
|---|---|
| Direct write to the source (`SetBytes`, stream, multipart) with `IsModified = true` | Applied as `PutObject` headers or `CreateMultipartUpload` params. |
| `CopyTo` / `MoveTo` / `Rename`, source `IsModified = true` | `CopyObject` with `MetadataDirective = REPLACE`. |
| `CopyTo` / `MoveTo`, source `IsModified = false` | `CopyObject` default `COPY`: destination server-side copies every metadata field from source. User-metadata, Content-Type, etc., transfer. `StorageClass`/`ServerSideEncryption` also carry unless the client passes an override (this driver doesn't). |
| `dir.Rename` / `dir.MoveTo` / `dir.CopyTo` | Per-object `CopyObject` default `COPY` — each child inherits its own source metadata. `file.Metadata` is **not** consulted for children. |
| Cross-credential `CopyTo` / `MoveTo` (falls back to stream copy) | Destination created via plain `PutObject` with no metadata headers — bucket defaults. `IsModified` on source is ignored. |
| `CreateFile(name)` | No metadata headers — bucket defaults. |

### Fields NOT exposed

These S3 features exist but are not surfaced by the driver in v1. Configure them at the bucket level (default encryption, lifecycle, bucket tagging) or use the AWS SDK directly if you need per-object control:

- **Object Tagging** (`PutObjectTagging` / `GetObjectTagging`) — separate API from user-metadata, up to 10 key/value pairs with different size limits. The `file.Metadata.Tags` above maps to **user-metadata**, not Object Tagging.
- **Object versioning** — version-id-aware reads/writes, version listing.
- **Object Lock** (retention, legal hold).
- **ACLs** — we don't set `x-amz-acl` or grant headers; use bucket policies or the SDK directly.
- **Checksum algorithms** — we rely on the SDK's default (MD5 for single-PUT, per-part ETags for multipart).
- **Object Lambda / Access Points** — access via a different hostname; use a pre-configured `IAmazonS3` passed to `FromClient`.

## DI

```csharp
services.AddFileHub<IAmazonS3FileHub>(sp =>
    AmazonS3FileHub.FromProfile(
        bucketName: "reports",
        rootPath:   "archive/2026",
        region:     "us-east-1"));
```

For multiple buckets, use named hubs — see [Dependency Injection](Dependency-Injection).

## Disposal

| Factory | Owns the SDK client? |
|---|---|
| `FromProfile`, `FromCredentials` | Yes — `Dispose()` closes it. |
| `FromClient` | No — caller owns it; hub disposal is a no-op on it. |

## Integration tests

The test project [`FileHub.AmazonS3.Tests`](../tests/FileHub.AmazonS3.Tests) ships three integration-test classes under [`Integration/`](../tests/FileHub.AmazonS3.Tests/Integration) that only run when AWS environment variables are present — otherwise they skip, so CI stays green without credentials.

| Test class | Covers | Required env vars |
|---|---|---|
| [`RealS3ClientIntegrationTests`](../tests/FileHub.AmazonS3.Tests/Integration/RealS3ClientIntegrationTests.cs) | Upload / download / delete, 404 mapping, presigned GET | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `FILEHUB_S3_BUCKET` |
| [`RealS3MultipartIntegrationTests`](../tests/FileHub.AmazonS3.Tests/Integration/RealS3MultipartIntegrationTests.cs) | `IMultipartUploadable` stream round-trip (6 MiB → 2 parts), presigned multipart PUT flow with real `HttpClient` | Same as above |
| [`RealS3CrossTargetIntegrationTests`](../tests/FileHub.AmazonS3.Tests/Integration/RealS3CrossTargetIntegrationTests.cs) | `CopyTo` cross-bucket, `CopyTo` cross-region (routing through destination's endpoint) | Above **plus** `FILEHUB_S3_BUCKET_B`, `AWS_REGION_B` |

```bash
# Minimum run — skips cross-bucket/region.
AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... AWS_REGION=us-east-1 \
FILEHUB_S3_BUCKET=my-test-bucket \
dotnet test tests/FileHub.AmazonS3.Tests

# Full run — exercises cross-region routing (AWS_REGION_B must differ).
... AWS_REGION=us-east-1 FILEHUB_S3_BUCKET=alpha \
    AWS_REGION_B=eu-west-1 FILEHUB_S3_BUCKET_B=beta \
    dotnet test tests/FileHub.AmazonS3.Tests
```

The cross-region test (`CrossRegion_CopyTo_ServerSide`) is auto-skipped when `AWS_REGION_B == AWS_REGION`, since there's no routing to exercise in that case. The cross-bucket test runs regardless — same or different region, as long as both buckets exist.
