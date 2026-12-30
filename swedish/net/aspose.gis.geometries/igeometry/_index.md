---
title: "Gränssnitt IGeometry"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.IGeometry‑gränssnitt. Rotklassen för gränssnittet i Geometries‑hierarkin"
type: docs
weight: 2780
url: /sv/net/aspose.gis.geometries/igeometry/
---
## IGeometry interface

Gränssnittets rotklass för Geometries-hierarkin

```csharp
public interface IGeometry
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Dimension](../../aspose.gis.geometries/igeometry/dimension/) { get; } | Hämtar den topologiska dimensionen för detta `IGeometry`. Om dimensionen är okänd (t.ex. för en tom GEOMETRYCOLLECTION) returneras Point. |
| [GeometryType](../../aspose.gis.geometries/igeometry/geometrytype/) { get; } | Hämtar geometrins typ. |
| [HasCurveGeometry](../../aspose.gis.geometries/igeometry/hascurvegeometry/) { get; } | Hämtar ett värde som anger om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| [HasM](../../aspose.gis.geometries/igeometry/hasm/) { get; } | Hämtar ett värde som anger om detta objekt har M-koordinat. |
| [HasZ](../../aspose.gis.geometries/igeometry/hasz/) { get; } | Hämtar ett värde som anger om detta objekt har Z-koordinat. |
| [IsEmpty](../../aspose.gis.geometries/igeometry/isempty/) { get; } | Hämtar ett värde som indikerar om detta objekt är tomt (representerar den tomma punktmängden). |
| [IsSimple](../../aspose.gis.geometries/igeometry/issimple/) { get; } | Hämtar ett värde som anger om detta objekt är enkelt ur SFA:s synpunkt. |
| [IsValid](../../aspose.gis.geometries/igeometry/isvalid/) { get; } | Hämtar ett värde som anger om detta objekt är giltigt. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/igeometry/spatialreferencesystem/) { get; } | Hämtar SpatialReferenceSystem för detta objekt. Denna egenskap kan vara `null` om SpatialReferenceSystem är okänt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/igeometry/asbinary/#asbinary)() | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsBinary](../../aspose.gis.geometries/igeometry/asbinary/#asbinary_1)(WkbVariant) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage_1)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/igeometry/asimage/#asimage_2)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext)() | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext_1)(WktVariant) | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/igeometry/astext/#astext_2)(WktVariant, NumericFormat) | Översätter denna geometri till dess Well-Known Text-representation. |
| [Clone](../../aspose.gis.geometries/igeometry/clone/)() | Klonar detta objekt. |
| [CoveredBy](../../aspose.gis.geometries/igeometry/coveredby/)(IGeometry) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [Covers](../../aspose.gis.geometries/igeometry/covers/)(IGeometry) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [Crosses](../../aspose.gis.geometries/igeometry/crosses/)(IGeometry) | Bestämmer om denna geometri och en specificerad geometri korsar varandra. |
| [Difference](../../aspose.gis.geometries/igeometry/difference/)(IGeometry) | Subtraherar en specificerad geometri från denna geometri. |
| [Disjoint](../../aspose.gis.geometries/igeometry/disjoint/)(IGeometry) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [GetArea](../../aspose.gis.geometries/igeometry/getarea/)() | Beräknar arean av denna geometri. |
| [GetBuffer](../../aspose.gis.geometries/igeometry/getbuffer/)(double, int) | Beräknar ett buffertområde runt denna geometri. |
| [GetCentroid](../../aspose.gis.geometries/igeometry/getcentroid/)() | Beräknar centroiden för denna geometri. |
| [GetConvexHull](../../aspose.gis.geometries/igeometry/getconvexhull/)() | Beräknar konvexa höljet för denna geometri. |
| [GetDistanceTo](../../aspose.gis.geometries/igeometry/getdistanceto/)(IGeometry) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [GetExtent](../../aspose.gis.geometries/igeometry/getextent/)() | Beräknar och returnerar en omgivande utsträckning för denna geometri. |
| [GetLength](../../aspose.gis.geometries/igeometry/getlength/)() | Beräknar längden på denna geometri. |
| [Intersection](../../aspose.gis.geometries/igeometry/intersection/)(IGeometry) | Skapar en skärning mellan den här geometrin och en angiven geometri. |
| [Intersects](../../aspose.gis.geometries/igeometry/intersects/#intersects)(Extent) | Bestämmer om den här geometrin skär en angiven omfattning. |
| [Intersects](../../aspose.gis.geometries/igeometry/intersects/#intersects_1)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri skär varandra. |
| [Overlaps](../../aspose.gis.geometries/igeometry/overlaps/)(IGeometry) | Bestämmer om den här geometrin överlappar med en angiven geometri. |
| [Relate](../../aspose.gis.geometries/igeometry/relate/)(IGeometry, string) | Bestämmer om DE-9IM-skärningsmatrisen för den här geometrin och en angiven geometri matchar det angivna mönstret. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometry/replacepolygonsbylines/)() | Hämtar polygoner som representeras som linjer i den här geometrin. |
| [SpatiallyContains](../../aspose.gis.geometries/igeometry/spatiallycontains/)(IGeometry) | Bestämmer om den här geometrin rumsligt innehåller en angiven geometri. |
| [SpatiallyEquals](../../aspose.gis.geometries/igeometry/spatiallyequals/)(IGeometry) | Bestämmer om den här geometrin är rumsligt lika med en angiven geometri. |
| [SymDifference](../../aspose.gis.geometries/igeometry/symdifference/)(IGeometry) | Skapar en symmetrisk differens mellan den här geometrin och en angiven geometri. |
| [ToEditable](../../aspose.gis.geometries/igeometry/toeditable/#toeditable)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/igeometry/toeditable/#toeditable_1)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometry/tolineargeometry/#tolineargeometry)() | Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometry/tolineargeometry/#tolineargeometry_1)(double) | Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`. |
| [Touches](../../aspose.gis.geometries/igeometry/touches/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri rör vid varandra. |
| [Union](../../aspose.gis.geometries/igeometry/union/)(IGeometry) | Förenar den här geometrin och en angiven geometri. |
| [Within](../../aspose.gis.geometries/igeometry/within/#within)(Extent) | Bestämmer om den här geometrin ligger inom en angiven omfattning. |
| [Within](../../aspose.gis.geometries/igeometry/within/#within_1)(IGeometry) | Bestämmer om den här geometrin ligger inom en angiven geometri. |

### Se även

* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


