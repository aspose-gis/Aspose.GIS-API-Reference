---
title: "Klasse NumericFormat"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.NumericFormat Klasse. NumericFormat wird verwendet, um gängige numerische Typen im Text zu formatieren"
type: docs
weight: 3440
url: /de/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` wird verwendet, um gängige numerische Typen im Text zu formatieren.

```csharp
public abstract class NumericFormat
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Konvertiert und versucht sicherzustellen, dass ein numerischer Wert, der in eine Zeichenkette konvertiert wurde, wieder in denselben numerischen Wert zurückgeparst wird. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Konvertiert eine Zahl in einen Festkomma-Text ohne wissenschaftliche Notation. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Konvertiert eine Zahl in die kompaktere Darstellung, entweder Festkomma- oder wissenschaftliche Notation, abhängig vom Zahlentyp und davon, ob ein Präzisionsangabe vorhanden ist. Empfohlen zu verwenden. |

## Bemerkungen

Es gibt drei Typen von `NumericFormat`: General – Festkomma- oder wissenschaftliche Notation. Eine bestimmte Anzahl von Ziffern ist signifikant. RoundTrip – Festkomma- oder wissenschaftliche Notation. Maximal viele Ziffern sind signifikant. Flat – Festkomma-Notation. Eine bestimmte Anzahl von Ziffern ist signifikant.  Ein `NumericFormat` kann über [`IGeometry`](../../aspose.gis.geometries/igeometry/) mittels [`AsText`](../../aspose.gis.geometries/igeometry/astext/) festgelegt werden, um das numerische Format beim Übersetzen einer Geometrie in ihre Well-Known Text (WKT)-Darstellung anzugeben.

### Siehe auch

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


