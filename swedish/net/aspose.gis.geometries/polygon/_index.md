---
title: "Klass Polygon"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.Polygon‑klass. En Polygon är en plan yta som definieras av 1 yttre gräns och 0 eller fler inre gränser"
type: docs
weight: 2980
url: /sv/net/aspose.gis.geometries/polygon/
---
## Polygon class

`Polygon` är en plan yta, definierad av 1 yttre gräns och 0 eller fler inre gränser.

```csharp
public class Polygon : Surface, IPolygon
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Polygon](polygon/#constructor)() | Initierar en ny instans av `Polygon`‑klassen. |
| [Polygon](polygon/#constructor_1)(ILinearRing) | Initierar en ny instans av `Polygon`‑klassen. |
| [Polygon](polygon/#constructor_2)(ILinearRing, IEnumerable&lt;ILinearRing&gt;) | Initierar en ny instans av `Polygon`‑klassen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Hämtar antalet koordinatdimensioner för denna [`Geometry`](../geometry/). |
| [Dimension](../../aspose.gis.geometries/surface/dimension/) { get; } | Hämtar den topologiska dimensionen för denna [`Geometry`](../geometry/). |
| [ExteriorRing](../../aspose.gis.geometries/polygon/exteriorring/) { get; set; } | Hämtar den yttre ringen. |
| override [GeometryType](../../aspose.gis.geometries/polygon/geometrytype/) { get; } | Hämtar geometrins typ. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Hämtar ett värde som anger om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| override [HasM](../../aspose.gis.geometries/polygon/hasm/) { get; set; } | Hämtar ett värde som anger om detta objekt har M-koordinat. |
| override [HasZ](../../aspose.gis.geometries/polygon/hasz/) { get; set; } | Hämtar ett värde som anger om detta objekt har Z-koordinat. |
| [InteriorRingsCount](../../aspose.gis.geometries/polygon/interiorringscount/) { get; } | Hämtar antalet inre ringar. |
| override [IsEmpty](../../aspose.gis.geometries/polygon/isempty/) { get; } | Hämtar ett värde som anger om detta objekt är tomt. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Hämtar ett värde som anger om detta objekt är enkelt ur SFA:s synpunkt. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Hämtar ett värde som anger om detta objekt är giltigt. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/polygon/spatialreferencesystem/) { get; set; } | Hämtar SpatialReferenceSystem för detta objekt. Denna egenskap kan vara `null`, om SpatialReferenceSystem är okänt. Tilldelning av ett nytt SpatialReferenceSystem kommer inte att utföra någon koordinattransformation, endast referensen kommer att ändras. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddInteriorRing](../../aspose.gis.geometries/polygon/addinteriorring/)(ILinearRing) | Lägger till en inre ring. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Översätter denna geometri till dess Well-Known Text-representation. |
| override [Clone](../../aspose.gis.geometries/polygon/clone/)() | Klonar detta objekt. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestämmer om denna geometri och en specificerad geometri korsar varandra. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtraherar en specificerad geometri från denna geometri. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals)(ICurvePolygon) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals_1)(IPolygon) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| override [Equals](../../aspose.gis.geometries/polygon/equals/#equals_2)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Beräknar arean av denna geometri. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Beräknar ett buffertområde runt denna geometri. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Beräknar centroiden för denna geometri. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Beräknar konvexa höljet för denna geometri. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Beräknar och returnerar en omgivande utsträckning för denna geometri. |
| override [GetHashCode](../../aspose.gis.geometries/polygon/gethashcode/)() | Fungerar som standardhashfunktion. |
| [GetInteriorRing](../../aspose.gis.geometries/polygon/getinteriorring/)(int) | Hämtar den inre ringen efter dess index. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Beräknar längden på denna geometri. |
| override [GetPointOnSurface](../../aspose.gis.geometries/polygon/getpointonsurface/)() | Hittar en punkt som garanterat ligger på denna polygon. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Skapar en skärning mellan den här geometrin och en angiven geometri. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestämmer om den här geometrin skär en angiven omfattning. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri skär varandra. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestämmer om den här geometrin överlappar med en angiven geometri. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestämmer om DE-9IM-skärningsmatrisen för den här geometrin och en angiven geometri matchar det angivna mönstret. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Hämtar polygoner som representeras som linjer i den här geometrin. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Avrundar M-koordinaten till ett angivet antal decimaler. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Avrundar X- och Y-koordinaterna till ett angivet antal decimaler. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Avrundar Z-koordinaten till ett angivet antal decimaler. |
| override [SetEmpty](../../aspose.gis.geometries/polygon/setempty/)() | Gör den här [`Geometry`](../geometry/) tom. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestämmer om den här geometrin rumsligt innehåller en angiven geometri. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestämmer om den här geometrin är rumsligt lika med en angiven geometri. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Skapar en symmetrisk differens mellan den här geometrin och en angiven geometri. |
| [ToEditable](../../aspose.gis.geometries/polygon/toeditable/#toeditable_1)() | Hämtar en redigerbar kopia av denna geometri. (3 metoder) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)() | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med standard `tolerance`. (2 metoder) |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)(double) | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med den angivna `tolerance`. (2 metoder) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Översätter den här geometrin till Svg-representation. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri rör vid varandra. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Förenar den här geometrin och en angiven geometri. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestämmer om den här geometrin ligger inom en angiven omfattning. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestämmer om den här geometrin ligger inom en angiven geometri. |
| [operator ==](../../aspose.gis.geometries/polygon/op_equality/) | Implementerar operatorn ==. |
| [operator !=](../../aspose.gis.geometries/polygon/op_inequality/) | Implementerar operatorn !=. |

### Se även

* class [Surface](../surface/)
* interface [IPolygon](../ipolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


