<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://docs.testably.org/img/testably-dark.svg">
    <img src="https://docs.testably.org/img/testably-light.svg" width="120" height="120" alt="Testably">
  </picture>
</p>

<h3 align="center">Open-source testing libraries for .NET</h3>

<p align="center">
  Tests that read like the sentence you had in mind.<br>
  <a href="https://docs.testably.org">Documentation</a> · <a href="https://github.com/sponsors/Testably">Sponsor</a>
</p>

Mock the file system and the clock, fake any dependency without reflection, and get failure messages that explain themselves. Three libraries, each useful on its own, better together.

## What makes your code hard to test?

<table>
  <tr>
    <td width="33%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://docs.testably.org/img/testably-abstractions-dark.svg">
        <img src="https://docs.testably.org/img/testably-abstractions-light.svg" width="40" height="40" alt="">
      </picture>
      <h3><a href="https://github.com/Testably/Testably.Abstractions">Testably.Abstractions</a></h3>
      <p><i>“It reads files, checks the date or rolls a dice.”</i></p>
      <p><b>Mock the unmockable.</b> Inject <code>IFileSystem</code>, <code>ITimeSystem</code> and <code>IRandomSystem</code>. Swap in in-memory mocks for tests.</p>
      <p><a href="https://www.nuget.org/packages/Testably.Abstractions.Testing"><img src="https://img.shields.io/nuget/v/Testably.Abstractions.Testing" alt="NuGet"></a></p>
      <p><a href="https://docs.testably.org/Abstractions/">Get started →</a></p>
    </td>
    <td width="33%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://docs.testably.org/img/awexpect-dark.svg">
        <img src="https://docs.testably.org/img/awexpect-light.svg" width="40" height="40" alt="">
      </picture>
      <h3><a href="https://github.com/Testably/aweXpect">aweXpect</a></h3>
      <p><i>“When it fails, I can't tell why.”</i></p>
      <p><b>Readable, AOT-ready assertions.</b> Every expectation is awaited, for values, tasks, streams and exceptions alike.</p>
      <p><a href="https://www.nuget.org/packages/aweXpect"><img src="https://img.shields.io/nuget/v/aweXpect" alt="NuGet"></a></p>
      <p><a href="https://docs.testably.org/aweXpect/">Get started →</a></p>
    </td>
    <td width="33%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://docs.testably.org/img/mockolate-dark.svg">
        <img src="https://docs.testably.org/img/mockolate-light.svg" width="40" height="40" alt="">
      </picture>
      <h3><a href="https://github.com/Testably/Mockolate">Mockolate</a></h3>
      <p><i>“It needs a collaborator I don't want in the test.”</i></p>
      <p><b>AOT-ready mocking for .NET.</b> Source-generated mocks, set up with regular method calls. No reflection, no proxies.</p>
      <p><a href="https://www.nuget.org/packages/Mockolate"><img src="https://img.shields.io/nuget/v/Mockolate" alt="NuGet"></a></p>
      <p><a href="https://docs.testably.org/Mockolate/">Get started →</a></p>
    </td>
  </tr>
</table>

## One test, three libraries

A service that exports a report to disk and notifies the team. No temp folder, no hand-written fake, no guessing what failed.

```csharp
[Test]
public async Task Export_WritesReportAndNotifiesTeam()
{
    MockFileSystem fileSystem = new();                    // Testably.Abstractions
    INotifier notifier = INotifier.CreateMock();          // Mockolate
    ReportService sut = new(fileSystem, notifier);

    await sut.ExportAsync("Q3");

    await That(fileSystem).HasFile("reports/Q3.json");    // aweXpect.Testably
    await That(notifier.Mock.Verify.Send("Report Q3 exported")).Once(); // aweXpect.Mockolate
}
```

## aweXpect extensions

| Package | Verifies |
|---|---|
| [aweXpect.Json](https://docs.testably.org/aweXpect/extensions/aweXpect.Json/) | JSON by its structure, ignoring whitespace and property order |
| [aweXpect.Logging](https://docs.testably.org/aweXpect/extensions/aweXpect.Logging/) | what your code logged with `Microsoft.Extensions.Logging` |
| [aweXpect.Mockolate](https://docs.testably.org/aweXpect/extensions/aweXpect.Mockolate/) | the interactions with a Mockolate mock |
| [aweXpect.Reflection](https://docs.testably.org/aweXpect/extensions/aweXpect.Reflection/) | architecture and naming conventions |
| [aweXpect.Snapshots](https://docs.testably.org/aweXpect/extensions/aweXpect.Snapshots/) | large or generated output and the public API of an assembly |
| [aweXpect.Testably](https://docs.testably.org/aweXpect/extensions/aweXpect.Testably/) | the state of a `MockFileSystem` and `MockTimeSystem` |
| [aweXpect.Web](https://docs.testably.org/aweXpect/extensions/aweXpect.Web/) | HTTP requests and responses |
| [aweXpect.Xml](https://docs.testably.org/aweXpect/extensions/aweXpect.Xml/) | XML by its content, ignoring attribute order and whitespace |

Use [aweXpect.Chronology](https://docs.testably.org/aweXpect/chronology/) to write `5.Seconds()` or `24.December(2024)` instead of `TimeSpan.FromSeconds(5)` or `new DateTime(2024, 12, 24)`. It works on its own, also without aweXpect.

---

<p align="center">Free and open source under the <a href="https://opensource.org/license/mit">MIT license</a>.</p>
