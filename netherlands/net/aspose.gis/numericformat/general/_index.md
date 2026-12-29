---
title: "NumericFormat.General"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "NumericFormat‑methode. Converteert een getal naar de compactere van zowel vaste‑punt‑ als wetenschappelijke notatie, afhankelijk van het type getal en of er een precisiespecificatie aanwezig is. Aanbevolen om te gebruiken."
type: docs
weight: 30
url: /nl/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Converteert een getal naar de compactere van zowel vaste-komma- als wetenschappelijke notatie, afhankelijk van het type getal en of er een precisiespecificatie aanwezig is. Aanbevolen voor gebruik.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| precisie | Int32 | De precisie bepaalt het maximale aantal significante cijfers dat in de resultaattekenreeks kan voorkomen. Als de precisie nul is, wordt de waarde "15" gebruikt. De maximaal beschikbare precisie is "17". |

### Retourwaarde

De algemene notatie‑specificatie.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal significante cijfers is kleiner dan 0 of groter dan 17. |

## Opmerkingen

Internaal genereert de code getal‑tekenreeksen voor WKT via: coordinate.ToString("G", CultureInfo.InvariantCulture).

### Zie ook

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


