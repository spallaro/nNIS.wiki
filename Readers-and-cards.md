`PcscReaders` lists the PC/SC readers and waits for cards. A contactless reader shows a CIE placed on it as a card in the reader, so contact and contactless readers are used the same way.

## Listing the readers

```csharp
foreach (string name in PcscReaders.List())
{
    Console.WriteLine(name);
}
```

The list is empty if no reader is connected, and also if the smart card service is not running: Windows stops it when the last reader is unplugged.

## Waiting for a card

`WaitForCard` returns the name of the first reader with a card on it, at once if a card is already there. It also waits for a reader, if there is none: a reader plugged in during the wait is found. `onStateChanged` says which of the two is missing, at the start and at each change:

```csharp
string readerName = PcscReaders.WaitForCard(
    onStateChanged: state => Console.WriteLine(state == ReaderWaitState.NoReader
        ? "Connect a reader..."
        : "Place the CIE on the reader..."));
```

A card that doesn't answer the reader, or that another program holds for itself alone, is not returned: the wait goes on.

## Choosing the reader

With several readers, or a reader with both a contact and a contactless slot (two names in the list), choose which to watch:

```csharp
// The exact name, as List() gives it.
string byName = PcscReaders.WaitForCard("REINER SCT cyberJack RFID basis 0");

// Any condition on the name.
string byFilter = PcscReaders.WaitForCardMatching(
    name => name.Contains("RFID"));
```

The filter is applied again each time the readers are listed, so it also works for readers connected later. The number at the end of a name is given by PC/SC and may change when the reader is moved to another port: a filter is safer than an exact name in a configuration file.

## Waiting for the removal

`WaitForRemoval(readerName)` returns when the reader has no card, or when the reader itself is gone.

## Stopping a wait

All three waits take a `CancellationToken`, and end with `OperationCanceledException`. A wait without a token has no time limit; for one, use a token that expires:

```csharp
using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(30));
try
{
    string readerName = PcscReaders.WaitForCard(cancellationToken: timeout.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("No card in 30 seconds.");
}
```

The readers are listed again every `PcscReaders.PollInterval` (half a second), so a reader plugged in or unplugged may be noticed with that delay.

## The ATR

`PcscTransport.GetAtr()` returns the ATR of the card. For a contactless card it is the one the reader builds. nNIS doesn't use it to recognize a CIE: it is there for logs.
