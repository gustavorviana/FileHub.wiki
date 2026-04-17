# Read-Only Mode

Every `FileSystemEntry` has an `IsReadOnly` flag. When true, write operations throw `FileHubException` **before** touching the backing store. The easiest way to obtain a read-only view is the `.AsReadOnly()` extension method.

## `AsReadOnly()`

```csharp
using FileHub;

var writable = hub.Root.OpenDirectory("config");
var readOnly = writable.AsReadOnly();
```

Also available on a file:

```csharp
var file = hub.Root.OpenFile("settings.json").AsReadOnly();
```

Calling `.AsReadOnly()` on an already read-only entry returns the same instance — no double wrapping.

## What writes throw

On a read-only `FileEntry`:

```csharp
ro.GetWriteStream();       // FileHubException
ro.SetText("x");           // FileHubException
ro.SetBytes(bytes);        // FileHubException
ro.Delete();               // FileHubException
ro.Rename("x.txt");        // FileHubException
ro.MoveTo(dir, "x.txt");   // FileHubException
ro.SetLastWriteTime(DateTime.UtcNow); // FileHubException
// CopyTo is OK — reading is allowed
```

On a read-only `FileDirectory`:

```csharp
ro.CreateFile("x");        // FileHubException
ro.CreateDirectory("x");   // FileHubException
ro.Delete();               // FileHubException
ro.Delete("x");            // FileHubException
ro.DeleteIfExists("x");    // FileHubException
ro.Rename("x");            // FileHubException
ro.MoveTo(other, "x");     // FileHubException
ro.CopyTo(other, "x");     // FileHubException
ro.SetLastWriteTime(...);  // FileHubException
```

Reads (listing, opening, reading content) always succeed.

## Propagation

Everything returned by a read-only directory is also read-only. You cannot escape the wrapper by navigating:

```csharp
var ro = hub.Root.AsReadOnly();

var file   = ro.OpenFile("a.txt");          // read-only
var child  = ro.OpenDirectory("logs");      // read-only
var parent = file.Parent;                   // still read-only
var files  = ro.GetFiles().ToList();        // all read-only
```

## Use cases

### Expose configuration as untouchable

```csharp
class ConfigService(IFileHub hub)
{
    public FileDirectory Config => hub.Root.OpenDirectory("config").AsReadOnly();
}

var svc = new ConfigService(hub);
svc.Config.OpenFile("settings.json").ReadAllText(); // OK
svc.Config.OpenFile("settings.json").SetText("x");  // FileHubException
```

### Hand a read-only snapshot to untrusted code

```csharp
void RunPlugin(FileDirectory input)
{
    plugin.Process(input);  // plugin can read but cannot mutate
}

RunPlugin(hub.Root.OpenDirectory("incoming").AsReadOnly());
```

### Temporarily enforce read-only during a risky operation

```csharp
var reports = hub.Root.OpenDirectory("reports");

var ro = reports.AsReadOnly();
foreach (var f in ro.GetFiles())
    await analyzer.InspectAsync(f);  // guaranteed not to mutate
```

## Checking the flag manually

```csharp
if (!file.IsReadOnly)
    file.SetText("new content");
```

## Custom drivers

Driver authors call `ThrowIfReadOnly()` as the **first** statement of every write operation. The base class sets `IsReadOnly` via a `protected` setter — the wrapper uses this to flip the flag on construction. See [Custom Drivers](Custom-Drivers).
