`CieNisReader` doesn't know about PC/SC: it sends its commands through an `IApduTransport`, which has one method.

```csharp
public interface IApduTransport
{
    byte[] Transmit(byte[] command);
}
```

`Transmit` takes a command APDU and returns the whole response, with SW1 and SW2 at the end. It must not handle `61 XX` and `6C XX`: `CieNisReader` does. If the card is gone it should throw `CardRemovedException`, and for any other failure `NisReaderException`, so that the program finds the same exceptions as with `PcscTransport`.

## Android NFC

On Android the card is reached with `IsoDep`:

```csharp
using Android.Nfc;
using Android.Nfc.Tech;

public sealed class IsoDepTransport(IsoDep card) : IApduTransport
{
    public byte[] Transmit(byte[] command)
    {
        try
        {
            return card.Transceive(command)
                ?? throw new NisReaderException("The card gave no response.");
        }
        catch (TagLostException ex)
        {
            throw new CardRemovedException("The card was removed.", ex);
        }
        catch (Java.IO.IOException ex)
        {
            throw new NisReaderException($"Transmission failed: {ex.Message}", ex);
        }
    }
}
```

Call `Connect()` on the `IsoDep` first, and read on a thread other than that of the user interface. This example compiles, but has not been tried on a phone.

## A simulated card

In the tests of a program, a simulated card replaces the reader:

```csharp
public sealed class SimulatedCie(string nis) : IApduTransport
{
    public byte[] Transmit(byte[] command) => Hex.Format(command) switch
    {
        // SELECT of the IAS application: found.
        "00 A4 04 00 0D A0 00 00 00 30 80 00 00 00 09 81 60 01" => [0x90, 0x00],
        // READ BINARY by SFI: the NIS.
        "00 B0 81 00 0C" => [.. System.Text.Encoding.ASCII.GetBytes(nis), 0x90, 0x00],
        // Anything else: instruction not supported.
        _ => [0x6D, 0x00],
    };
}
```

```csharp
Nis nis = new CieNisReader(new SimulatedCie("123456789012")).ReadNis();
Console.WriteLine(nis);     // 123456789012
```

With other digits or other status words it also simulates the cases that are hard to have with a real card: `new SimulatedCie("12345678901X")` gives `InvalidNisException`.
