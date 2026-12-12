The errors of the readers and of the card are exceptions that derive from `NisReaderException`:

| Exception | When | What to do |
|-----------|------|------------|
| `NoReaderException` | The reader is not there, or the smart card service is not running. | Wait for the card again. |
| `CardRemovedException` | The card left the reader, or was reset, before the reading was complete. | Ask to place it again. |
| `NotACieException` | The card has neither the IAS nor the CIE application. | It is another card: say so. |
| `CardCommandException` | The card answered with an error status word (`StatusWord`, `Exchange`). | Try again; if it repeats, look at the APDUs. |
| `InvalidNisException` | EF.ID_Servizi is not 12 ASCII digits (`Content` has the bytes read). | The card can't be used. |
| `NisReaderException` itself | Any other failure, for example a communication error. | Ask to place the card again. |

Not from `NisReaderException`: `OperationCanceledException` when a wait is cancelled, `ArgumentNullException` for a missing argument, and `ObjectDisposedException` for a `PcscTransport` used after `Dispose`.

```csharp
try
{
    using var transport = new PcscTransport(readerName);
    Console.WriteLine($"NIS: {new CieNisReader(transport).ReadNis()}");
}
catch (NotACieException)
{
    Console.WriteLine("This card is not a CIE.");
}
catch (InvalidNisException)
{
    Console.WriteLine("The NIS of this card is not valid.");
}
catch (NisReaderException ex)
{
    Console.WriteLine($"Place the card again. ({ex.Message})");
}
```

## A card removed too early

Not every reader says that the card was removed. Some report a card taken away in the middle of a command as another error, which nNIS passes on as it is: a REINER SCT cyberJack RFID basis on Windows has given `CommunicationDataLost` and the Windows error 1112 (a plain `NisReaderException`), and `ReaderUnavailable` (a `NoReaderException`, although the reader was there).

So don't rely on `CardRemovedException` alone: treat the other exceptions as in the example above, where everything that isn't about the content of the card ends with "place the card again". Then call `WaitForRemoval` and `WaitForCard`, which start again whatever the cause was.

The original PC/SC error is in `InnerException`.

## Messages

The messages are in English and meant for logs. That of `InvalidNisException` has the bytes read, and that of `CardCommandException` the step and the status word.
