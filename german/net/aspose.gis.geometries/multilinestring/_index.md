---
title: "Klasse MultiLineString"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.MultiLineString Klasse. Ein MultiLineString ist eine eindimensionale GeometryCollection, deren Elemente LineStrings sind."
type: docs
weight: 2930
url: /de/net/aspose.gis.geometries/multilinestring/
---
## MultiLineString class

Ein `MultiLineString` ist eine eindimensionale [`GeometryCollection`](../geometrycollection/), deren Elemente [`LineString`](../linestring/)s sind.

```csharp
public class MultiLineString : MultiCurve, IMultiLineString
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [MultiLineString](multilinestring/)() | Initialisiert eine neue Instanz der `MultiLineString`-Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Ermittelt die Anzahl der Koordinatendimensionen für diese [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/geometrycollection/count/) { get; } | Gibt die Anzahl der Geometrien in dieser Sammlung zurück. |
| [Dimension](../../aspose.gis.geometries/multicurve/dimension/) { get; } | Ermittelt die topologische Dimension dieser [`Geometry`](../geometry/). |
| override [GeometryType](../../aspose.gis.geometries/multilinestring/geometrytype/) { get; } | Ermittelt den Typ der Geometrie. |
| override [HasCurveGeometry](../../aspose.gis.geometries/geometrycollection/hascurvegeometry/) { get; } | Ermittelt einen Wert, der angibt, ob diese Geometrie Kurvengeometrie (nicht linear) ist oder enthält. |
| override [HasM](../../aspose.gis.geometries/geometrycollection/hasm/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz M‑Koordinate hat. |
| override [HasZ](../../aspose.gis.geometries/geometrycollection/hasz/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz Z‑Koordinate hat. |
| virtual [IsClosed](../../aspose.gis.geometries/multicurve/isclosed/) { get; } | Bestimmt, ob diese Kurve geschlossen ist. |
| override [IsEmpty](../../aspose.gis.geometries/geometrycollection/isempty/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz leer ist. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz aus SFA‑Sicht einfach ist. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz gültig ist. |
| [Item](../../aspose.gis.geometries/geometrycollection/item/) { get; } | Gibt ein [`IGeometry`](../igeometry/) am angegebenen Index zurück. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/geometrycollection/spatialreferencesystem/) { get; set; } | Ermittelt das SpatialReferenceSystem dieser Instanz. Diese Eigenschaft kann `null` sein, wenn das SpatialReferenceSystem unbekannt ist. Das Zuweisen eines neuen SpatialReferenceSystem führt keine Koordinatentransformation durch, sondern ändert nur die Referenz. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Add](../../aspose.gis.geometries/geometrycollection/add/)(IGeometry) | Fügt die angegebene Geometrie zur Sammlung hinzu. |
| [AddRange](../../aspose.gis.geometries/geometrycollection/addrange/)(IEnumerable&lt;IGeometry&gt;) | Fügt die angegebenen Geometrien zur Sammlung hinzu. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| override [Clone](../../aspose.gis.geometries/multilinestring/clone/)() | Erstellt eine Kopie dieser Instanz. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie überdeckt wird. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie überdeckt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtrahiert eine angegebene Geometrie von dieser Geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist. |
| [Equals](../../aspose.gis.geometries/geometrycollection/equals/)(IGeometryCollection) | Gibt an, ob das aktuelle Objekt einem anderen Objekt desselben Typs gleich ist. |
| override [Equals](../../aspose.gis.geometries/geometrycollection/equals/)(object) | Bestimmt, ob das angegebene Objekt dem aktuellen Objekt gleich ist. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berechnet die Fläche dieser Geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berechnet einen Pufferbereich um diese Geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berechnet den Schwerpunkt dieser Geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berechnet die konvexe Hülle dieser Geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [GetEnumerator](../../aspose.gis.geometries/geometrycollection/getenumerator/)() | Gibt einen Enumerator zurück, der die Sammlung durchläuft. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berechnet und gibt die Begrenzungsextent dieser Geometrie zurück. |
| override [GetHashCode](../../aspose.gis.geometries/geometrycollection/gethashcode/)() | Dient als Standard-Hashfunktion. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berechnet die Länge dieser Geometrie. |
| [GetPointOnSurface](../../aspose.gis.geometries/geometrycollection/getpointonsurface/)() | Findet einen Punkt, der garantiert auf einer der Flächen in dieser Sammlung liegt. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestimmt, ob diese Geometrie eine angegebene Ausdehnung schneidet. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht. |
| [RemoveAt](../../aspose.gis.geometries/geometrycollection/removeat/)(int) | Entfernt die angegebene Geometrie aus der Sammlung. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometrycollection/replacepolygonsbylines/)() | Gibt Polygone zurück, die als Linien dieser Geometrie dargestellt werden. (2 Methoden) |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rundet die M-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rundet die X- und Y-Koordinaten auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rundet die Z-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| override [SetEmpty](../../aspose.gis.geometries/geometrycollection/setempty/)() | Macht diese [`Geometry`](../geometry/) leer. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie räumlich enthält. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestimmt, ob diese Geometrie einer angegebenen Geometrie räumlich gleich ist. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [ToEditable](../../aspose.gis.geometries/multilinestring/toeditable/#toeditable_3)() | Gibt eine editierbare Kopie dieser Geometrie zurück. (4 Methoden) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/multicurve/tolineargeometry/)() | Gibt eine approximative oder äquivalente nicht-krümmende Version dieser Geometrie unter Verwendung der Standard-`tolerance` zurück. (3 Methoden) |
| [ToLinearGeometry](../../aspose.gis.geometries/multicurve/tolineargeometry/)(double) | Gibt eine approximative oder äquivalente nicht-krümmende Version dieser Geometrie unter Verwendung der angegebenen `tolerance` zurück. (3 Methoden) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Übersetzt diese Geometrie in eine Svg-Darstellung. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Vereint diese Geometrie mit einer angegebenen Geometrie. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Ausdehnung liegt. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt. |

### Siehe auch

* class [MultiCurve](../multicurve/)
* interface [IMultiLineString](../imultilinestring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


