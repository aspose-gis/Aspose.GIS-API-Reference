---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "NumericFormat‑methode. Converteert een getal naar een vaste‑punt‑tekst zonder wetenschappelijke notatie."
type: docs
weight: 20
url: /nl/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Converteert een getal naar een vaste-komma-tekst zonder wetenschappelijke notatie.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| significanteCijfers | Int32 | Aantal significante cijfers. De maximaal beschikbare precisie is "308". |

### Retourwaarde

De afrondings‑precisie‑specificatie.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal significante cijfers is kleiner dan 0 of groter dan 308. |

## Opmerkingen

Intern genereert de code getal‑strings voor WKT via: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) beslissing.

### Zie ook

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


