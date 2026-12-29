---
title: "Klasse MultiLineString"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Geometries.MultiLineString klasse. Een MultiLineString is een een-dimensionale GeometryCollection waarvan de elementen LineStrings zijn."
type: docs
weight: 2930
url: /nl/net/aspose.gis.geometries/multilinestring/
---
## MultiLineString class

Een `MultiLineString` is een een-dimensionale [`GeometryCollection`](../geometrycollection/) waarvan de elementen [`LineString`](../linestring/)s zijn.

```csharp
public class MultiLineString : MultiCurve, IMultiLineString
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [MultiLineString](multilinestring/)() | Initialiseert een nieuw exemplaar van de `MultiLineString` klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Haalt het aantal coördinaatdimensies op voor deze [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/geometrycollection/count/) { get; } | Haalt het aantal geometrieën in deze collectie op. |
| [Dimension](../../aspose.gis.geometries/multicurve/dimension/) { get; } | Haalt de topologische dimensie op van deze [`Geometry`](../geometry/). |
| override [GeometryType](../../aspose.gis.geometries/multilinestring/geometrytype/) { get; } | Haalt het type van de geometrie op. |
| override [HasCurveGeometry](../../aspose.gis.geometries/geometrycollection/hascurvegeometry/) { get; } | Haalt een waarde op die aangeeft of deze geometrie een kromme (niet lineaire) geometrie is of bevat. |
| override [HasM](../../aspose.gis.geometries/geometrycollection/hasm/) { get; set; } | Haalt een waarde op die aangeeft of deze instantie een M-coördinaat heeft. |
| override [HasZ](../../aspose.gis.geometries/geometrycollection/hasz/) { get; set; } | Haalt een waarde op die aangeeft of deze instantie een Z-coördinaat heeft. |
| virtual [IsClosed](../../aspose.gis.geometries/multicurve/isclosed/) { get; } | Bepaalt of deze curve gesloten is. |
| override [IsEmpty](../../aspose.gis.geometries/geometrycollection/isempty/) { get; } | Haalt een waarde op die aangeeft of deze instantie leeg is. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Haalt een waarde op die aangeeft of deze instantie simpel is vanuit SFA-perspectief. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Haalt een waarde op die aangeeft of deze instantie geldig is. |
| [Item](../../aspose.gis.geometries/geometrycollection/item/) { get; } | Haalt een [`IGeometry`](../igeometry/) op op de opgegeven index. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/geometrycollection/spatialreferencesystem/) { get; set; } | Haalt SpatialReferenceSystem van deze instantie op. Deze eigenschap kan `null` zijn, of als SpatialReferenceSystem onbekend is. Het toewijzen van een nieuwe SpatialReferenceSystem zal geen coördinatentransformatie uitvoeren, alleen de referentie wijzigen. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Add](../../aspose.gis.geometries/geometrycollection/add/)(IGeometry) | Voegt de opgegeven geometrie toe aan de collectie. |
| [AddRange](../../aspose.gis.geometries/geometrycollection/addrange/)(IEnumerable&lt;IGeometry&gt;) | Voegt de opgegeven geometrieën toe aan de collectie. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Zet deze geometrie om naar zijn Well-Known Binary-representatie. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Zet deze geometrie om naar zijn Well-Known Binary-representatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| override [Clone](../../aspose.gis.geometries/multilinestring/clone/)() | Kloont deze instantie. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bepaalt of deze geometrie wordt gedekt door een opgegeven geometrie. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bepaalt of deze geometrie een opgegeven geometrie dekt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie elkaar kruisen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Trekt een opgegeven geometrie af van deze geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bepaalt of deze geometrie losstaat van een opgegeven geometrie. |
| [Equals](../../aspose.gis.geometries/geometrycollection/equals/)(IGeometryCollection) | Geeft aan of het huidige object gelijk is aan een ander object van hetzelfde type. |
| override [Equals](../../aspose.gis.geometries/geometrycollection/equals/)(object) | Bepaalt of het opgegeven object gelijk is aan het huidige object. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berekent het oppervlak van deze geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berekent een buffergebied rond deze geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berekent het zwaartepunt van deze geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berekent de convexe omhulling van deze geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berekent de minimale afstand tussen deze geometrie en een opgegeven geometrie. |
| [GetEnumerator](../../aspose.gis.geometries/geometrycollection/getenumerator/)() | Retourneert een enumerator die door de collectie iterereert. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berekent en retourneert een begrenzende extent van deze geometrie. |
| override [GetHashCode](../../aspose.gis.geometries/geometrycollection/gethashcode/)() | Dient als de standaard hash-functie. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berekent de lengte van deze geometrie. |
| [GetPointOnSurface](../../aspose.gis.geometries/geometrycollection/getpointonsurface/)() | Vindt een punt dat gegarandeerd op een van de oppervlakken in deze collectie ligt. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Bouwt een intersectie tussen deze geometrie en een opgegeven geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bepaalt of deze geometrie een opgegeven extent intersecteert. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie intersecteren. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bepaalt of deze geometrie overlapt met een opgegeven geometrie. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bepaalt of de DE-9IM-intersectiematrix van deze geometrie en een opgegeven geometrie overeenkomt met het opgegeven patroon. |
| [RemoveAt](../../aspose.gis.geometries/geometrycollection/removeat/)(int) | Verwijdert de opgegeven geometrie uit de collectie. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometrycollection/replacepolygonsbylines/)() | Haalt polygonen op die als lijnen van deze geometrie worden weergegeven. (2 methoden) |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rondt de M-coördinaat af op een opgegeven aantal fractionele cijfers. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rondt de X- en Y-coördinaten af op een opgegeven aantal fractionele cijfers. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rondt de Z-coördinaat af op een opgegeven aantal fractionele cijfers. |
| override [SetEmpty](../../aspose.gis.geometries/geometrycollection/setempty/)() | Maakt deze [`Geometry`](../geometry/) leeg. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bepaalt of deze geometrie ruimtelijk een opgegeven geometrie bevat. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bepaalt of deze geometrie ruimtelijk gelijk is aan een opgegeven geometrie. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Bouwt een symmetrisch verschil tussen deze geometrie en een opgegeven geometrie. |
| [ToEditable](../../aspose.gis.geometries/multilinestring/toeditable/#toeditable_3)() | Haalt een bewerkbare kopie van deze geometrie op. (4 methoden) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Haalt een bewerkbare kopie van deze geometrie op. |
| [ToLinearGeometry](../../aspose.gis.geometries/multicurve/tolineargeometry/)() | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`. (3 methoden) |
| [ToLinearGeometry](../../aspose.gis.geometries/multicurve/tolineargeometry/)(double) | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`. (3 methoden) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Vertaal deze geometrie naar een Svg-representatie. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie elkaar raken. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Voegt deze geometrie en een opgegeven geometrie samen. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bepaalt of deze geometrie zich binnen een opgegeven extent bevindt. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bepaalt of deze geometrie zich binnen een opgegeven geometrie bevindt. |

### Zie ook

* class [MultiCurve](../multicurve/)
* interface [IMultiLineString](../imultilinestring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


