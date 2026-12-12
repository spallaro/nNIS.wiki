`CieNisReader` sends plain ISO/IEC 7816-4 commands, and stops at the first path that gives the file.

| Step | Command | APDU |
|------|---------|------|
| 1 | SELECT of the IAS application | `00 A4 04 00 0D A0 00 00 00 30 80 00 00 00 09 81 60 01` |
| 2 | READ BINARY of EF.ID_Servizi by SFI, 12 bytes | `00 B0 81 00 0C` |
| 3 | If the card refuses step 2: SELECT of the file, then READ BINARY | `00 A4 02 04 02 10 01`, `00 B0 00 00 0C` |
| 4 | If the IAS application is missing or doesn't have the file: SELECT of the CIE application, then steps 2 and 3 again | `00 A4 04 0C 06 A0 00 00 00 00 39` |

In step 2, `81` is `80` (the command carries a short file identifier) plus the SFI `01`, and `0C` is the 12 bytes asked for.

Step 4 is the path of the official CIE middleware (`IAS::SelectAID_CIE` and `IAS::ReadIdServizi` in [cie-middleware](https://github.com/italia/cie-middleware)).

## An example

Some cards don't have the IAS application. On one of them the reading takes three commands:

```
>> 00 A4 04 00 0D A0 00 00 00 30 80 00 00 00 09 81 60 01
<< 6A 82                                                    IAS application not found
>> 00 A4 04 0C 06 A0 00 00 00 00 39
<< 90 00                                                    CIE application selected
>> 00 B0 81 00 0C
<< 31 32 33 34 35 36 37 38 39 30 31 32 90 00                the NIS, 123456789012
```

The `6A 82` at the start is not an error: it sends the reading to step 4.

## Status words

| SW1 SW2 | What nNIS does |
|---------|----------------|
| `90 00` | Success. |
| `62 82` | End of the file before 12 bytes: takes the data there is, which `ReadNis` then refuses as too short. |
| `61 XX` | More bytes are waiting: asks for them with GET RESPONSE (`00 C0 00 00 XX`), at most 16 times for a command. |
| `6C XX` | Wrong length asked for: sends the command again with `XX`. |
| `69 81`, `69 82`, `69 86`, `6A 81`, `6A 82`, `6A 86`, `6B 00`, `6D 00` | "Not here": tries the next path. |
| Any other, to a read or to the SELECT of the file | Ends the reading with `CardCommandException`. |

A SELECT of an application that fails, with any status word, means that the application is not there. If both are missing, the card is not a CIE: `NotACieException`.

`CieNisReader.DescribeStatusWord(0x6A82)` gives a short description of the common status words (`file or application not found`).

nNIS only reads: no command changes anything on the card, and none uses up the attempts of the PIN.
