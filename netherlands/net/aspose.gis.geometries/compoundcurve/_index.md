---
title: "Klasse CompoundCurve"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Geometries.CompoundCurve klasse. Een curve die een reeks aaneengesloten curven voorstelt, zodat aangrenzende curven bij hun eindpunten zijn verbonden."
type: docs
weight: 2670
url: /nl/net/aspose.gis.geometries/compoundcurve/
---
## CompoundCurve class

Een curve die een reeks aaneengesloten curven weergeeft, waarbij aangrenzende curven bij hun eindpunten zijn verbonden.

```csharp
public class CompoundCurve : Curve, ICompoundCurve
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [CompoundCurve](compoundcurve/#constructor)() | Initialiseert een nieuwe instantie van de `CompoundCurve` klasse. |
| [CompoundCurve](compoundcurve/#constructor_1)(ICompoundCurve) | Initialiseert een nieuwe instantie van de `CompoundCurve` klasse. |
| [CompoundCurve](compoundcurve/#constructor_2)(IEnumerable&lt;ICurve&gt;) | Initialiseert een nieuwe instantie van de `CompoundCurve` klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Haalt het aantal coördinaatdimensies op voor deze [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/compoundcurve/count/) { get; } | Haalt het aantal curven op in de [`ICompoundCurve`](../icompoundcurve/). |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Haalt de topologische dimensie op van deze [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/compoundcurve/endpoint/) { get; } | Retourneert een kopie van het eindpunt van de curve. |
| override [GeometryType](../../aspose.gis.geometries/compoundcurve/geometrytype/) { get; } | Haalt het type van de geometrie op. |
| override [HasCurveGeometry](../../aspose.gis.geometries/compoundcurve/hascurvegeometry/) { get; } | Haalt een waarde op die aangeeft of deze geometrie een kromme (niet lineaire) geometrie is of bevat. |
| [HasM](../../aspose.gis.geometries/compoundcurve/hasm/) { get; set; } | Haalt een waarde op die aangeeft of deze instantie een M-coördinaat heeft. |
| [HasZ](../../aspose.gis.geometries/compoundcurve/hasz/) { get; set; } | Haalt een waarde op die aangeeft of deze instantie een Z-coördinaat heeft. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Haalt een waarde op die aangeeft of een curve gesloten is. Een curve is gesloten als het startpunt gelijk is aan het eindpunt. |
| override [IsEmpty](../../aspose.gis.geometries/compoundcurve/isempty/) { get; } | Haalt een waarde op die aangeeft of deze instantie leeg is. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Haalt een waarde op die aangeeft of deze instantie simpel is vanuit SFA-perspectief. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Haalt een waarde op die aangeeft of deze instantie geldig is. |
| [Item](../../aspose.gis.geometries/compoundcurve/item/) { get; } | Haalt de [`ICurve`](../icurve/) op op de opgegeven index. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/compoundcurve/spatialreferencesystem/) { get; set; } | Haalt het SpatialReferenceSystem van dit exemplaar op. Deze eigenschap kan `null` zijn, als SpatialReferenceSystem niet is ingesteld. Het toewijzen van een nieuw SpatialReferenceSystem voert geen coördinatentransformatie uit, alleen de referentie verandert. |
| override [StartPoint](../../aspose.gis.geometries/compoundcurve/startpoint/) { get; } | Retourneert een kopie van het startpunt van de curve. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AddCurve](../../aspose.gis.geometries/compoundcurve/addcurve/)(ICurve) | Voegt een curve toe aan het einde van deze `CompoundCurve`. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Zet deze geometrie om naar zijn Well-Known Binary-representatie. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Zet deze geometrie om naar zijn Well-Known Binary-representatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporteer deze geometrie naar een afbeeldingsrepresentatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Zet deze geometrie om naar zijn Well-Known Text-representatie. |
| override [Clone](../../aspose.gis.geometries/compoundcurve/clone/)() | Kloont deze instantie. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bepaalt of deze geometrie wordt gedekt door een opgegeven geometrie. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bepaalt of deze geometrie een opgegeven geometrie dekt. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie elkaar kruisen. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Trekt een opgegeven geometrie af van deze geometrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bepaalt of deze geometrie losstaat van een opgegeven geometrie. |
| [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals)(ICompoundCurve) | Geeft aan of het huidige object gelijk is aan een ander object van hetzelfde type. |
| override [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals_1)(object) | Bepaalt of het opgegeven object gelijk is aan het huidige object. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Berekent het oppervlak van deze geometrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Berekent een buffergebied rond deze geometrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Berekent het zwaartepunt van deze geometrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Berekent de convexe omhulling van deze geometrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Berekent de minimale afstand tussen deze geometrie en een opgegeven geometrie. |
| [GetEnumerator](../../aspose.gis.geometries/compoundcurve/getenumerator/)() | Retourneert een enumerator die door de collectie iterereert. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Berekent en retourneert een begrenzende extent van deze geometrie. |
| override [GetHashCode](../../aspose.gis.geometries/compoundcurve/gethashcode/)() | Dient als de standaard hash-functie. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Berekent de lengte van deze geometrie. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Bouwt een intersectie tussen deze geometrie en een opgegeven geometrie. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bepaalt of deze geometrie een opgegeven extent intersecteert. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie intersecteren. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bepaalt of deze geometrie overlapt met een opgegeven geometrie. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bepaalt of de DE-9IM-intersectiematrix van deze geometrie en een opgegeven geometrie overeenkomt met het opgegeven patroon. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Haalt polygonen op die als lijnen van deze geometrie worden weergegeven. |
| override [Reverse](../../aspose.gis.geometries/compoundcurve/reverse/)() | Keert deze `CompoundCurve` om. Dat wil zeggen - de volgorde van curven en elke curve binnen deze samengestelde curve omkeren. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Rondt de M-coördinaat af op een opgegeven aantal fractionele cijfers. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Rondt de X- en Y-coördinaten af op een opgegeven aantal fractionele cijfers. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Rondt de Z-coördinaat af op een opgegeven aantal fractionele cijfers. |
| override [SetEmpty](../../aspose.gis.geometries/compoundcurve/setempty/)() | Maakt deze [`Geometry`](../geometry/) leeg. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bepaalt of deze geometrie ruimtelijk een opgegeven geometrie bevat. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bepaalt of deze geometrie ruimtelijk gelijk is aan een opgegeven geometrie. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Bouwt een symmetrisch verschil tussen deze geometrie en een opgegeven geometrie. |
| [ToEditable](../../aspose.gis.geometries/compoundcurve/toeditable/#toeditable)() | Haalt een bewerkbare kopie van deze geometrie op. (3 methoden) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Haalt een bewerkbare kopie van deze geometrie op. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de standaard `tolerance`. (2 methoden) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Haalt een benaderde of equivalente niet-curve versie van deze geometrie op met de opgegeven `tolerance`. (2 methoden) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Vertaal deze geometrie naar een Svg-representatie. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bepaalt of deze geometrie en een opgegeven geometrie elkaar raken. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Voegt deze geometrie en een opgegeven geometrie samen. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bepaalt of deze geometrie zich binnen een opgegeven extent bevindt. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bepaalt of deze geometrie zich binnen een opgegeven geometrie bevindt. |
| [operator ==](../../aspose.gis.geometries/compoundcurve/op_equality/) | Implementeert de operator ==. |
| [operator !=](../../aspose.gis.geometries/compoundcurve/op_inequality/) | Implementeert de operator !=. |

## Opmerkingen

Samengestelde curve kan geen andere samengestelde curven bevatten.

### Zie ook

* class [Curve](../curve/)
* interface [ICompoundCurve](../icompoundcurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


