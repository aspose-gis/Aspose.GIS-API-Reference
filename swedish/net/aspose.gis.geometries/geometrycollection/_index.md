---
title: "Klass GeometryCollection"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.GeometryCollection-klass. En GeometryCollection är en Geometry som är en samling av en eller flera geometrier"
type: docs
weight: 2710
url: /sv/net/aspose.gis.geometries/geometrycollection/
---
## GeometryCollection class

En `GeometryCollection` är en [`Geometry`](../geometry/) som är en samling av en eller flera geometrier.

```csharp
public class GeometryCollection : Geometry, IGeometryCollection
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [GeometryCollection](geometrycollection/)() | Initierar en ny instans av `GeometryCollection`-klassen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Hämtar antalet koordinatdimensioner för denna [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/geometrycollection/count/) { get; } | Hämtar antalet geometrier i denna samling. |
| override [Dimension](../../aspose.gis.geometries/geometrycollection/dimension/) { get; } | Hämtar den topologiska dimensionen för denna [`Geometry`](../geometry/). Om samlingen är tom, returneras Point. |
| override [GeometryType](../../aspose.gis.geometries/geometrycollection/geometrytype/) { get; } | Hämtar geometrins typ. |
| override [HasCurveGeometry](../../aspose.gis.geometries/geometrycollection/hascurvegeometry/) { get; } | Hämtar ett värde som anger om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| override [HasM](../../aspose.gis.geometries/geometrycollection/hasm/) { get; set; } | Hämtar ett värde som anger om detta objekt har M-koordinat. |
| override [HasZ](../../aspose.gis.geometries/geometrycollection/hasz/) { get; set; } | Hämtar ett värde som anger om detta objekt har Z-koordinat. |
| override [IsEmpty](../../aspose.gis.geometries/geometrycollection/isempty/) { get; } | Hämtar ett värde som anger om detta objekt är tomt. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Hämtar ett värde som anger om detta objekt är enkelt ur SFA:s synpunkt. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Hämtar ett värde som anger om detta objekt är giltigt. |
| [Item](../../aspose.gis.geometries/geometrycollection/item/) { get; } | Hämtar en [`IGeometry`](../igeometry/) på det angivna indexet. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/geometrycollection/spatialreferencesystem/) { get; set; } | Hämtar SpatialReferenceSystem för detta objekt. Denna egenskap kan vara `null`, om SpatialReferenceSystem är okänt. Tilldelning av ett nytt SpatialReferenceSystem kommer inte att utföra någon koordinattransformation, endast referensen kommer att ändras. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Add](../../aspose.gis.geometries/geometrycollection/add/)(IGeometry) | Lägger till den angivna geometrin i samlingen. |
| [AddRange](../../aspose.gis.geometries/geometrycollection/addrange/)(IEnumerable&lt;IGeometry&gt;) | Lägger till de angivna geometrierna i samlingen. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Översätter denna geometri till dess Well-Known Text-representation. |
| override [Clone](../../aspose.gis.geometries/geometrycollection/clone/)() | Klonar detta objekt. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestämmer om denna geometri och en specificerad geometri korsar varandra. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtraherar en specificerad geometri från denna geometri. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals)(IGeometryCollection) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| override [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals_1)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Beräknar arean av denna geometri. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Beräknar ett buffertområde runt denna geometri. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Beräknar centroiden för denna geometri. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Beräknar konvexa höljet för denna geometri. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [GetEnumerator](../../aspose.gis.geometries/geometrycollection/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Beräknar och returnerar en omgivande utsträckning för denna geometri. |
| override [GetHashCode](../../aspose.gis.geometries/geometrycollection/gethashcode/)() | Fungerar som standardhashfunktion. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Beräknar längden på denna geometri. |
| [GetPointOnSurface](../../aspose.gis.geometries/geometrycollection/getpointonsurface/)() | Hittar en punkt som garanterat ligger på en av ytorna i denna samling. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Skapar en skärning mellan den här geometrin och en angiven geometri. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestämmer om den här geometrin skär en angiven omfattning. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri skär varandra. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestämmer om den här geometrin överlappar med en angiven geometri. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestämmer om DE-9IM-skärningsmatrisen för den här geometrin och en angiven geometri matchar det angivna mönstret. |
| [RemoveAt](../../aspose.gis.geometries/geometrycollection/removeat/)(int) | Tar bort den angivna geometrin från samlingen. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometrycollection/replacepolygonsbylines/#replacepolygonsbylines_1)() | Hämtar polygoner som representeras som linjer av denna geometri. (2 metoder) |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Avrundar M-koordinaten till ett angivet antal decimaler. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Avrundar X- och Y-koordinaterna till ett angivet antal decimaler. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Avrundar Z-koordinaten till ett angivet antal decimaler. |
| override [SetEmpty](../../aspose.gis.geometries/geometrycollection/setempty/)() | Gör den här [`Geometry`](../geometry/) tom. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestämmer om den här geometrin rumsligt innehåller en angiven geometri. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestämmer om den här geometrin är rumsligt lika med en angiven geometri. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Skapar en symmetrisk differens mellan den här geometrin och en angiven geometri. |
| [ToEditable](../../aspose.gis.geometries/geometrycollection/toeditable/#toeditable_1)() | Hämtar en redigerbar kopia av den här geometrin. (2 metoder) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_2)() | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med standard `tolerance`. (2 metoder) |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_3)(double) | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med den angivna `tolerance`. (2 metoder) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Översätter den här geometrin till Svg-representation. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri rör vid varandra. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Förenar den här geometrin och en angiven geometri. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestämmer om den här geometrin ligger inom en angiven omfattning. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestämmer om den här geometrin ligger inom en angiven geometri. |
| [operator ==](../../aspose.gis.geometries/geometrycollection/op_equality/) | Implementerar operatorn ==. |
| [operator !=](../../aspose.gis.geometries/geometrycollection/op_inequality/) | Implementerar operatorn !=. |

### Se även

* class [Geometry](../geometry/)
* interface [IGeometryCollection](../igeometrycollection/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


