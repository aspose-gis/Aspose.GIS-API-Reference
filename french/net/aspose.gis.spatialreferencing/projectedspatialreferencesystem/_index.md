---
title: "Classe ProjectedSpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem. Un SRS projeté est le résultat de l'application d'une projection à un SRS géographique. Un SRS projeté peut être bidimensionnel ou tridimensionnel. Si le SRS projeté est tridimensionnel, il s'agit en fait d'un SRS composé d'un SRS projeté bidimensionnel et d'un SRS vertical unidimensionnel."
type: docs
weight: 4670
url: /fr/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Le SRS projeté est le résultat de l'application d'une projection à un SRS géographique. Un SRS projeté peut être bidimensionnel ou tridimensionnel. Si le SRS projeté est tridimensionnel, il s'agit en fait d'un SRS composé d'un SRS projeté bidimensionnel et d'un SRS vertical unidimensionnel.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Unité utilisée pour les valeurs angulaires dans ce SRS et pour les paramètres angulaires de [`Projection`](./projection/). Correspond à l'unité angulaire de [`Base`](./base/). |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Renvoie ce SRS converti en [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Utilisez [`IsCompound`](../spatialreferencesystem/iscompound/) pour savoir si la conversion est possible. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Renvoie ce SRS converti en [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Renvoie ce SRS converti en [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Renvoie ce SRS converti en [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Renvoie ceci. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Renvoie ce SRS converti en [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Ordre des axes dans ce SRS. Si ce SRS n'est pas valide et possède des directions d'axes incorrectes, Invalid est renvoyé. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | SRS géographique auquel la [`Projection`](./projection/) a été appliquée pour obtenir ce SRS. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Renvoie le nombre de dimensions dans ce SRS. Pour un SRS projeté, cela peut être : deux - si c'est un seul SRS projeté. trois - si c'est un SRS composé, qui consiste en un SRS projeté bidimensionnel unique et un SRS vertical, ajoutant ainsi une troisième dimension. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Renvoie le datum géographique de ce SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Renvoie vrai, car le SRS projeté possède toujours un méridien principal. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Renvoie vrai, car le SRS projeté possède toujours un méridien principal. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Renvoie si ce SRS est composé (une union de deux SRS). Les combinaisons suivantes de SRS dans un SRS composé sont considérées comme valides : Geographic SRS + Vertical SRS, auquel cas le type du SRS composé sera Geographic. Projected SRS + Vertical SRS, auquel cas le type du SRS composé sera Projected. Si la combinaison des SRS diffère, le type du SRS composé sera Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Renvoie si ce SRS est simple (pas une union de deux SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Identique à [`Validate`](../spatialreferencesystem/validate/), mais ne renvoie pas de message d'erreur. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Unité utilisée pour les dimensions linéaires dans ce SRS et pour les paramètres linéaires de [`Projection`](./projection/). |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Renvoie le méridien principal de ce SRS. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Projection appliquée à [`Base`](./base/) pour obtenir ce SRS. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Renvoie Projected. |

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


