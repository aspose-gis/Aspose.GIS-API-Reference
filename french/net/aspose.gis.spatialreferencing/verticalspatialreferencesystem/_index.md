---
title: "Classe VerticalSpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem classe. Le SRS vertical est un SRS unidimensionnel qui décrit les coordonnées de hauteur."
type: docs
weight: 4760
url: /fr/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Le SRS vertical est un SRS unidimensionnel qui décrit les coordonnées de hauteur.

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Renvoie ce SRS converti en [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Utilisez [`IsCompound`](../spatialreferencesystem/iscompound/) pour savoir si la conversion est possible. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Renvoie ce SRS converti en [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Renvoie ce SRS converti en [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Renvoie ce SRS converti en [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Renvoie ce SRS converti en [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Utilisez [`Type`](../spatialreferencesystem/type/) pour savoir si la conversion est possible. |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | Renvoie ce SRS. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | Renvoie 1, car le SRS vertical est toujours unidimensionnel. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | Lance InvalidOperationException, car le SRS vertical n'a pas de datum géographique. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | Renvoie `false`, car le SRS vertical n'a pas de datum géographique. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | Renvoie `false`, car le SRS vertical n'a pas de méridien principal. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Renvoie si ce SRS est composé (une union de deux SRS). Les combinaisons suivantes de SRS dans un SRS composé sont considérées comme valides : Geographic SRS + Vertical SRS, auquel cas le type du SRS composé sera Geographic. Projected SRS + Vertical SRS, auquel cas le type du SRS composé sera Projected. Si la combinaison des SRS diffère, le type du SRS composé sera Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Renvoie si ce SRS est simple (pas une union de deux SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Identique à [`Validate`](../spatialreferencesystem/validate/), mais ne renvoie pas de message d'erreur. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | Lance InvalidOperationException, car le SRS vertical n'a pas de méridien principal. |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Renvoie Vertical. |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | Datum utilisé dans ce SRS. |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | Unité utilisée dans ce SRS. |

## Méthodes

| Nom | Description |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Renvoie la représentation de ce SRS sous forme de chaîne WKT. La chaîne WKT résultante correspondra à la spécification OGC 01-009, généralement nommée "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | Obtient [`Axis`](../axis/) qui décrit la dimension. |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | Obtient [`Unit`](../unit/) de la dimension. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Détecte si ce SRS est équivalent à un autre SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | Détermine si ce SRS est valide. Voir [`Validate`](../spatialreferencesystem/validate/) pour la description de la validité. |

### Voir aussi

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


