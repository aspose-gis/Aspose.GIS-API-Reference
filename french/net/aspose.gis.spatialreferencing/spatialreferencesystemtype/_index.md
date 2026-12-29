---
title: "Enum SpatialReferenceSystemType"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Représente le type de système de référence spatiale"
type: docs
weight: 4720
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Représente le type de système de référence spatiale.

```csharp
public enum SpatialReferenceSystemType
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| Unknown | `0` | Valeur par défaut. Peut être renvoyée depuis [`Type`](../spatialreferencesystem/type/) si c'est un SRS composé avec une combinaison invalide de SRS sous-jacents. Voir [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Le SRS géographique est basé sur la longitude angulaire et la latitude angulaire. Le SRS géographique peut être converti en [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) via la méthode [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | Le SRS géocentrique est un SRS cartésien tridimensionnel avec l'origine au centre de la Terre. Le SRS géocentrique peut être converti en [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) via la méthode [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | Le SRS projeté est basé sur X linéaire et Y linéaire. C'est le résultat de l'application d'une projection sur un SRS géographique. Le SRS projeté peut être converti en [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) via la méthode [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | Le SRS vertical décrit la coordonnée de hauteur linéaire. Le SRS vertical peut être converti en [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) via la méthode [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | Le SRS local relie les coordonnées à un objet, autre que la Terre. Le SRS local peut être converti en [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) via la méthode [`AsLocal`](../spatialreferencesystem/aslocal/). |

### Voir aussi

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


