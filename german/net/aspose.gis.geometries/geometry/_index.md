---
title: "Klasse Geometry"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.Geometry Klasse. Die abstrakte Basisklasse der Geometrie-Hierarchie."
type: docs
weight: 2700
url: /de/net/aspose.gis.geometries/geometry/
---
## Geometry class

Die abstrakte Basisklasse der Geometrie-Hierarchie.

```csharp
public abstract class Geometry : IGeometry
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Gibt die Anzahl der Koordinatendimensionen für diese `Geometry` zurück. |
| abstract [Dimension](../../aspose.gis.geometries/geometry/dimension/) { get; } | Gibt die topologische Dimension dieser `Geometry` zurück. Wenn die Dimension unbekannt ist (z. B. für eine leere GEOMETRYCOLLECTION), wird Point zurückgegeben. |
| abstract [GeometryType](../../aspose.gis.geometries/geometry/geometrytype/) { get; } | Ermittelt den Typ der Geometrie. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Ermittelt einen Wert, der angibt, ob diese Geometrie Kurvengeometrie (nicht linear) ist oder enthält. |
| virtual [HasM](../../aspose.gis.geometries/geometry/hasm/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz M‑Koordinate hat. |
| virtual [HasZ](../../aspose.gis.geometries/geometry/hasz/) { get; set; } | Ermittelt einen Wert, der angibt, ob diese Instanz Z‑Koordinate hat. |
| virtual [IsEmpty](../../aspose.gis.geometries/geometry/isempty/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz leer ist. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz aus SFA‑Sicht einfach ist. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Ermittelt einen Wert, der angibt, ob diese Instanz gültig ist. |
| abstract [SpatialReferenceSystem](../../aspose.gis.geometries/geometry/spatialreferencesystem/) { get; set; } | Ermittelt das SpatialReferenceSystem dieser Instanz. Diese Eigenschaft kann `null` sein, wenn das SpatialReferenceSystem unbekannt ist. Das Zuweisen eines neuen SpatialReferenceSystem führt keine Koordinatentransformation durch, sondern ändert nur die Referenz. |
| static [Null](../../aspose.gis.geometries/geometry/null/) { get; } | Ruft eine Instanz einer Null-Geometrie ab. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/#asbinary)() | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/#asbinary_1)(WkbVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Binary‑Darstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/#asimage)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/#asimage_1)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/#asimage_2)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exportiert diese Geometrie in eine Bilddarstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/#astext)() | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/#astext_1)(WktVariant) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| [AsText](../../aspose.gis.geometries/geometry/astext/#astext_2)(WktVariant, NumericFormat) | Übersetzt diese Geometrie in ihre Well‑Known‑Text‑Darstellung. |
| abstract [Clone](../../aspose.gis.geometries/geometry/clone/)() | Erstellt eine Kopie dieser Instanz. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie überdeckt wird. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie überdeckt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich kreuzen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtrahiert eine angegebene Geometrie von dieser Geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestimmt, ob diese Geometrie von einer angegebenen Geometrie disjunkt ist. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berechnet die Fläche dieser Geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berechnet einen Pufferbereich um diese Geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berechnet den Schwerpunkt dieser Geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berechnet die konvexe Hülle dieser Geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berechnet und gibt die Begrenzungsextent dieser Geometrie zurück. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berechnet die Länge dieser Geometrie. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/#intersects)(Extent) | Bestimmt, ob diese Geometrie eine angegebene Ausdehnung schneidet. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/#intersects_1)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich schneiden. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestimmt, ob diese Geometrie mit einer angegebenen Geometrie überlappt. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestimmt, ob die DE-9IM-Schnittmatrix dieser Geometrie und einer angegebenen Geometrie dem bereitgestellten Muster entspricht. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Liefert Polygone, die als Linien dieser Geometrie dargestellt werden. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rundet die M-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rundet die X- und Y-Koordinaten auf eine angegebene Anzahl von Nachkommastellen. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rundet die Z-Koordinate auf eine angegebene Anzahl von Nachkommastellen. |
| virtual [SetEmpty](../../aspose.gis.geometries/geometry/setempty/)() | Macht dieses `Geometry` leer. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestimmt, ob diese Geometrie eine angegebene Geometrie räumlich enthält. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestimmt, ob diese Geometrie einer angegebenen Geometrie räumlich gleich ist. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie. |
| [ToEditable](../../aspose.gis.geometries/geometry/toeditable/#toeditable)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/#toeditable_1)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/#tolineargeometry)() | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/#tolineargeometry_1)(double) | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`. |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Übersetzt diese Geometrie in eine Svg-Darstellung. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestimmt, ob diese Geometrie und eine angegebene Geometrie sich berühren. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Vereint diese Geometrie mit einer angegebenen Geometrie. |
| [Within](../../aspose.gis.geometries/geometry/within/#within)(Extent) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Ausdehnung liegt. |
| [Within](../../aspose.gis.geometries/geometry/within/#within_1)(IGeometry) | Bestimmt, ob diese Geometrie innerhalb einer angegebenen Geometrie liegt. |
| static [FromBinary](../../aspose.gis.geometries/geometry/frombinary/#frombinary)(byte[]) | Erstellt eine Geometrie aus ihrer Well-Known-Binary-Darstellung. |
| static [FromBinary](../../aspose.gis.geometries/geometry/frombinary/#frombinary_1)(byte[], SpatialReferenceSystem) | Erstellt eine Geometrie aus ihrer Well-Known-Binary-Darstellung. |
| static [FromText](../../aspose.gis.geometries/geometry/fromtext/#fromtext)(string) | Erstellt eine Geometrie aus ihrer Well-Known-Text-Darstellung. |
| static [FromText](../../aspose.gis.geometries/geometry/fromtext/#fromtext_1)(string, SpatialReferenceSystem) | Erstellt eine Geometrie aus ihrer Well-Known-Text-Darstellung. |

### Siehe auch

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


