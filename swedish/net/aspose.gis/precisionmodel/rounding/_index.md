---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS för .NET API-referens"
description: "PrecisionModel method. Returnerar en avrundningsprecisionmodell. Enligt avrundningsprecisionmodellen är endast ett begränsat antal siffror signifikanta"
type: docs
weight: 20
url: /sv/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Returnerar en avrundande precisionmodell. Enligt avrundande precisionmodell är endast ett begränsat antal siffror signifikanta.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| significantDigits | Int32 | Antal signifikanta siffror. |

### Returvärde

Avrundningsprecisionmodell.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antal signifikanta siffror är mindre än 0 eller större än 15. |

## Anmärkningar

När den appliceras på en koordinat används följande kod för att minska precisionen:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Se även

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


