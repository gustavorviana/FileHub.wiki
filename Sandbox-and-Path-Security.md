# Sandbox and Path Security

Every `FileDirectory` carries a `RootPath` (set on the root directory of a hub). Drivers that honor it treat that path as a hard boundary — no operation can read, write, list, or even reference anything outside it.

## The boundary

```csharp
var hub = new LocalFileHub(@"C:\data");

hub.Root.CreateFile("inside.txt");                // OK  — C:\data\inside.txt
hub.Root.CreateDirectory("inside");               // OK  — C:\data\inside
hub.Root.OpenFile("nested/deep.txt");             // OK

hub.Root.OpenDirectory("../../Windows");          // FileHubException (".." blocked in nested path)
hub.Root.CreateFile("../escape.txt");             // ArgumentException (CreateFile takes a leaf name; "/" is invalid)
hub.Root.OpenFile("..\\..\\etc\\passwd");         // FileHubException (".." blocked in nested path)
```

## How it works

`FileDirectory.ResolveSafePath(relativePath)`:

1. Combines `Path` (current directory) with the caller-supplied relative path
2. Passes the combined string through `Path.GetFullPath` — this collapses `..`, duplicate separators, etc.
3. Calls `EnsureWithinRoot(fullPath)` — checks the result starts with the normalized root (or **is** the root)
4. On `net8.0`, additionally calls `EnsureNoSymlinkEscape(fullPath)` — if the path points at a symlink / reparse point, the final target must also be inside the root

If either check fails, the method throws:

```
FileHubException: Access denied: path "C:\Windows" is outside the root directory.
```

## `ValidateName`

Before `ResolveSafePath` is invoked for a leaf name, drivers call `ValidateName(name)` to reject:

- `null` / empty names (→ `ArgumentException`)
- Names containing any character in `Path.GetInvalidFileNameChars()`

```csharp
hub.Root.CreateFile(null);       // ArgumentException
hub.Root.CreateFile("");         // ArgumentException
hub.Root.CreateFile("a/b.txt");  // ArgumentException: "/" is invalid
hub.Root.CreateFile("a\\b.txt"); // ArgumentException: "\" is invalid
hub.Root.CreateFile("a\0.txt");  // ArgumentException: NUL is invalid
```

Leaf names are **not** paths — use `CreateDirectory("a").CreateFile("b.txt")` instead of `CreateFile("a/b.txt")`.

## Symlinks and reparse points (Local driver)

### While enumerating

`LocalDirectory.GetFiles` / `GetDirectories` skip any entry with `FileAttributes.ReparsePoint`. This covers:

- Symbolic links (file and directory)
- Windows junctions
- Mount points

Rationale: a symlink inside the sandbox can point to `C:\Windows` and silently defeat root isolation. Ignoring them keeps the guarantee airtight with no configuration.

### When opening by name (net8.0)

On `net8.0`, path resolution additionally resolves the final target of any symlink and checks that it lies within the root. A caller cannot "point" at a bad location by opening a symlink explicitly.

On `netstandard2.0`, `FileSystemInfo.ResolveLinkTarget` is not available, so this second check is skipped. Symlinks are still filtered during enumeration on both TFMs.

## Writable path, resolved root

The `LocalFileHub` constructor runs `Path.GetFullPath` on the passed-in root, so the comparison base is always canonical:

```csharp
var hub = new LocalFileHub("data");
// hub.Root.Path might be "C:\working\dir\data" — always an absolute canonical path
```

This prevents relative-path ambiguity: a user cannot pass `data` and a relative `../escape.txt` and have both be re-resolved against shifting current directories.

## Per-driver notes

| Driver | Sandbox? | How it is enforced |
|---|---|---|
| `Local` | Yes | `ResolveSafePath` on every mutation/open + symlink filtering |
| `Memory` | N/A | There is no ambient filesystem; traversal is impossible by construction (`_parent`/`_files` dictionaries only) |
| `OracleObjectStorage` | Yes | `rootPath` is used as a prefix; every object name is resolved through `OciPathUtil` and checked against the prefix |

## Do not bypass by holding instances

Once you have a `FileDirectory` or `FileEntry` instance, its `RootPath` is fixed. Navigating upward through `Parent` never crosses the boundary — the parent of the root is `null`, and children carry the same `RootPath`.

```csharp
var parent = hub.Root.OpenDirectory("logs").Parent; // hub.Root
parent.Parent;                                      // null
```

## Pattern: sandboxed tenant storage

```csharp
var local = new LocalFileHub($@"C:\tenants\{tenantId}");

// Every API call below is implicitly confined to that tenant's directory.
var invoices = local.Root.OpenDirectory("invoices", createIfNotExists: true);
invoices.CreateFile($"{DateTime.UtcNow:yyyy-MM}.pdf").SetBytes(pdfBytes);

// Even a bug that concatenates user input cannot escape:
local.Root.CreateFile(userSuppliedName); // throws if "../" is in there
```

For the same pattern on OCI:

```csharp
using var oci = OracleObjectStorageFileHub.FromConfigFile(
    bucketName: "shared",
    rootPath:   $"tenants/{tenantId}");
```
