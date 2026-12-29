---
title: "Classe CompoundSpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem. Le SRS composé unit deux SRS sous-jacents dont aucun ne peut être composé"
type: docs
weight: 4510
url: /fr/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

Un SRS composé unit deux SRS sous‑jacent, aucun d'entre eux ne pouvant être composé.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Renvoie ceci. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Renvoie ce SRS converti en [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Renvoie la représentation géographique de ce SRS. Si ce SRS composé représente effectivement un SRS géographique, le résultat sera un SRS géographique tridimensionnel (avec les dimensions longitude, latitude, hauteur). Sinon, une exception sera levée. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Renvoie ce SRS converti en [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Renvoie la représentation projetée de ce SRS. Si ce SRS composé représente effectivement un SRS projeté, le résultat sera un SRS projeté tridimensionnel (avec les dimensions X, Y, hauteur). Sinon, une exception sera levée. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Renvoie ce SRS converti en [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Nombre de dimensions. Pour un SRS composé, il s'agit de la somme du nombre de dimensions des SRS sous-jacents. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Renvoie le datum géographique de ce SRS. Si à la fois [`Head`](./head/) et [`Tail`](./tail/) ont un datum géographique, renvoie le datum géographique du head. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Un SRS composé possède un datum géographique si l'un des SRS sous-jacents possède un datum géographique. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Un SRS composé possède un méridien principal si l'un des SRS sous-jacents possède un méridien principal. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | Premier SRS sous-jacent. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | Renvoie `true`. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Renvoie si ce SRS est simple (pas une union de deux SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Identique à [`Validate`](../spatialreferencesystem/validate/), mais ne renvoie pas de message d'erreur. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Renvoie le méridien principal de ce SRS. Si à la fois [`Head`](./head/) et [`Tail`](./tail/) ont un méridien principal, renvoie le méridien principal du head. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | Deuxième SRS sous-jacent. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Type de ce SRS composé. Peut être Geographic si ce SRS composé est une combinaison de SRS géographique et vertical, ou Projected si ce SRS composé est une combinaison de SRS projeté et vertical. |

## Méthodes

| Nom | Description |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Renvoie la représentation de ce SRS sous forme de chaîne WKT. La chaîne WKT résultante correspondra à la spécification OGC 01-009, généralement nommée "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Obtient [`Axis`](../axis/) qui décrit la dimension. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Obtient [`Unit`](../unit/) de la dimension. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Détecte si ce SRS est équivalent à un autre SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Détermine si ce SRS est valide. Voir [`Validate`](../spatialreferencesystem/validate/) pour la description de la validité. |

### Voir aussi

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


