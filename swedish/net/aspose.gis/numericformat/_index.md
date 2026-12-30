---
title: "Klass NumericFormat"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.NumericFormat-klass. NumericFormat används för att formatera vanliga numeriska typer i text"
type: docs
weight: 3440
url: /sv/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` används för att formatera vanliga numeriska typer i text.

```csharp
public abstract class NumericFormat
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Konverterar och försöker säkerställa att ett numeriskt värde som konverteras till en sträng kan parsas tillbaka till samma numeriska värde. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Konverterar ett tal till fastpunktstext utan vetenskaplig notation. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Konverterar ett tal till den mer kompakta av antingen fastpunkt- eller vetenskaplig notation, beroende på talets typ och om en precision specificerare finns. Rekommenderas att använda. |

## Anmärkningar

Det finns tre typer av `NumericFormat`: General - fastpunkt eller vetenskaplig notation. Ett visst antal siffror är signifikanta. RoundTrip - fastpunkt eller vetenskaplig notation. Max antal siffror är signifikanta. Flat - fastpunktnotation. Ett visst antal siffror är signifikanta.  En `NumericFormat` kan sättas till [`IGeometry`](../../aspose.gis.geometries/igeometry/) via [`AsText`](../../aspose.gis.geometries/igeometry/astext/) för att ange det numeriska formatet när geometrin översätts till dess Well-Known Text (WKT)-representation.

### Se även

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


