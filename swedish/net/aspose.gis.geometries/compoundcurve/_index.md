---
title: "Klass CompoundCurve"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.CompoundCurve‑klass. En kurva som representerar en sekvens av sammanhängande kurvor så att intilliggande kurvor är förenade vid sina ändpunkter"
type: docs
weight: 2670
url: /sv/net/aspose.gis.geometries/compoundcurve/
---
## CompoundCurve class

En kurva som representerar en sekvens av sammanhängande kurvor så att intilliggande kurvor är förenade vid sina ändpunkter.

```csharp
public class CompoundCurve : Curve, ICompoundCurve
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [CompoundCurve](compoundcurve/#constructor)() | Initierar en ny instans av `CompoundCurve`‑klassen. |
| [CompoundCurve](compoundcurve/#constructor_1)(ICompoundCurve) | Initierar en ny instans av `CompoundCurve`‑klassen. |
| [CompoundCurve](compoundcurve/#constructor_2)(IEnumerable&lt;ICurve&gt;) | Initierar en ny instans av `CompoundCurve`‑klassen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Hämtar antalet koordinatdimensioner för denna [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/compoundcurve/count/) { get; } | Hämtar antalet kurvor i [`ICompoundCurve`](../icompoundcurve/). |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Hämtar den topologiska dimensionen för denna [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/compoundcurve/endpoint/) { get; } | Returnerar en kopia av kurvans slutpunkt. |
| override [GeometryType](../../aspose.gis.geometries/compoundcurve/geometrytype/) { get; } | Hämtar geometrins typ. |
| override [HasCurveGeometry](../../aspose.gis.geometries/compoundcurve/hascurvegeometry/) { get; } | Hämtar ett värde som anger om denna geometri är eller innehåller kurvgeometri (inte linjär). |
| [HasM](../../aspose.gis.geometries/compoundcurve/hasm/) { get; set; } | Hämtar ett värde som anger om detta objekt har M-koordinat. |
| [HasZ](../../aspose.gis.geometries/compoundcurve/hasz/) { get; set; } | Hämtar ett värde som anger om detta objekt har Z-koordinat. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Hämtar ett värde som indikerar om en kurva är sluten. En kurva är sluten om dess startpunkt är lika med slutpunkten. |
| override [IsEmpty](../../aspose.gis.geometries/compoundcurve/isempty/) { get; } | Hämtar ett värde som anger om detta objekt är tomt. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Hämtar ett värde som anger om detta objekt är enkelt ur SFA:s synpunkt. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Hämtar ett värde som anger om detta objekt är giltigt. |
| [Item](../../aspose.gis.geometries/compoundcurve/item/) { get; } | Hämtar [`ICurve`](../icurve/) på det angivna indexet. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/compoundcurve/spatialreferencesystem/) { get; set; } | Hämtar SpatialReferenceSystem för denna instans. Denna egenskap kan vara `null` om SpatialReferenceSystem inte är satt. Att tilldela ett nytt SpatialReferenceSystem utför ingen koordinattransformation, endast referensen ändras. |
| override [StartPoint](../../aspose.gis.geometries/compoundcurve/startpoint/) { get; } | Returnerar en kopia av kurvans startpunkt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddCurve](../../aspose.gis.geometries/compoundcurve/addcurve/)(ICurve) | Lägger till en kurva i slutet av detta `CompoundCurve`. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Översätter denna geometri till dess Well-Known Binary-representation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporterar denna geometri till en bildrepresentation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Översätter denna geometri till dess Well-Known Text-representation. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Översätter denna geometri till dess Well-Known Text-representation. |
| override [Clone](../../aspose.gis.geometries/compoundcurve/clone/)() | Klonar detta objekt. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bestämmer om denna geometri täcks av en specificerad geometri. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bestämmer om denna geometri täcker en specificerad geometri. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bestämmer om denna geometri och en specificerad geometri korsar varandra. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Subtraherar en specificerad geometri från denna geometri. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bestämmer om denna geometri är disjunkt från en specificerad geometri. |
| [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals)(ICompoundCurve) | Indikerar om det aktuella objektet är lika med ett annat objekt av samma typ. |
| override [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals_1)(object) | Bestämmer om det angivna objektet är lika med det aktuella objektet. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Beräknar arean av denna geometri. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Beräknar ett buffertområde runt denna geometri. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Beräknar centroiden för denna geometri. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Beräknar konvexa höljet för denna geometri. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri. |
| [GetEnumerator](../../aspose.gis.geometries/compoundcurve/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Beräknar och returnerar en omgivande utsträckning för denna geometri. |
| override [GetHashCode](../../aspose.gis.geometries/compoundcurve/gethashcode/)() | Fungerar som standardhashfunktion. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Beräknar längden på denna geometri. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Skapar en skärning mellan den här geometrin och en angiven geometri. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bestämmer om den här geometrin skär en angiven omfattning. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri skär varandra. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bestämmer om den här geometrin överlappar med en angiven geometri. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bestämmer om DE-9IM-skärningsmatrisen för den här geometrin och en angiven geometri matchar det angivna mönstret. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Hämtar polygoner som representeras som linjer i den här geometrin. |
| override [Reverse](../../aspose.gis.geometries/compoundcurve/reverse/)() | Vänder på detta `CompoundCurve`. Det vill säga – reversera kurvordningen och varje kurva i detta sammansatta kurva. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Avrundar M-koordinaten till ett angivet antal decimaler. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Avrundar X- och Y-koordinaterna till ett angivet antal decimaler. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Avrundar Z-koordinaten till ett angivet antal decimaler. |
| override [SetEmpty](../../aspose.gis.geometries/compoundcurve/setempty/)() | Gör den här [`Geometry`](../geometry/) tom. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bestämmer om den här geometrin rumsligt innehåller en angiven geometri. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bestämmer om den här geometrin är rumsligt lika med en angiven geometri. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Skapar en symmetrisk differens mellan den här geometrin och en angiven geometri. |
| [ToEditable](../../aspose.gis.geometries/compoundcurve/toeditable/#toeditable)() | Hämtar en redigerbar kopia av denna geometri. (3 metoder) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med standard `tolerance`. (2 metoder) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Hämtar en ungefärlig eller motsvarande icke-kurvversion av den här geometrin med den angivna `tolerance`. (2 metoder) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Översätter den här geometrin till Svg-representation. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bestämmer om den här geometrin och en angiven geometri rör vid varandra. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Förenar den här geometrin och en angiven geometri. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bestämmer om den här geometrin ligger inom en angiven omfattning. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bestämmer om den här geometrin ligger inom en angiven geometri. |
| [operator ==](../../aspose.gis.geometries/compoundcurve/op_equality/) | Implementerar operatorn ==. |
| [operator !=](../../aspose.gis.geometries/compoundcurve/op_inequality/) | Implementerar operatorn !=. |

## Anmärkningar

Sammansatt kurva kan inte innehålla andra sammansatta kurvor.

### Se även

* class [Curve](../curve/)
* interface [ICompoundCurve](../icompoundcurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


