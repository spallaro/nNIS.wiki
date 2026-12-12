`nNIS.Cli` waits for a card, reads its NIS, waits for the card to be removed and starts again, until Ctrl+C. It is in the repository, not in the package, and runs on .NET 6, 8 and 10:

```
dotnet run --project nNIS.Cli -f net10.0
dotnet run --project nNIS.Cli -f net10.0 -- --once --reader cyberJack
```

It writes every APDU in hexadecimal, with SW1 SW2 and their meaning:

```
Readers:
  REINER SCT cyberJack RFID basis 0
Place the CIE on the reader... (Ctrl+C to exit)

Card on "REINER SCT cyberJack RFID basis 0".
ATR: 3B 8F 80 01 80 31 80 65 49 54 4A 34 43 12 0F FF 82 90 00 8A
[SELECT IAS application]
  >> 00 A4 04 00 0D A0 00 00 00 30 80 00 00 00 09 81 60 01
  << (no data)
     SW1 SW2 = 6A 82 (file or application not found)
[SELECT CIE application]
  >> 00 A4 04 0C 06 A0 00 00 00 00 39
  << (no data)
     SW1 SW2 = 90 00 (success)
[READ BINARY EF.ID_Servizi (SFI)]
  >> 00 B0 81 00 0C
  << 31 32 33 34 35 36 37 38 39 30 31 32
     SW1 SW2 = 90 00 (success)

NIS: 123456789012

Remove the card to read another one.
```

## Options

| Option | |
|--------|-|
| `-r`, `--reader <text>` | Watch only the readers whose name contains `<text>` (case ignored). |
| `-1`, `--once` | Read one card and exit; the exit code says how it went. |
| `-q`, `--quiet` | Don't log the APDUs. |
| `-l`, `--list` | List the readers and exit. |
| `-h`, `--help` | Show the help. |

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | The NIS was read; or the tool was stopped, without `--once`. |
| `-1` | Unknown option, or a missing value. |
| `-2` | Stopped before a NIS was read, with `--once`. |
| `-10` | Reader error. |
| `-11` | Card removed before the reading was complete. |
| `-20` | Not a CIE. |
| `-30` | The card answered with an error status word. |
| `-31` | EF.ID_Servizi is not 12 ASCII digits. |

A card removed too early may also give `-10`, with the readers that report it as another error: see [Errors](Errors).

On Linux and macOS an exit code is a byte, so the shell sees 256 plus the code: `-30` is 226.

## A single executable

On .NET 8 and 10 the tool can be published in Native AOT, as one executable that doesn't need the .NET runtime:

```powershell
$env:PATH += ";C:\Program Files (x86)\Microsoft Visual Studio\Installer"
dotnet publish nNIS.Cli -c Release -f net10.0 -r win-x64
```

On Windows the native link step needs the Visual Studio C++ build tools, and `vswhere.exe` on the `PATH` (the first line; a Visual Studio Developer PowerShell already has it).
