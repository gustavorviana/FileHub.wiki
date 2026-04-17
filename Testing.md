# Testing

Tests are where FileHub really pays off — swap disk I/O for `MemoryFileHub` and your code runs hundreds of times faster without changing a line.

## The core idea

Code under test depends on `IFileHub` (or `FileDirectory`), not on a driver-specific type. Production wires in `LocalFileHub`; tests wire in `MemoryFileHub`.

```csharp
public class ReportService
{
    private readonly IFileHub _hub;
    public ReportService(IFileHub hub) => _hub = hub;

    public void Save(string name, string body)
    {
        var file = _hub.Root.CreateFile(name);
        file.SetText(body);
    }
}
```

### Unit test

```csharp
using FileHub.Memory;
using Xunit;

public class ReportServiceTests
{
    [Fact]
    public void Save_writes_content_to_memory_hub()
    {
        var hub = new MemoryFileHub();
        var service = new ReportService(hub);

        service.Save("report.txt", "hello");

        Assert.True(hub.Root.ItemExists("report.txt"));
        Assert.Equal("hello", hub.Root.OpenFile("report.txt").ReadAllText());
    }
}
```

No temp directory, no cleanup, no teardown. Each test gets a fresh `MemoryFileHub` and throws it away.

## Resolving from the SUT, not via closure

Let the system under test own its state. Do **not** capture file/directory references through the factory you pass to DI — they will point at a different tree than the SUT itself constructs.

**Avoid:**

```csharp
FileDirectory captured = null;
services.AddFileHub(sp =>
{
    var hub = new MemoryFileHub();
    captured = hub.Root;             // ❌ capturing via closure
    return hub;
});

/* ...run the SUT... */
Assert.True(captured.ItemExists("report.txt"));
```

**Prefer:**

```csharp
services.AddFileHub<IMemoryFileHub>(sp => new MemoryFileHub());

var provider = services.BuildServiceProvider();
var hub = provider.GetRequiredService<IMemoryFileHub>();

/* ...run the SUT... */
Assert.True(hub.Root.ItemExists("report.txt"));
```

## Preseeding state

```csharp
var hub = new MemoryFileHub();

// Arrange: populate the virtual filesystem
hub.Root.CreateDirectory("inbox")
        .CreateFile("20260101.json")
        .SetText("{\"id\":1}");

// Act
var processor = new InboxProcessor(hub);
processor.ProcessAll();

// Assert
Assert.False(hub.Root.OpenDirectory("inbox").ItemExists("20260101.json"));
Assert.True(hub.Root.OpenDirectory("processed").ItemExists("20260101.json"));
```

## When you really need the disk

Sometimes the code under test interacts with the real filesystem (e.g., it shells out to `ffmpeg`). Use `LocalFileHub` pointed at a per-test temp directory:

```csharp
var tmp = Path.Combine(Path.GetTempPath(), Guid.NewGuid().ToString("N"));
Directory.CreateDirectory(tmp);

try
{
    var hub = new LocalFileHub(tmp);
    /* ... */
}
finally
{
    Directory.Delete(tmp, recursive: true);
}
```

Because `LocalFileHub` already creates the root if missing, the `Directory.CreateDirectory` up top is optional — but convenient for symmetry with the cleanup.

## Testing against the Oracle Object Storage driver

Do **not** mock the driver itself. Mock your service instead:

```csharp
var service = new Mock<IReportService>();
// ...
```

If you want to exercise the full path of a component that uses `IOracleObjectStorageFileHub`, route it through an in-memory hub behind the same `IFileHub` abstraction. The driver's own tests use an internal `IOciClient` fake — that abstraction is private to the driver and not meant to be reused from outside.

## Tips

- **Reset between tests** — create a new `MemoryFileHub()` per test. Don't share state.
- **Check `Exists`** after every mutation when writing regression tests — it's the canonical way to assert presence.
- **Don't rely on ordering** from `GetFiles` / `GetDirectories`. Drivers do not guarantee deterministic order.
- **Use `AsReadOnly()` to pin read-only contracts** — wrap the hub passed to a component that must not write, and your test fails fast if it does.

## Async tests

Every async method takes a `CancellationToken`. Use `xunit`'s built-in cancellation or a `CancellationTokenSource`:

```csharp
[Fact]
public async Task ReadAsync_returns_payload()
{
    var hub = new MemoryFileHub();
    var file = await hub.Root.CreateFileAsync("a.txt");
    await file.SetTextAsync("hi");

    var text = await file.ReadAllTextAsync();

    Assert.Equal("hi", text);
}
```
