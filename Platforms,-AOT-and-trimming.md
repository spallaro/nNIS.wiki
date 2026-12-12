The package targets .NET 10, 8 and 6, and .NET Framework 4.7.2 and 4.6.2, with the same API on all of them. It depends on [PCSC](https://github.com/danm-de/pcsc-sharp), the PC/SC wrapper, and on .NET Framework also on `System.Memory`.

* **Native AOT** (.NET 8 and 10): the library is marked AOT compatible. Publishing gives the warning IL2104 for the `PCSC` assembly, which is not marked for trimming; the [command-line tool](Command-line-tool) published this way reads a CIE.
* **Trimming** (.NET 6 and later): the library is marked trimmable and passes the trim analyzer.
* **Debugging**: the PDBs are embedded in the assemblies, with the sources.

## Operating systems

| System | PC/SC | |
|--------|-------|-|
| Windows | WinSCard, part of the system | Tried with a real CIE and a contactless reader. |
| Linux | [PC/SC-lite](https://pcsclite.apdu.fr/), with the `pcscd` service running and the driver of the reader | Supported by `PCSC`; not tried yet with nNIS. |
| macOS | The PC/SC of the system | Supported by `PCSC`; not tried yet with nNIS. |

If it works for you on Linux or macOS, or if it doesn't, an [issue](https://github.com/spallaro/nNIS/issues) that says so is welcome.

Where there is no PC/SC, as on Android, the library works through [another channel](Other-channels-and-tests).
