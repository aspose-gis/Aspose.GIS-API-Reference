---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "PrecisionModel-methode. Retourneert een afrondingsprecisiemodel. Volgens het afrondingsprecisiemodel zijn slechts een beperkt aantal cijfers significant"
type: docs
weight: 20
url: /nl/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Retourneert een afrondend precisiemodel. Volgens het afrondende precisiemodel zijn slechts een beperkt aantal cijfers significant.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| significanteCijfers | Int32 | Aantal significante cijfers. |

### Retourwaarde

Afrondingsprecisiemodel.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal significante cijfers is kleiner dan 0 of groter dan 15. |

## Opmerkingen

Wanneer toegepast op een coördinaat, wordt de volgende code gebruikt om de precisie te verminderen:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Zie ook

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


