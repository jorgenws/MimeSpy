![MimeSpy](https://raw.githubusercontent.com/jorgenws/MimeSpy/main/mimespy.png)

Detect a file's format and MIME type from its content, using the UK National Archives' [PRONOM](https://www.nationalarchives.gov.uk/PRONOM/) signatures.

```
dotnet add package MimeSpy
```

## Why

Most .NET MIME sniffers carry a small, hand-maintained list of magic bytes. MimeSpy instead reads PRONOM's own DROID and container signature files — the registry professional archivists use — so it identifies 1000+ formats, tells apart look-alikes that share a header (docx vs xlsx vs plain zip, DNG vs plain TIFF), and gives you PRONOM's PUID, name, extensions and MIME type for each match. A new format is a data update, not new code.

It also splits detection by how much of the file you have: a cheap header-only guess when you've only read the start, and a full, container-aware confirmation when you have the whole file.

## Examples

Guess from a partial read — the practical "what kind of file is this?":

```csharp
var spy = new MimeSpy();

foreach (var result in spy.Spy(bytes))
{
    Console.WriteLine($"{result.MimeType} ({string.Join(", ", result.Extensions)}): {result.Name} ({result.Puid}), {result.Match} match");
}
```

Confirm from the complete file — real end-of-file checks and ZIP/OLE2 disambiguation (`Investigate(Stream)` streams a 50 GB file about as cheaply as a 5 MB one):

```csharp
IReadOnlyList<Dossier> results = spy.Investigate(stream);
```

`results[0]` is the best single answer; the same bytes can genuinely match more than one format, so you may get several. `Stream` overloads have async twins (`SpyAsync` / `InvestigateAsync`).

Only ingest one category? Scope the instance so it skips the rest of the catalog (also 5-10× faster):

```csharp
var spy = new MimeSpy(new MimeSpyOptions { MimeTypes = ["image/"] });
```

A stateless instance is safe to share — register it as a singleton:

```csharp
services.AddSingleton<IMimeSpy, MimeSpy>();
```

## Details

The design decisions — why `Spy` and `Investigate` are split, how big files are read in bounded windows, how matches are ranked and tied, how `MimeSpyOptions` filtering works, and how the MIME-type data is sourced and corrected — are recorded as ADRs in [docs/adr/](docs/adr/).

## Building & testing

```
dotnet build
dotnet test
```

Tests use xunit v3 on the Microsoft.Testing.Platform runner. `MimeSpy.Tests` is hand-built byte arrays; `MimeSpy.IntegrationTests` runs `Investigate()` against real sample files under `Fixtures/`; `MimeSpy.Benchmarks` holds the BenchmarkDotNet suite (and a comparison against [Mime-Detective](https://github.com/MediatedCommunications/Mime-Detective)). See [docs/releasing.md](docs/releasing.md) to cut a NuGet release.

## License

The code is [MIT](LICENSE). The embedded PRONOM signature files under [Resources/](Resources/) are The National Archives' data, under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) — see the ADRs under [docs/adr/](docs/adr/) for how that data is used.
