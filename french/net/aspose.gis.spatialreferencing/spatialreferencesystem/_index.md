---
title: "Classe SpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.SpatialReferencing.SpatialReferenceSystem. Le système de référence spatiale mappe les coordonnées aux emplacements sur Terre. Il existe différents types de SRS, voir Type. De plus, si le type de SRS est Geographic ou Projected, le SRS peut être composé ou simple, voir IsCompound."
type: docs
weight: 4700
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Le système de référence spatiale mappe les coordonnées aux emplacements sur Terre. Il existe différents types de SRS, voir [`Type`](./type/). De plus, si le type de SRS est Geographic ou Projected, le SRS peut être composé ou simple, voir [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Retourne ce SRS converti en [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Utilisez [`IsCompound`](./iscompound/) pour savoir si la conversion est possible. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Retourne ce SRS converti en [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Utilisez [`Type`](./type/) pour savoir si la conversion est possible. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Retourne ce SRS converti en [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Utilisez [`Type`](./type/) pour savoir si la conversion est possible. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Retourne ce SRS converti en [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilisez [`Type`](./type/) pour savoir si la conversion est possible. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Retourne ce SRS converti en [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Utilisez [`Type`](./type/) pour savoir si la conversion est possible. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Retourne ce SRS converti en [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Utilisez [`Type`](./type/) pour savoir si la conversion est possible. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Retourne le nombre de dimensions de ce SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Renvoie le datum géographique de ce SRS. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Détermine si ce SRS possède un datum géographique. C'est vrai pour chaque SRS géographique, projeté et géocentrique. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Retourne si ce SRS possède le méridien principal. C'est vrai pour chaque SRS géographique, projeté et géocentrique. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Renvoie si ce SRS est composé (une union de deux SRS). Les combinaisons suivantes de SRS dans un SRS composé sont considérées comme valides : Geographic SRS + Vertical SRS, auquel cas le type du SRS composé sera Geographic. Projected SRS + Vertical SRS, auquel cas le type du SRS composé sera Projected. Si la combinaison des SRS diffère, le type du SRS composé sera Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Renvoie si ce SRS est simple (pas une union de deux SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Identique à [`Validate`](./validate/), mais ne renvoie pas de message d'erreur. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Renvoie le méridien principal de ce SRS. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Obtient le type de ce SRS, voir [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) système de référence spatiale. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimutal à Aire Égale (EPSG:3035) système de référence spatiale. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Conique Conforme (EPSG:3034) système de référence spatiale. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) système de référence spatiale. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) système de référence spatiale. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / Grille Nationale Britannique (EPSG:27700) système de référence spatiale. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) système de référence spatiale. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) système de référence spatiale. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) système de référence spatiale. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Créez un système de référence spatiale basé sur le code EPSG spécifié. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Crée un nouveau `SpatialReferenceSystem` basé sur une chaîne WKT (Well-Known Text). |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Renvoie la représentation de ce SRS sous forme de chaîne WKT. La chaîne WKT résultante correspondra à la spécification OGC 01-009, généralement nommée "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Obtient [`Axis`](../axis/) qui décrit la dimension. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Obtient [`Unit`](../unit/) de la dimension. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Détecte si ce SRS est équivalent à un autre SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Déterminez si ce SRS est valide. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Créez un SRS composé. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Créez un SRS géocentrique à partir de paramètres personnalisés. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Créez un SRS géographique à partir de paramètres personnalisés. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Créez un système de référence spatiale local. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Créez un SRS projeté à partir de paramètres personnalisés. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Créez un SRS vertical. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | Détermine si deux SRS sont équivalents. Les mêmes coordonnées d'un SRS équivalent correspondent au même endroit sur Terre. Certains paramètres d'un SRS équivalent peuvent différer, par exemple [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Créez un système de référence spatiale basé sur le code EPSG spécifié. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Crée un nouveau `SpatialReferenceSystem` basé sur une chaîne WKT (Well-Known Text). |

### Voir aussi

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


