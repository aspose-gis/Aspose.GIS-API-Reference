---
title: "Klasse NumericFormat"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.NumericFormat klasse. NumericFormat wordt gebruikt om algemene numerieke types in tekst te formatteren"
type: docs
weight: 3440
url: /nl/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` wordt gebruikt om algemene numerieke types in tekst te formatteren.

```csharp
public abstract class NumericFormat
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Converteert en probeert te waarborgen dat een numerieke waarde die naar een tekenreeks is geconverteerd, weer wordt geparseerd naar dezelfde numerieke waarde. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Converteert een getal naar een vaste-komma-tekst zonder wetenschappelijke notatie. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Converteert een getal naar de compactere van zowel vaste-komma- als wetenschappelijke notatie, afhankelijk van het type getal en of er een precisiespecificatie aanwezig is. Aanbevolen voor gebruik. |

## Opmerkingen

Er zijn drie typen `NumericFormat`: General - vaste-komma- of wetenschappelijke notatie. Een bepaald aantal cijfers is significant. RoundTrip - vaste-komma- of wetenschappelijke notatie. Het maximale aantal cijfers is significant. Flat - vaste-komma-notatie. Een bepaald aantal cijfers is significant. Een `NumericFormat` kan worden ingesteld op [`IGeometry`](../../aspose.gis.geometries/igeometry/) via [`AsText`](../../aspose.gis.geometries/igeometry/astext/) om het numerieke formaat op te geven bij het vertalen van geometrie naar zijn Well-Known Text (WKT)-representatie.

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


