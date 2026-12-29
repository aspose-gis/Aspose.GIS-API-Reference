---
title: "Klasse PrecisionModel"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.PrecisionModel Klasse. PrecisionModel gibt eine Anzahl signifikanter Stellen in einer Koordinate an."
type: docs
weight: 3700
url: /de/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` gibt eine Anzahl signifikanter Stellen in einer Koordinate an.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Gibt ein exaktes Präzisionsmodell zurück. Laut exaktem Präzisionsmodell sind alle Stellen eines double-Werts signifikant. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Ruft einen Wert ab, der angibt, ob dieses Präzisionsmodell exakt ist. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Ruft einen Wert ab, der angibt, ob dieses Präzisionsmodell rundet. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Ruft die Anzahl signifikanter Stellen in einem Präzisionsmodell ab, falls es rundet. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Gibt ein rundendes Präzisionsmodell zurück. Laut rundendem Präzisionsmodell sind nur eine begrenzte Anzahl von Stellen signifikant. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Dient als Standard-Hashfunktion. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Implementiert den Operator ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Implementiert den Operator !=. |

## Bemerkungen

Es gibt zwei Arten von PrecisionModel: Exakte `PrecisionModel` (alle Stellen sind signifikant); Gerundete `PrecisionModel` (einige Stellen sind signifikant). Eine `PrecisionModel` kann zu [`VectorLayer`](../vectorlayer/) über [`DriverOptions`](../driveroptions/) gesetzt werden, um Koordinaten beim Schreiben oder Lesen von Geometrien zu runden.

### Siehe auch

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


