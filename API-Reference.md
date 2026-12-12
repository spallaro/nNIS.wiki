Everything is in the namespace `nNIS`.

## Object CieNisReader
Reads the NIS through a transport. Not thread-safe: use one for each card.

| Member | Type | Description |
|--------|------|-------------|
| `CieNisReader(IApduTransport transport)` | | The reader of the card reached by `transport`. |
| `ReadNis()` | `Nis` | Reads EF.ID_Servizi and checks that it is 12 digits. |
| `ReadIdServizi()` | `byte[]` | Reads EF.ID_Servizi as it is, without the check. |
| `ApduExchanged` | event, `EventHandler<ApduExchange>` | Raised after every command, with the response. |
| `DescribeStatusWord(ushort statusWord)` | static, `string` | A short description of a status word. |

| Field | Value | Description |
|-------|-------|-------------|
| `IasAid` | `A0 00 00 00 30 80 00 00 00 09 81 60 01` | The AID of the IAS application. |
| `CieAid` | `A0 00 00 00 00 39` | The AID of the CIE application. |
| `IdServiziFileId` | `0x1001` | The file identifier of EF.ID_Servizi. |
| `IdServiziSfi` | `0x01` | Its short file identifier. |

See [Commands sent to the card](Commands-sent-to-the-card).

## Object Nis
A NIS: always 12 digits.

| Member | Type | Description |
|--------|------|-------------|
| `Value` | `string` | The 12 digits. |
| `FromBytes(ReadOnlySpan<byte> content)` | static, `Nis` | From the content of the file; `InvalidNisException` if it is not 12 ASCII digits. |
| `TryFromBytes(ReadOnlySpan<byte> content, out Nis? nis)` | static, `bool` | The same, with `false` instead of the exception. |
| `TryParse(string? text, out Nis? nis)` | static, `bool` | From text. |
| `Equals`, `GetHashCode` | | By value. |
| `ToString()` | `string` | The 12 digits. |
| `Length` | `12` | The number of digits. |

## Static class PcscReaders
| Member | Type | Description |
|--------|------|-------------|
| `List()` | `IReadOnlyList<string>` | The names of the connected readers. |
| `WaitForCard(string? readerName = null, Action<ReaderWaitState>? onStateChanged = null, CancellationToken cancellationToken = default)` | `string` | Waits for a card on a reader, or on any, and returns the name of the reader. |
| `WaitForCardMatching(Func<string, bool>? readerFilter, Action<ReaderWaitState>? onStateChanged = null, CancellationToken cancellationToken = default)` | `string` | The same, on the readers whose name satisfies the filter. |
| `WaitForRemoval(string readerName, CancellationToken cancellationToken = default)` | `void` | Waits until the reader has no card, or is gone. |
| `PollInterval` | `TimeSpan` | How often the readers are listed again during a wait: half a second. |

See [Readers and cards](Readers-and-cards).

## Enum ReaderWaitState
| Value | Description |
|-------|-------------|
| `NoReader` | No reader, or not the one asked for: waiting for it. |
| `WaitingForCard` | A reader is connected: waiting for a card on it. |

## Object PcscTransport
The connection to the card on a PC/SC reader, in shared mode. Implements `IApduTransport` and `IDisposable`.

| Member | Type | Description |
|--------|------|-------------|
| `PcscTransport(string readerName)` | | Connects to the card on the reader. |
| `ReaderName` | `string` | The name of the reader. |
| `GetAtr()` | `byte[]` | The ATR of the card. |
| `Transmit(byte[] command)` | `byte[]` | Sends a command APDU and returns the response. |
| `Dispose()` | `void` | Disconnects, leaving the card as it is. |

## Interface IApduTransport
| Member | Type | Description |
|--------|------|-------------|
| `Transmit(byte[] command)` | `byte[]` | Sends a command APDU and returns the whole response, status word included. |

See [Other channels and tests](Other-channels-and-tests).

## Object ApduExchange
A command and its response.

| Member | Type | Description |
|--------|------|-------------|
| `ApduExchange(string step, byte[] command, byte[] response)` | | Copies the two arrays; `ArgumentException` if the response has less than 2 bytes. |
| `Step` | `string` | What the command is for, for example `SELECT IAS application`. |
| `Command` | `ReadOnlyMemory<byte>` | The command, as sent. |
| `Response` | `ReadOnlyMemory<byte>` | The whole response. |
| `Data` | `ReadOnlyMemory<byte>` | The response without the status word. |
| `SW1`, `SW2` | `byte` | The two status bytes. |
| `StatusWord` | `ushort` | The status word as one number: `0x9000` for success. |
| `ToString()` | `string` | One line with the step, the command, the data and the status word. |

## Static class Hex
| Member | Type | Description |
|--------|------|-------------|
| `Format(ReadOnlySpan<byte> bytes)` | `string` | Uppercase hexadecimal pairs separated by spaces: `00 A4 04 00`. |

## Exceptions
| Exception | Base | Members of its own |
|-----------|------|--------------------|
| `NisReaderException` | `Exception` | |
| `NoReaderException` | `NisReaderException` | |
| `CardRemovedException` | `NisReaderException` | |
| `NotACieException` | `NisReaderException` | |
| `CardCommandException` | `NisReaderException` | `StatusWord` (`ushort`), `Exchange` (`ApduExchange`) |
| `InvalidNisException` | `NisReaderException` | `Content` (`byte[]`) |

See [Errors](Errors).
