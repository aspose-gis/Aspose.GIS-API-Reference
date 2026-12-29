---
title: "Classe GeographicSpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. Un SRS géographique est un SRS basé sur la longitude et la latitude. Un SRS géographique peut être bidimensionnel ou tridimensionnel. Si le SRS géographique est tridimensionnel, il s'agit en fait d'un SRS composé d'un SRS bidimensionnel et d'un SRS vertical."
type: docs
weight: 4580
url: /fr/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Un SRS géographique est un SRS basé sur la longitude et la latitude. Un SRS géographique peut être bidimensionnel ou tridimensionnel. Si le SRS géographique est tridimensionnel, il s'agit en fait d'un SRS composé d'un SRS bidimensionnel et d'un SRS vertical.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Unité, utilisée pour les dimensions angulaires, dans ce SRS. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Renvoie ce SRS converti en [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Utilisez [`IsCompound`](../spatialreferencesystem/iscompound/) pour savoir si la conversion est possible. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Renvoie ce SRS converti en [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Renvoie cet objet. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Renvoie ce SRS converti en [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Renvoie ce SRS converti en [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Renvoie ce SRS converti en [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Ordre des axes dans ce SRS. Si ce SRS n'est pas valide et possède des directions d'axes incorrectes, Invalid est renvoyé. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Renvoie le nombre de dimensions dans ce SRS. Pour un SRS géographique, cela peut être : deux - si c'est un SRS géographique unique. trois - si c'est un SRS composé, qui consiste en un SRS géographique bidimensionnel unique et un SRS vertical, ajoutant ainsi une troisième dimension. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Renvoie le datum géographique de ce SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Renvoie `true`, car le SRS géographique possède toujours le méridien principal. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Renvoie `true`, car le SRS géographique possède toujours le méridien principal. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Renvoie si ce SRS est composé (une union de deux SRS). Les combinaisons suivantes de SRS dans un SRS composé sont considérées comme valides : Geographic SRS + Vertical SRS, auquel cas le type du SRS composé sera Geographic. Projected SRS + Vertical SRS, auquel cas le type du SRS composé sera Projected. Si la combinaison des SRS diffère, le type du SRS composé sera Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Renvoie si ce SRS est simple (pas une union de deux SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Identique à [`Validate`](../spatialreferencesystem/validate/), mais ne renvoie pas de message d'erreur. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Renvoie le méridien principal de ce SRS. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Renvoie Geographic. |

## Méthodes

| Nom | Description |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Renvoie la représentation de ce SRS sous forme de chaîne WKT. La chaîne WKT résultante correspondra à la spécification OGC 01-009, généralement nommée "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Obtient [`Axis`](../axis/) qui décrit la dimension. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Obtient [`Unit`](../unit/) de la dimension. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Détecte si ce SRS est équivalent à un autre SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Déterminez si ce SRS est valide. |

### Voir aussi

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


