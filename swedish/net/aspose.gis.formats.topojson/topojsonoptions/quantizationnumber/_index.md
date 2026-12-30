---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS för .NET API-referens"
description: "TopoJsonOptions-egenskap. Anger kvantiseringsnummer som ska användas för att kvantisera koordinater och delta-koda bågar i utgående TopoJSON"
type: docs
weight: 50
url: /sv/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Anger kvantiseringsnummer som ska användas för att kvantisera koordinater och delta-koda bågar i utdata-TopoJSON.

```csharp
public int? QuantizationNumber { get; set; }
```

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Argumentet är mindre än två. |

## Anmärkningar

Detta är ett skrivalternativ – det påverkar inte läsning. Detta alternativ är ömsesidigt uteslutande med [`Transform`](../transform/) – endast ett av dessa två alternativ kan vara icke-`null`. Om detta inte är `null` – kvantiseras utgående TopoJSON-koordinater och bågar delta-kodas med det angivna kvantiseringsnumret. Kvantiseringsnumret bestämmer det maximala antalet uttryckbara värden per dimension i de resulterande kvantiserade koordinaterna; vanligtvis väljs en tiopotens. Standardvärdet är `null`.

### Se även

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


