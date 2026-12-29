---
title: "Klasse LinearRing"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.LinearRing Klasse. Ein LinearRing ist ein LineString, der sowohl geschlossen als auch einfach ist"
type: docs
weight: 2910
url: /de/net/aspose.gis.geometries/linearring/
---
## LinearRing class

Ein `LinearRing` ist ein [`LineString`](../linestring/), der sowohl geschlossen als auch einfach ist.

```csharp
public class LinearRing : LineString, ILinearRing
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [LinearRing](linearring/#constructor)() | Initialisiert eine neue Instanz der `LinearRing` Klasse. |
| [LinearRing](linearring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | Initialisiert eine neue Instanz der `LinearRing` Klasse. |
| [LinearRing](linearring/#constructor_1)(ILineString) | Initialisiert eine neue Instanz der `LinearRing` Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Ermittelt die Anzahl der Koordinatendimensionen für diese [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/linestring/count/) { get; } | Gibt die Anzahl der Punkte im [`LineString`](../linestring/) zurück. |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Ermittelt die topologische Dimension dieser [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/linestring/endpoint/) { get; } | Gibt eine Kopie des Endpunkts der Kurve zurück. |
| override [GeometryType](../../aspose.gis.geometries/linearring/geometrytype/) { get; } | Ermittelt den Typ der Geometrie. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Ermittelt einen Wert, der angibt, ob diese Geometrie Kurvengeometrie (nicht linear) ist oder enthält. |
| [HasM](../../aspose.gis.geometries/linestring/hasm/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz M‑Koordinate hat. |
| [HasZ](../../aspose.gis.geometries/linestring/hasz/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz Z‑Koordinate hat. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Ermittelt einen Wert, der angibt, ob eine Kurve geschlossen ist. Eine Kurve ist geschlossen, wenn ihr Startpunkt dem Endpunkt entspricht. |
| override [IsEmpty](../../aspose.gis.geometries/linestring/isempty/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz leer ist. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz aus SFA‑Sicht einfach ist. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz gültig ist. |
| [Item](../../aspose.gis.geometries/linestring/item/) { get; set; } | Liest oder schreibt das [`IPoint`](../ipoint/) am angegebenen Index. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/linestring/spatialreferencesystem/) { get; set; } | Ermittelt das SpatialReferenceSystem dieser Instanz. Diese Eigenschaft kann `null` sein, wenn das SpatialReferenceSystem nicht gesetzt ist. Das Zuweisen eines neuen SpatialReferenceSystem führt keine Koordinatentransformation durch, sondern ändert nur die Referenz. |
| override [StartPoint](../../aspose.gis.geometries/linestring/startpoint/) { get; } | Gibt eine Kopie des Startpunkts der Kurve zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(IPoint) | Fügt einen Punkt am Ende der Linie hinzu. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double) | Fügt einen Punkt am Ende der Linie hinzu. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double, double) | Fügt einen Punkt am Ende der Linie hinzu. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double, double, double) | Fügt einen Punkt am Ende der Linie hinzu. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| override [Clone](../../aspose.gis.geometries/linearring/clone/)() | Erstellt eine Kopie dieser Instanz. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie überdeckt wird. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie überdeckt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtrahiert eine angegebene Geometrie von dieser Geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist. |
| [Equals](../../aspose.gis.geometries/linestring/equals/)(ILineString) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| override [Equals](../../aspose.gis.geometries/linestring/equals/)(object) | Bestimmt, ob das angegebene Objekt dem aktuellen Objekt gleich ist. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berechnet die Fläche dieser Geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berechnet einen Pufferbereich um diese Geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berechnet den Schwerpunkt dieser Geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berechnet die konvexe Hülle dieser Geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [GetEnumerator](../../aspose.gis.geometries/linestring/getenumerator/)() | Gibt einen Enumerator zurück, der die Sammlung durchläuft. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berechnet und gibt die Begrenzungsextent dieser Geometrie zurück. |
| override [GetHashCode](../../aspose.gis.geometries/linestring/gethashcode/)() | Dient als Standard-Hashfunktion. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berechnet die Länge dieser Geometrie. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestimmt, ob diese Geometrie eine angegebene Ausdehnung schneidet. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden. |
| [IsClockwise](../../aspose.gis.geometries/linearring/isclockwise/)() | Bestimmt, ob der Ring im Uhrzeigersinn verläuft. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Liefert Polygone, die als Linien dieser Geometrie dargestellt werden. |
| override [Reverse](../../aspose.gis.geometries/linestring/reverse/)() | Kehrt die Reihenfolge der Punkte in diesem [`LineString`](../linestring/) um. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rundet die M-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rundet die X- und Y-Koordinaten auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rundet die Z-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| override [SetEmpty](../../aspose.gis.geometries/linestring/setempty/)() | Macht diese [`Geometry`](../geometry/) leer. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie räumlich enthält. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestimmt, ob diese Geometrie einer angegebenen Geometrie räumlich gleich ist. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [ToEditable](../../aspose.gis.geometries/linearring/toeditable/#toeditable_2)() | Gibt eine editierbare Kopie dieser Geometrie zurück. (4 Methoden) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Liefert eine approximative oder äquivalente nicht gekrümmte Version dieser Geometrie unter Verwendung der Standard-`tolerance`. (2 Methoden) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Liefert eine approximative oder äquivalente nicht gekrümmte Version dieser Geometrie unter Verwendung der angegebenen `tolerance`. (2 Methoden) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Übersetzt diese Geometrie in eine Svg-Darstellung. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Vereint diese Geometrie mit einer angegebenen Geometrie. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Ausdehnung liegt. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt. |

### Siehe auch

* class [LineString](../linestring/)
* interface [ILinearRing](../ilinearring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


