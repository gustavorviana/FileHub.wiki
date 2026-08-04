# Migrating to 2.0

2.0 tightens the file/directory contract so it mirrors `System.IO` semantics:
destructive operations no longer happen by default, and error conditions now
surface as specific, catchable exceptions instead of silent success or a
generic failure.

This page lists every breaking change and how to update. **Exception changes
are breaking too** — code that relied on an operation *not* throwing, or on a
different exception type, must be updated even if no signature changed.

- [Behavioral changes](#behavioral-changes)
- [Exception changes](#exception-changes)
- [Signature &amp; API changes](#signature--api-changes)
- [Custom driver authors](#custom-driver-authors)
- [Quick checklist](#quick-checklist)

---

## Behavioral changes

### `overwrite` now defaults to `false`

`CopyTo` and `MoveTo` — on both files and directories — no longer clobber the
destination by default. An existing destination throws
`FileAlreadyExistsException`; the source is left untouched, no bytes written.

```csharp
// 1.x: silently replaced an existing "report.pdf"
file.CopyTo(dir, "report.pdf");

// 2.0: throws FileAlreadyExistsException if "report.pdf" exists.
// Opt back into the old behavior explicitly:
file.CopyTo(dir, "report.pdf", overwrite: true);
```

For directories, `overwrite: true` merges into the existing destination
(replacing colliding leaves); `overwrite: false` (the default) throws before
anything is copied.

### A file never replaces a directory

`MoveTo` mirrors `File.Move`: it refuses to drop a file where a directory
exists, regardless of `overwrite`. In 1.x the Local driver would delete the
whole directory tree first.

### `CreateFile(name)` refuses an existing target

The single-argument overload no longer truncates/replaces an existing entry —
it throws `FileAlreadyExistsException` when a file **or** directory already
occupies the name.

```csharp
// 1.x: truncated an existing "data.bin" to zero bytes
var f = dir.CreateFile("data.bin");

// 2.0: throws if "data.bin" exists. To clobber on purpose:
var f = dir.CreateFile("data.bin", overwrite: true);
// Or, to get a handle to whatever is there, open it:
var f = dir.OpenFile("data.bin");
```

### Directory `Delete` is non-recursive by default

`Delete()` and `Delete(name)` gained a `recursive` parameter that defaults to
`false`. Deleting a non-empty directory now throws `DirectoryNotEmptyException`
instead of erasing the subtree.

```csharp
// 1.x: wiped the whole subtree
dir.Delete();

// 2.0: throws DirectoryNotEmptyException when non-empty.
// To remove the subtree, ask for it:
dir.Delete(recursive: true);
```

### File / named delete is idempotent-silent everywhere

Deleting a file (or a named child) that no longer exists is a silent no-op on
**every** backend. Previously the OCI and FTP drivers threw
`FileNotFoundException` on a missing target — a cleanup loop written against
the other drivers could abort mid-way. Retries and double-deletes now succeed
uniformly.

### `Rename` is leaf-only

`Rename(newName)` changes the leaf name in place. A `newName` containing a `/`
or `\` separator now throws `ArgumentException`. In 1.x a separator silently
turned the rename into a move plus directory creation.

```csharp
// 1.x: silently moved the file into a new "archive" subdirectory
file.Rename("archive/report.pdf");

// 2.0: throws ArgumentException. Use MoveTo to relocate:
file.MoveTo(dir.CreateDirectory("archive"), "report.pdf");
```

### OCI signed upload rejects header-binding options

`ISignedUploadable.GetSignedUploadUrl(name, expiresIn, options)` on Oracle
Object Storage now throws `NotSupportedException` when `options` carry
header-binding fields (`ContentType`, `CacheControl`, `Metadata`). OCI
pre-authenticated requests cannot bind request headers, so 1.x returned a URL
the caller believed was header-constrained but was not. Amazon S3 still binds
these options into the signature. Passing no options (or an empty
`FileWriteOptions`) works on both.

---

## Exception changes

Even where a call signature is unchanged, the exception it throws may have
changed. Update your `catch` blocks accordingly.

| Situation | 1.x | 2.0 |
|---|---|---|
| `CopyTo` / `MoveTo` onto an existing entry (default) | silently overwrote | **`FileAlreadyExistsException`** |
| `CreateFile(name)` onto an existing entry | truncated / replaced | **`FileAlreadyExistsException`** |
| Deleting a non-empty directory without `recursive: true` | erased subtree | **`DirectoryNotEmptyException`** |
| Deleting a missing file/child (OCI, FTP) | `FileNotFoundException` | silent no-op |
| `Rename` with a `/` or `\` in the name | silent move | **`ArgumentException`** |
| Access denied on the **Local** driver | `FileHubException` | **`UnauthorizedAccessException`** |
| OCI signed upload with header-binding options | silent, unconstrained URL | **`NotSupportedException`** |

Notes:

- `FileAlreadyExistsException` and `DirectoryNotEmptyException` both derive from
  `FileHubException : IOException`, so a broad `catch (IOException)` keeps
  working. Catch the specific type to react to the exact condition and read
  `DestinationPath` on a collision.
- `UnauthorizedAccessException` is now surfaced **unwrapped** on every backend
  (S3/OCI already mapped 401/403 to it). A single `catch
  (UnauthorizedAccessException)` now covers Local too.

---

## Signature &amp; API changes

### New / changed parameters

```csharp
// Files
FileEntry MoveTo(FileDirectory dir, string name, IProgress<TransferStatus> progress = null, bool overwrite = false);
FileEntry CopyTo(FileDirectory dir, string name, IProgress<TransferStatus> progress = null, bool overwrite = false);

// Directories — overwrite and recursive params added
FileDirectory MoveTo(FileDirectory dir, string name, bool overwrite = false);
FileDirectory CopyTo(FileDirectory dir, string name, bool overwrite = false);
void Delete(bool recursive = false);
void Delete(string name, bool recursive = false);
```

The defaults keep most call sites compiling, but the runtime behavior changed
(see above) — review calls that relied on the old clobber/recursive defaults.

### Write stream preference moved into `FileWriteOptions`

Stream-commit preference is configured through `FileWriteOptions.StreamPreference`
across all drivers and write APIs, rather than a separate parameter.

### Multipart interfaces removed

`IMultipartUploadable` and `IMultipartUploadableDirectory` are gone. Large
writes spill to multipart automatically; thresholds and part size are
configured globally or per write through the multipart options.

### `DirectoryPathMode` dropped

The `OpenIntermediates` / `Direct` switch was removed. Nested paths (`"a/b/c"`)
always resolve in the fewest backend operations (one recursive `mkdir`/`MKD`,
one `PUT`/`LIST` on object storage). Missing intermediates are created
implicitly by `CreateDirectory`.

### Cloud hub `From*` factories removed

The `From*` static factories on `AmazonS3FileHub` / `OracleObjectStorageFileHub`
were removed. Build the options object instead:

```csharp
// 1.x
var hub = AmazonS3FileHub.FromAccessKey(...);

// 2.0
var hub = AmazonS3FileHub.Create(S3HubOptions.FromAccessKey(...));
var hub = OracleObjectStorageFileHub.Create(OciHubOptions.FromConfigFile(...));
```

---

## Custom driver authors

The abstract surface of `FileDirectory` flipped to **async-first**. Implement
the async primitives; the base class supplies every sync sibling by bridging
to them:

- Implement: `CreateFileAsync`, `TryOpenFileAsync`, `CreateDirectoryAsync`,
  `TryOpenDirectoryAsync`, `FileExistsAsync`, `DirectoryExistsAsync`,
  `DeleteAsync(bool recursive)`, `DeleteAsync(string name, bool recursive)`.
- Do **not** implement both rails independently — override a sync method only
  for a genuine protocol constraint.
- `CreateFileAsync(name)` must refuse an existing target (throw
  `FileAlreadyExistsException`); the `overwrite` overload is what clobbers.
- `Rename` must reject path separators — call `NestedPath.EnsureLeaf(newName)`.
- Enumeration stays sync-abstract (`IAsyncEnumerable` is absent on
  netstandard2.0); the async enumeration defaults wrap it.

See [Custom drivers](Custom-Drivers) for the full contract.

---

## Quick checklist

- [ ] Add `overwrite: true` to any `CopyTo`/`MoveTo` that intentionally replaces.
- [ ] Add `recursive: true` to any `Delete` that intentionally removes a subtree.
- [ ] Replace `CreateFile(name)` used to truncate with `CreateFile(name, overwrite: true)` or `OpenFile(name)`.
- [ ] Replace `Rename("a/b")`-style relocation with `MoveTo`.
- [ ] Catch `FileAlreadyExistsException` / `DirectoryNotEmptyException` where you previously relied on silent overwrite/erase.
- [ ] Catch `UnauthorizedAccessException` for Local permission errors (was `FileHubException`).
- [ ] Stop passing header-binding options to OCI signed uploads (or catch `NotSupportedException`).
- [ ] Move `StreamPreference` into `FileWriteOptions`; drop any `IMultipartUploadable` / `DirectoryPathMode` usage.
- [ ] Switch cloud hubs to `Create(S3HubOptions.From*)` / `Create(OciHubOptions.From*)`.
