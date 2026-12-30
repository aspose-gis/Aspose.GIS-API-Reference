---
title: "Klass CircularString"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.CircularString-klass. En flervärdeskurva med cirkulär interpolering mellan punkter"
type: docs
weight: 2660
url: /sv/net/aspose.gis.geometries/circularstring/
---
## CircularString class

En kurva med flera hörn med cirkulär interpolering mellan punkterna.

```csharp
public class CircularString : Curve, ICircularString
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [CircularString](circularstring/#constructor)() | Initierar en ny instans av klassen `CircularString`. |
| [CircularString](circularstring/#constructor_1)(ICircularString) | Initierar en ny instans av klassen `CircularString`. |
| [CircularString](circularstring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | Initierar en ny instans av klassen `CircularString`. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Hämtar antalet koordinatdimensioner för denna [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/circularstring/count/) { get; } | Hämtar antalet punkter i `CircularString`. |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Hämtar den topologiska dimensionen för denna [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/circularstring/endpoint/) { get; } | Returnerar en kopia av kurvans slutpunkt. |
| override [GeometryType](../../aspose.gis.geometries/circularstring/geometrytype/) { get; } | Hämtar geometrins typ. |
| override [HasCurveGeometry](../../aspose.gis.geometries/circularstring/hascurvegeometry/) { get; } | Hämtar ett värde som anger om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| [HasM](../../aspose.gis.geometries/circularstring/hasm/) { get; set; } | Hämtar ett värde som anger om detta objekt har M-koordinat. |
| [HasZ](../../aspose.gis.geometries/circularstring/hasz/) { get; set; } | Hämtar ett värde som anger om detta objekt har Z-koordinat. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Hämtar ett värde som indikerar om en kurva är sluten. En kurva är sluten om dess startpunkt är lika med slutpunkten. |
| override [IsEmpty](../../aspose.gis.geometries/circularstring/isempty/) { get; } | Hämtar ett värde som anger om detta objekt är tomt. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Hämtar ett värde som anger om detta objekt är enkelt ur SFA:s synpunkt. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Hämtar ett värde som anger om detta objekt är giltigt. |
| [Item](../../aspose.gis.geometries/circularstring/item/) { get; set; } | Hämtar eller anger [`IPoint`](../ipoint/) på det angivna indexet. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/circularstring/spatialreferencesystem/) { get; set; } | Hämtar SpatialReferenceSystem för denna instans. Denna egenskap kan vara `null` om SpatialReferenceSystem inte är satt. Att tilldela ett nytt SpatialReferenceSystem utför ingen koordinattransformation, endast referensen ändras. |
| override [StartPoint](../../aspose.gis.geometries/circularstring/startpoint/) { get; } | Returnerar en kopia av kurvans startpunkt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint)(IPoint) | Lägger till en punkt i slutet av den cirkulära strängen. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_1)(double, double) | Lägger till en punkt i slutet av den cirkulära strängen. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_2)(double, double, double) | Lägger till en punkt i slutet av den cirkulära strängen. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_3)(double, double, double, double) | Lägger till en punkt i slutet av den cirkulära strängen. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Översätter denna geometri till dess Well-Known Text-representation. |
| override [Clone](../../aspose.gis.geometries/circularstring/clone/)() | Klonar detta objekt. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestämmer om denna geometri och en specificerad geometri korsar varandra. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtraherar en specificerad geometri från denna geometri. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [Equals](../../aspose.gis.geometries/circularstring/equals/#equals)(ICircularString) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| override [Equals](../../aspose.gis.geometries/circularstring/equals/#equals_1)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Beräknar arean av denna geometri. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Beräknar ett buffertområde runt denna geometri. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Beräknar centroiden för denna geometri. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Beräknar konvexa höljet för denna geometri. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [GetEnumerator](../../aspose.gis.geometries/circularstring/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Beräknar och returnerar en omgivande utsträckning för denna geometri. |
| override [GetHashCode](../../aspose.gis.geometries/circularstring/gethashcode/)() | Fungerar som standardhashfunktion. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Beräknar längden på denna geometri. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Skapar en skärning mellan den här geometrin och en angiven geometri. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestämmer om den här geometrin skär en angiven omfattning. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri skär varandra. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestämmer om den här geometrin överlappar med en angiven geometri. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestämmer om DE-9IM-skärningsmatrisen för den här geometrin och en angiven geometri matchar det angivna mönstret. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Hämtar polygoner som representeras som linjer i den här geometrin. |
| override [Reverse](../../aspose.gis.geometries/circularstring/reverse/)() | Vänder ordningen på punkterna i denna `CircularString`. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Avrundar M-koordinaten till ett angivet antal decimaler. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Avrundar X- och Y-koordinaterna till ett angivet antal decimaler. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Avrundar Z-koordinaten till ett angivet antal decimaler. |
| override [SetEmpty](../../aspose.gis.geometries/circularstring/setempty/)() | Gör den här [`Geometry`](../geometry/) tom. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestämmer om den här geometrin rumsligt innehåller en angiven geometri. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestämmer om den här geometrin är rumsligt lika med en angiven geometri. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Skapar en symmetrisk differens mellan den här geometrin och en angiven geometri. |
| [ToEditable](../../aspose.gis.geometries/circularstring/toeditable/#toeditable)() | Hämtar en redigerbar kopia av denna geometri. (3 metoder) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med standard `tolerance`. (2 metoder) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med den angivna `tolerance`. (2 metoder) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Översätter den här geometrin till Svg-representation. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri rör vid varandra. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Förenar den här geometrin och en angiven geometri. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestämmer om den här geometrin ligger inom en angiven omfattning. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestämmer om den här geometrin ligger inom en angiven geometri. |
| [operator ==](../../aspose.gis.geometries/circularstring/op_equality/) | Implementerar operatorn ==. |
| [operator !=](../../aspose.gis.geometries/circularstring/op_inequality/) | Implementerar operatorn !=. |

## Anmärkningar

Den `CircularString` består av ett eller flera cirkulära bågsegment som är kopplade ende till annan. De första tre punkterna definierar det första segmentet. Den första punkten är startpunkten för bågen. Den andra punkten är någon mellanliggande punkt på bågen som inte är start- eller slutpunkt. Den tredje punkten är slutet av bågen. Efterföljande bågar definieras endast av sina mellanliggande och slutpunkter, eftersom startpunkten implicit definieras som föregående segments slutpunkt.

### Se även

* class [Curve](../curve/)
* interface [ICircularString](../icircularstring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


