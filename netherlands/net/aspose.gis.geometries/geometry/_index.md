---
title: "Klasse Geometry"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Geometries.Geometry class. De abstracte basisklasse van de geometrieënhiërarchie"
type: docs
weight: 2700
url: /nl/net/aspose.gis.geometries/geometry/
---
## Geometry class

De abstracte basisklasse van de geometrieënhiërarchie.

```csharp
public abstract class Geometry : IGeometry
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Haalt het aantal coördinaatdimensies op voor deze `Geometry`. |
| abstract [Dimension](../../aspose.gis.geometries/geometry/dimension/) { get; } | Haalt de topologische dimensie op van deze `Geometry`. Als de dimensie onbekend is (bijv. voor een lege GEOMETRYCOLLECTION) wordt Point geretourneerd. |
| abstract [GeometryType](../../aspose.gis.geometries/geometry/geometrytype/) { get; } | Haalt het type van de geometrie op. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Haalt een waarde op die aangeeft of deze geometrie een kromme (niet lineaire) geometrie is of bevat. |
| virtual [HasM](../../aspose.gis.geometries/geometry/hasm/) { get; set; } | Haalt een waarde op die aangeeft of deze instantie een M-coördinaat heeft. |
| virtual [HasZ](../../aspose.gis.geometries/geometry/hasz/) { get; set; } | Haalt een waarde op die aangeeft of deze instantie een Z-coördinaat heeft. |
| virtual [IsEmpty](../../aspose.gis.geometries/geometry/isempty/) { get; } | Haalt een waarde op die aangeeft of deze instantie leeg is. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Haalt een waarde op die aangeeft of deze instantie simpel is vanuit SFA-perspectief. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Haalt een waarde op die aangeeft of deze instantie geldig is. |
| abstract [SpatialReferenceSystem](../../aspose.gis.geometries/geometry/spatialreferencesystem/) { get; set; } | Haalt SpatialReferenceSystem van deze instantie op. Deze eigenschap kan `null` zijn, of als SpatialReferenceSystem onbekend is. Het toewijzen van een nieuwe SpatialReferenceSystem zal geen coördinatentransformatie uitvoeren, alleen de referentie wijzigen. |
| static [Null](../../aspose.gis.geometries/geometry/null/) { get; } | Haalt een instantie van een null-geometry op. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/#asbinary)() | Zet deze geometrie om naar zijn Well-Known Binary-representatie. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/#asbinary_1)(WkbVariant) | Zet deze geometrie om naar zijn Well-Known Binary-representatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/#asimage)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/#asimage_1)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/#asimage_2)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/#astext)() | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/#astext_1)(WktVariant) | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/#astext_2)(WktVariant, NumericFormat) | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| abstract [Clone](../../aspose.gis.geometries/geometry/clone/)() | Kloont deze instantie. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bepaalt of deze geometrie wordt gedekt door een opgegeven geometrie. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bepaalt of deze geometrie een opgegeven geometrie dekt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie elkaar kruisen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Trekt een opgegeven geometrie af van deze geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bepaalt of deze geometrie losstaat van een opgegeven geometrie. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berekent het oppervlak van deze geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berekent een buffergebied rond deze geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berekent het zwaartepunt van deze geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berekent de convexe omhulling van deze geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berekent de minimale afstand tussen deze geometrie en een opgegeven geometrie. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berekent en retourneert een begrenzende extent van deze geometrie. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berekent de lengte van deze geometrie. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Bouwt een intersectie tussen deze geometrie en een opgegeven geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/#intersects)(Extent) | Bepaalt of deze geometrie een opgegeven extent intersecteert. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/#intersects_1)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie intersecteren. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bepaalt of deze geometrie overlapt met een opgegeven geometrie. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bepaalt of de DE-9IM-intersectiematrix van deze geometrie en een opgegeven geometrie overeenkomt met het opgegeven patroon. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Haalt polygonen op die als lijnen van deze geometrie worden weergegeven. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rondt de M-coördinaat af op een opgegeven aantal fractionele cijfers. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rondt de X- en Y-coördinaten af op een opgegeven aantal fractionele cijfers. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rondt de Z-coördinaat af op een opgegeven aantal fractionele cijfers. |
| virtual [SetEmpty](../../aspose.gis.geometries/geometry/setempty/)() | Maakt deze `Geometry` leeg. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bepaalt of deze geometrie ruimtelijk een opgegeven geometrie bevat. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bepaalt of deze geometrie ruimtelijk gelijk is aan een opgegeven geometrie. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Bouwt een symmetrisch verschil tussen deze geometrie en een opgegeven geometrie. |
| [ToEditable](../../aspose.gis.geometries/geometry/toeditable/#toeditable)() | Haalt een bewerkbare kopie van deze geometrie op. |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/#toeditable_1)() | Haalt een bewerkbare kopie van deze geometrie op. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/#tolineargeometry)() | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/#tolineargeometry_1)(double) | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`. |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Vertaal deze geometrie naar een Svg-representatie. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie elkaar raken. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Voegt deze geometrie en een opgegeven geometrie samen. |
| [Within](../../aspose.gis.geometries/geometry/within/#within)(Extent) | Bepaalt of deze geometrie zich binnen een opgegeven extent bevindt. |
| [Within](../../aspose.gis.geometries/geometry/within/#within_1)(IGeometry) | Bepaalt of deze geometrie zich binnen een opgegeven geometrie bevindt. |
| static [FromBinary](../../aspose.gis.geometries/geometry/frombinary/#frombinary)(byte[]) | Maakt een geometrie aan vanuit zijn Well-Known Binary-representatie. |
| static [FromBinary](../../aspose.gis.geometries/geometry/frombinary/#frombinary_1)(byte[], SpatialReferenceSystem) | Maakt een geometrie aan vanuit zijn Well-Known Binary-representatie. |
| static [FromText](../../aspose.gis.geometries/geometry/fromtext/#fromtext)(string) | Maakt een geometrie aan vanuit zijn Well-Known Text-representatie. |
| static [FromText](../../aspose.gis.geometries/geometry/fromtext/#fromtext_1)(string, SpatialReferenceSystem) | Maakt een geometrie aan vanuit zijn Well-Known Text-representatie. |

### Zie ook

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


