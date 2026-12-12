Reading takes three steps: wait for a card, connect to it, read.

```csharp
string readerName = PcscReaders.WaitForCard();          // 1. the reader with a card on it
using var transport = new PcscTransport(readerName);    // 2. the connection to the card
var reader = new CieNisReader(transport);
Nis nis = reader.ReadNis();                             // 3. the NIS
Console.WriteLine($"NIS: {nis.Value}");
```

`PcscTransport` is `IDisposable`: dispose it as soon as the reading is over. It belongs to one card: when the card leaves the reader, make a new one. The same goes for `CieNisReader`, which is not thread-safe.

`ReadNis()` checks that the file has 12 digits. `ReadIdServizi()` returns its bytes as they are, without the check.

## One card after another

After a reading, wait for the card to be removed: otherwise `WaitForCard` returns at once with the same card.

```csharp
using var cancellation = new CancellationTokenSource();
Console.CancelKeyPress += (_, e) =>
{
    e.Cancel = true;
    cancellation.Cancel();
};

try
{
    while (true)
    {
        string readerName = PcscReaders.WaitForCard(cancellationToken: cancellation.Token);
        try
        {
            using var transport = new PcscTransport(readerName);
            Console.WriteLine($"NIS: {new CieNisReader(transport).ReadNis()}");
        }
        catch (NisReaderException ex)
        {
            Console.WriteLine($"Not read: {ex.Message}");
        }
        PcscReaders.WaitForRemoval(readerName, cancellation.Token);
    }
}
catch (OperationCanceledException)
{
    Console.WriteLine("Stopped.");
}
```

A reading that fails doesn't end the loop: the next card, or the same one placed again, is read from the start. [Errors](Errors) has the exceptions one by one.

## Without blocking the user interface

Every method is synchronous: PC/SC has no asynchronous calls. In a program with a window, run the work on another thread:

```csharp
static Task<Nis> ReadNisAsync(CancellationToken token) => Task.Run(() =>
{
    string readerName = PcscReaders.WaitForCard(cancellationToken: token);
    using var transport = new PcscTransport(readerName);
    return new CieNisReader(transport).ReadNis();
}, token);
```

The token stops the wait for the card. The reading itself is a few commands and can't be cancelled.
