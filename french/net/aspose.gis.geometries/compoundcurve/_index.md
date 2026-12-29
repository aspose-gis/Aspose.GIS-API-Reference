---
title: "Classe CompoundCurve"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Geometries.CompoundCurve. Une courbe qui représente une séquence de courbes contiguës telles que les courbes adjacentes sont jointes à leurs points d'extrémité."
type: docs
weight: 2670
url: /fr/net/aspose.gis.geometries/compoundcurve/
---
## CompoundCurve class

Une courbe qui représente une séquence de courbes contiguës de sorte que les courbes adjacentes sont jointes à leurs extrémités.

```csharp
public class CompoundCurve : Curve, ICompoundCurve
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [CompoundCurve](compoundcurve/#constructor)() | Initialise une nouvelle instance de la classe `CompoundCurve`. |
| [CompoundCurve](compoundcurve/#constructor_1)(ICompoundCurve) | Initialise une nouvelle instance de la classe `CompoundCurve`. |
| [CompoundCurve](compoundcurve/#constructor_2)(IEnumerable&lt;ICurve&gt;) | Initialise une nouvelle instance de la classe `CompoundCurve`. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Obtient le nombre de dimensions de coordonnées pour ce [`Geometry`](../geometry/). |
| [Count](../../aspose.gis.geometries/compoundcurve/count/) { get; } | Obtient le nombre de courbes dans le [`ICompoundCurve`](../icompoundcurve/). |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Obtient la dimension topologique de ce [`Geometry`](../geometry/). |
| override [EndPoint](../../aspose.gis.geometries/compoundcurve/endpoint/) { get; } | Renvoie une copie du point final de la courbe. |
| override [GeometryType](../../aspose.gis.geometries/compoundcurve/geometrytype/) { get; } | Obtient le type de la géométrie. |
| override [HasCurveGeometry](../../aspose.gis.geometries/compoundcurve/hascurvegeometry/) { get; } | Obtient une valeur indiquant si cette géométrie est ou contient une géométrie courbe (non linéaire). |
| [HasM](../../aspose.gis.geometries/compoundcurve/hasm/) { get; set; } | Obtient une valeur indiquant si cette instance possède une coordonnée M. |
| [HasZ](../../aspose.gis.geometries/compoundcurve/hasz/) { get; set; } | Obtient une valeur indiquant si cette instance possède une coordonnée Z. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Obtient une valeur indiquant si une courbe est fermée. Une courbe est fermée si son point de départ est égal à son point final. |
| override [IsEmpty](../../aspose.gis.geometries/compoundcurve/isempty/) { get; } | Obtient une valeur indiquant si cette instance est vide. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Obtient une valeur indiquant si cette instance est simple du point de vue SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Obtient une valeur indiquant si cette instance est valide. |
| [Item](../../aspose.gis.geometries/compoundcurve/item/) { get; } | Obtient le [`ICurve`](../icurve/) à l'index spécifié. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/compoundcurve/spatialreferencesystem/) { get; set; } | Obtient le SpatialReferenceSystem de cette instance. Cette propriété peut être `null` si le SpatialReferenceSystem n'est pas défini. L'affectation d'un nouveau SpatialReferenceSystem n'effectuera aucune transformation de coordonnées, seul la référence sera modifiée. |
| override [StartPoint](../../aspose.gis.geometries/compoundcurve/startpoint/) { get; } | Renvoie une copie du point de départ de la courbe. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddCurve](../../aspose.gis.geometries/compoundcurve/addcurve/)(ICurve) | Ajoute une courbe à la fin de ce `CompoundCurve`. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Convertit cette géométrie en sa représentation Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Convertit cette géométrie en sa représentation Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Exporte cette géométrie vers une représentation d'image. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporte cette géométrie vers une représentation d'image. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Exporte cette géométrie vers une représentation d'image. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Convertit cette géométrie en sa représentation Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Convertit cette géométrie en sa représentation Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Convertit cette géométrie en sa représentation Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/compoundcurve/clone/)() | Clone cette instance. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Détermine si cette géométrie est couverte par une géométrie spécifiée. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Détermine si cette géométrie couvre une géométrie spécifiée. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Détermine si cette géométrie et une géométrie spécifiée se croisent. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Soustrait une géométrie spécifiée de cette géométrie. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Détermine si cette géométrie est disjointe d'une géométrie spécifiée. |
| [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals)(ICompoundCurve) | Indique si l'objet actuel est égal à un autre objet du même type. |
| override [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals_1)(object) | Détermine si l'objet spécifié est égal à l'objet actuel. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Calcule la surface de cette géométrie. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Calcule une zone tampon autour de cette géométrie. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Calcule le centroïde de cette géométrie. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Calcule l'enveloppe convexe de cette géométrie. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Calcule la distance minimale entre cette géométrie et une géométrie spécifiée. |
| [GetEnumerator](../../aspose.gis.geometries/compoundcurve/getenumerator/)() | Renvoie un énumérateur qui parcourt la collection. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Calcule et renvoie l'étendue de délimitation de cette géométrie. |
| override [GetHashCode](../../aspose.gis.geometries/compoundcurve/gethashcode/)() | Servir de fonction de hachage par défaut. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Calcule la longueur de cette géométrie. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Construit une intersection entre cette géométrie et une géométrie spécifiée. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Détermine si cette géométrie intersecte une étendue spécifiée. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Détermine si cette géométrie et une géométrie spécifiée intersectent. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Détermine si cette géométrie se chevauche avec une géométrie spécifiée. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Détermine si la matrice d'intersection DE-9IM de cette géométrie et d'une géométrie spécifiée correspond au modèle fourni. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Obtient les polygones représentés comme des lignes de cette géométrie. |
| override [Reverse](../../aspose.gis.geometries/compoundcurve/reverse/)() | Inverse ce `CompoundCurve`. C’est‑à‑dire – inverser l'ordre des courbes et chaque courbe à l'intérieur de ce courbe composée. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Arrondit la coordonnée M à un nombre spécifié de chiffres fractionnaires. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Arrondit les coordonnées X et Y à un nombre spécifié de chiffres fractionnaires. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Arrondit la coordonnée Z à un nombre spécifié de chiffres fractionnaires. |
| override [SetEmpty](../../aspose.gis.geometries/compoundcurve/setempty/)() | Rend cette [`Geometry`](../geometry/) vide. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Détermine si cette géométrie contient spatialement une géométrie spécifiée. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Détermine si cette géométrie est spatialement égale à une géométrie spécifiée. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Construit une différence symétrique entre cette géométrie et une géométrie spécifiée. |
| [ToEditable](../../aspose.gis.geometries/compoundcurve/toeditable/#toeditable)() | Obtient une copie modifiable de cette géométrie. (3 méthodes) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Obtient une copie modifiable de cette géométrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut. (2 méthodes) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée. (2 méthodes) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Traduit cette géométrie en représentation Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Détermine si cette géométrie et une géométrie spécifiée se touchent. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Unit cette géométrie et une géométrie spécifiée. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Détermine si cette géométrie se trouve dans une étendue spécifiée. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Détermine si cette géométrie se trouve dans une géométrie spécifiée. |
| [operator ==](../../aspose.gis.geometries/compoundcurve/op_equality/) | Implémente l'opérateur ==. |
| [operator !=](../../aspose.gis.geometries/compoundcurve/op_inequality/) | Implémente l'opérateur !=. |

## Remarques

Une courbe composée ne peut pas contenir d'autres courbes composées.

### Voir aussi

* class [Curve](../curve/)
* interface [ICompoundCurve](../icompoundcurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


