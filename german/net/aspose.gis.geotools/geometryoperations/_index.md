---
title: "Klasse GeometryOperations"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.GeoTools.GeometryOperations Klasse. Die Geometrie‑Operations‑Klasse bietet zusätzliche geoprocessing‑Algorithmen für Geometrien"
type: docs
weight: 2490
url: /de/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

Die Geometrie-Operationsklasse bietet zusätzliche Geoverarbeitungs-Algorithmen für Geometrien.

```csharp
public static class GeometryOperations
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Zentrumslinien‑Diagramm für Sammlung von Punkten (Standorte) erstellen |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Zentrumslinien‑Diagramm für Polygon erstellen |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Schließt geometrische Segmente in Ringen, falls erforderlich. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Erstelle Mittelpunkte, indem zu jedem Segment ein neuer Punkt in der Mitte hinzugefügt wird. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Lösche Punkte, die zu nahe beieinander liegen. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Extrahiere Geometriesammlung aus Ebene |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Zentrumslinien‑Länge erhalten |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Zentrumslinien‑Länge erhalten |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Erstelle "Voronoi"‑Diagramm für Sammlung von Punkten (Standorte) |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Ordne Geometriesammlung nach Typ in vier Sammlungen (Punkt, Linie, Polygon und anderer Typ) |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Lösche Punkte, die auf demselben Segment liegen. |

## Bemerkungen

Weitere Algorithmen finden Sie in den Methoden von [`Geometry`](../../aspose.gis.geometries/geometry/)

### Siehe auch

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


