The library writes nothing by itself. `CieNisReader` raises `ApduExchanged` after every command, the repeated ones and GET RESPONSE included:

```csharp
var reader = new CieNisReader(transport);
reader.ApduExchanged += (_, exchange) => Console.WriteLine(exchange);
reader.ReadNis();
```

`ToString()` gives one line for each exchange:

```
SELECT IAS application: >> 00 A4 04 00 0D A0 00 00 00 30 80 00 00 00 09 81 60 01 <<  SW=6A 82
SELECT CIE application: >> 00 A4 04 0C 06 A0 00 00 00 00 39 <<  SW=90 00
READ BINARY EF.ID_Servizi (SFI): >> 00 B0 81 00 0C << 31 32 33 34 35 36 37 38 39 30 31 32 SW=90 00
```

For another format, use the parts of the exchange:

```csharp
reader.ApduExchanged += (_, exchange) =>
{
    string meaning = CieNisReader.DescribeStatusWord(exchange.StatusWord);
    Console.WriteLine($"{exchange.Step}: {exchange.StatusWord:X4} ({meaning}), {exchange.Data.Length} bytes");
};
```

The event is raised on the thread that reads, between one command and the next: a slow handler slows down the reading. A command that gets no response, because the card was removed, raises no event: the exception has it in its message.

## The NIS is in the log

The last exchange has the NIS, as ASCII bytes. The second example above doesn't write them: it gives the step, the status word and the number of bytes, which is enough to see which path the card took. Before sending a complete log to someone, replace the digits.
