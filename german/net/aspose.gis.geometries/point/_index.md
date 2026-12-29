---
title: "Klasse Point"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.Point Klasse. Ein Punkt stellt einen einzelnen Ort im Koordinatenraum dar"
type: docs
weight: 2970
url: /de/net/aspose.gis.geometries/point/
---
## Point class

Ein `Point` stellt einen einzelnen Ort im Koordinatenraum dar.

```csharp
public class Point : Geometry, IPoint
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Point](point/#constructor)() | Initialisiert eine neue Instanz der `Point`-Klasse. |
| [Point](point/#constructor_1)(IPoint) | Initialisiert eine neue Instanz der `Point`-Klasse. |
| [Point](point/#constructor_2)(double, double) | Initialisiert eine neue Instanz der `Point`-Klasse. |
| [Point](point/#constructor_3)(double, double, double) | Initialisiert eine neue Instanz der `Point`-Klasse. |
| [Point](point/#constructor_4)(double, double, double, double) | Initialisiert eine neue Instanz der `Point`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Ermittelt die Anzahl der Koordinatendimensionen für diese [`Geometry`](../geometry/). |
| override [Dimension](../../aspose.gis.geometries/point/dimension/) { get; } | Ermittelt die topologische Dimension dieser [`Geometry`](../geometry/). |
| override [GeometryType](../../aspose.gis.geometries/point/geometrytype/) { get; } | Ermittelt den Typ der Geometrie. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Ermittelt einen Wert, der angibt, ob diese Geometrie Kurvengeometrie (nicht linear) ist oder enthält. |
| override [HasM](../../aspose.gis.geometries/point/hasm/) { get; set; } | Ruft einen Wert ab, der angibt, ob diese Instanz eine M-Koordinate hat. |
| override [HasZ](../../aspose.gis.geometries/point/hasz/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz Z‑Koordinate hat. |
| virtual [IsEmpty](../../aspose.gis.geometries/geometry/isempty/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz leer ist. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz aus SFA‑Sicht einfach ist. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz gültig ist. |
| [M](../../aspose.gis.geometries/point/m/) { get; set; } | Ruft einen Wert ab oder legt ihn fest für die m-Koordinate. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/point/spatialreferencesystem/) { get; set; } | Ermittelt das SpatialReferenceSystem dieser Instanz. Diese Eigenschaft kann `null` sein, wenn das SpatialReferenceSystem unbekannt ist. Das Zuweisen eines neuen SpatialReferenceSystem führt keine Koordinatentransformation durch, sondern ändert nur die Referenz. |
| [X](../../aspose.gis.geometries/point/x/) { get; set; } | Ruft einen Wert ab oder legt ihn fest für die x-Koordinate. |
| [Y](../../aspose.gis.geometries/point/y/) { get; set; } | Ruft einen Wert ab oder legt ihn fest für die y-Koordinate. |
| [Z](../../aspose.gis.geometries/point/z/) { get; set; } | Ruft einen Wert ab oder legt ihn fest für die z-Koordinate. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| override [Clone](../../aspose.gis.geometries/point/clone/)() | Erstellt eine Kopie dieser Instanz. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie überdeckt wird. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie überdeckt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtrahiert eine angegebene Geometrie von dieser Geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist. |
| [Equals](../../aspose.gis.geometries/point/equals/#equals)(IPoint) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| override [Equals](../../aspose.gis.geometries/point/equals/#equals_1)(object) | Bestimmt, ob das angegebene Objekt dem aktuellen Objekt gleich ist. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berechnet die Fläche dieser Geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berechnet einen Pufferbereich um diese Geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berechnet den Schwerpunkt dieser Geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berechnet die konvexe Hülle dieser Geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berechnet und gibt die Begrenzungsextent dieser Geometrie zurück. |
| override [GetHashCode](../../aspose.gis.geometries/point/gethashcode/)() | Dient als Standard-Hashfunktion. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berechnet die Länge dieser Geometrie. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestimmt, ob diese Geometrie eine angegebene Ausdehnung schneidet. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Liefert Polygone, die als Linien dieser Geometrie dargestellt werden. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rundet die M-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rundet die X- und Y-Koordinaten auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rundet die Z-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| override [SetEmpty](../../aspose.gis.geometries/point/setempty/)() | Macht diese [`Geometry`](../geometry/) leer. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie räumlich enthält. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestimmt, ob diese Geometrie einer angegebenen Geometrie räumlich gleich ist. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [ToEditable](../../aspose.gis.geometries/point/toeditable/#toeditable_1)() | Liefert eine editierbare Kopie dieser Geometrie. (2 Methoden) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/)() | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/)(double) | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`. |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Übersetzt diese Geometrie in eine Svg-Darstellung. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Vereint diese Geometrie mit einer angegebenen Geometrie. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Ausdehnung liegt. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt. |
| [operator ==](../../aspose.gis.geometries/point/op_equality/) | Implementiert den Operator ==. |
| [operator !=](../../aspose.gis.geometries/point/op_inequality/) | Implementiert den Operator !=. |

### Siehe auch

* class [Geometry](../geometry/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


