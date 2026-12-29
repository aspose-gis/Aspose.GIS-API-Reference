---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "NumericFormat-Methode. Konvertiert eine Zahl in einen Festkomma-Text ohne wissenschaftliche Notation."
type: docs
weight: 20
url: /de/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Konvertiert eine Zahl in einen Festkomma-Text ohne wissenschaftliche Notation.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| significantDigits | Int32 | Anzahl signifikanter Stellen. Die maximal verfügbare Präzision beträgt "308". |

### Rückgabewert

Der Rundungs-Präzisions-Specifier.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Die Anzahl signifikanter Stellen ist kleiner als 0 oder größer als 308. |

## Bemerkungen

Interner Code erzeugt Zahlstrings für WKT über: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) Entscheidung.

### Siehe auch

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


