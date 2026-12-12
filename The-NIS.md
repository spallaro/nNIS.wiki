The **NIS** (Numero Identificativo Servizi) is the content of the file EF.ID_Servizi of the CIE: 12 decimal digits, written as ASCII.

| | |
|-|-|
| File identifier | `10 01` |
| Short file identifier (SFI) | `01` |
| Content | 12 bytes, each from `30` to `39` |
| Access | Free: no PIN, no CAN, no secure messaging |

The card lets anyone read it, so that a service can recognize a card with a tap: a turnstile, a time clock, a loyalty program.

## What it identifies

The NIS identifies the **card**, not the person. A new card has a new NIS: a service that stores the NIS of its users needs a way to replace it when the card is renewed or lost.

It contains nothing about the holder. The name, the photo and the other data of the document are elsewhere on the card and are protected; nNIS doesn't read them.

## What it doesn't prove

Reading a NIS proves nothing about the card being genuine:

* it is not signed by itself, and nNIS does not check that the card is authentic;
* anyone who has been near the card with a reader may know it;
* a crafted card can answer with any 12 digits.

So a NIS is like a number printed on a badge. **Don't use it alone to authenticate a person** or to protect something of value: for that, use the authentication with the PIN, or verify the document.

## Privacy

A NIS is the same at every reading, so it can be used to follow a card from one place to another. Treat it as personal data: store it only if the service needs it, and keep it out of the logs (see [Logging the APDUs](Logging-the-APDUs)).

## The `Nis` type

A `Nis` object always holds 12 digits: there is no way to make one with something else.

```csharp
if (Nis.TryParse("123456789012", out Nis? nis))
{
    Console.WriteLine(nis.Value);       // 123456789012
}

Nis.TryParse("12345", out _);           // false: not 12 digits
Nis.FromBytes("123456789012"u8);        // from the bytes of the file
```

Two `Nis` with the same digits are equal with `Equals`, and have the same hash code, so they work as keys of a dictionary. `==` compares the references: use `Equals`, or compare `Value`. Keep the value as text, not as a number: it may start with zeros.
