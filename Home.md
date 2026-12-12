nNIS is a .NET library that reads the NIS (Numero Identificativo Servizi) of the Italian electronic identity card (CIE 3.0) with a PC/SC reader, contactless or contact, without the PIN. The [README](https://github.com/spallaro/nNIS#readme) has the overview; this wiki is the guide.

It describes the latest version. What changed from one version to another is in the [CHANGELOG](https://github.com/spallaro/nNIS/blob/main/CHANGELOG.md).

## Quick start

```
dotnet add package nNIS
```

```csharp
using nNIS;

string readerName = PcscReaders.WaitForCard();
using var transport = new PcscTransport(readerName);
Nis nis = new CieNisReader(transport).ReadNis();
Console.WriteLine($"NIS: {nis}");
```

## Guide

The examples assume `using nNIS;` and the implicit usings of the .NET SDK. The NIS shown, `123456789012`, is made up.

1. [The NIS](The-NIS): what it is, and what it doesn't prove.
2. [Reading the NIS](Reading-the-NIS): the three steps, one card or many, without blocking the user interface.
3. [Readers and cards](Readers-and-cards): listing the readers, waiting for a card and for its removal.
4. [Commands sent to the card](Commands-sent-to-the-card): the APDUs, and the fallbacks.
5. [Errors](Errors): the exceptions, and what to do with each.
6. [Logging the APDUs](Logging-the-APDUs): following the exchanges with the card.
7. [Other channels and tests](Other-channels-and-tests): a card reached without PC/SC, or a simulated one.
8. [Platforms, AOT and trimming](Platforms,-AOT-and-trimming): the frameworks, the operating systems, Native AOT.

## More

* [API Reference](API-Reference): the classes and their members, in tables.
* [Command-line tool](Command-line-tool): `nNIS.Cli`, its options and exit codes.
* [Building and testing](Building-and-testing): the tests, the package, the static analysis.

To report a security problem, see [SECURITY.md](https://github.com/spallaro/nNIS/blob/main/SECURITY.md).
