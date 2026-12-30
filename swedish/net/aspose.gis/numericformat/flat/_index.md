---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS för .NET API-referens"
description: "NumericFormat-metoden. Konverterar ett tal till en fastpunktstext utan vetenskaplig notation"
type: docs
weight: 20
url: /sv/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Konverterar ett tal till fastpunktstext utan vetenskaplig notation.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| significantDigits | Int32 | Antal signifikanta siffror. Den maximala tillgängliga precisionen är "308" |

### Returvärde

Avrundningsprecisionens specifikator.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antalet signifikanta siffror är mindre än 0 eller större än 308. |

## Anmärkningar

Intern kod genererar talsträngar för WKT via: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) beslut.

### Se även

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


