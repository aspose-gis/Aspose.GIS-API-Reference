---
title: "Klasse Extent"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Extent Klasse. Eine zweidimensionale räumliche Begrenzungsbox"
type: docs
weight: 1610
url: /de/net/aspose.gis/extent/
---
## Extent class

Eine zweidimensionale räumliche Begrenzungsbox.

```csharp
public class Extent : IEquatable<Extent>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Extent](extent/#constructor)() | Erstellt eine neue Instanz. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Erstellt eine neue Instanz. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Erstellt eine neue Instanz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Mitte des Extents. |
| [Height](../../aspose.gis/extent/height/) { get; } | Höhe des Extents. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Bestimmt, ob dieses `Extent` gültig ist. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) assoziiert mit diesem Ausdehnungsbereich. Kann `null` sein, wenn [`SpatialReferenceSystem`](./spatialreferencesystem/) unbekannt ist. Verwenden Sie [`GetTransformed`](./gettransformed/), um den Ausdehnungsbereich zwischen unterschiedlichen räumlichen Bezugssystemen zu transformieren. |
| [Width](../../aspose.gis/extent/width/) { get; } | Breite des Ausdehnungsbereichs. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Maximaler Wert der X-Koordinate. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Minimaler Wert der X-Koordinate. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Maximaler Wert der Y-Koordinate. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Minimaler Wert der Y-Koordinate. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Erstellt eine Kopie dieser Instanz. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Bestimmt, ob dieser Ausdehnungsbereich das Argument enthält. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Bestimmt, ob dieser Ausdehnungsbereich das Argument enthält. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Bestimmt, ob dieser Ausdehnungsbereich eine durch die Argumente definierte Koordinate enthält. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Bestimmt, ob das angegebene Objekt dem aktuellen Objekt gleich ist. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Dient als Standard-Hashfunktion. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Gibt einen neuen Ausdehnungsbereich im angegebenen [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) zurück, der diesen Ausdehnungsbereich enthält. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Erweitert diesen Ausdehnungsbereich, sodass er das Argument einschließt. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Erweitert diesen Ausdehnungsbereich, sodass er den angegebenen Punkt einschließt. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Erweitert diesen Ausdehnungsbereich entlang der X-Achse, sodass er den angegebenen Wert einschließt. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Erweitert diesen Ausdehnungsbereich entlang der Y-Achse, sodass er den angegebenen Wert einschließt. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Bestimmt, ob dieser Ausdehnungsbereich mit dem Argument schneidet. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Bestimmt, ob dieser Ausdehnungsbereich mit dem Argument schneidet. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Vertauscht [`XMin`](./xmin/) mit [`XMax`](./xmax/), wenn [`Width`](./width/) negativ ist, und [`YMin`](./ymin/) mit [`YMax`](./ymax/), wenn [`Height`](./height/) negativ ist. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Konvertiert diesen Ausdehnungsbereich in ein rechteckiges Polygon, das ihn darstellt. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Implementiert den '=='-Operator. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Implementiert den '!='-Operator. |

### Siehe auch

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


