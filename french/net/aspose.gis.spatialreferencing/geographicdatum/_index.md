---
title: "Classe GeographicDatum"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.SpatialReferencing.GeographicDatum. Le datum géographique relie la longitude et la latitude à un endroit particulier sur la Terre."
type: docs
weight: 4570
url: /fr/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Le datum géographique relie la longitude et la latitude à un lieu particulier sur la Terre.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Crée une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | Datum ETRS 89. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | Datum NAD 83. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | Datum OSGB 1936. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | Datum WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | Datum WGS 84. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Ellipsoïde, utilisé dans ce datum pour approximer la Terre. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Si l'identifiant de cet objet est un identifiant EPSG, renvoyez son code. Sinon, renvoyez -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifiant de cet objet identifiable. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nom de cet objet. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | Paramètres BursaWolf qui peuvent être utilisés pour transformer les coordonnées de ce datum en coordonnées du datum WGS84. |

## Méthodes

| Nom | Description |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | Détermine si deux datums sont équivalents. Les mêmes coordonnées de datums équivalents correspondent au même endroit sur la Terre. Certains paramètres de datums équivalents peuvent être différents, par exemple [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | Détermine si deux datums sont équivalents. Les mêmes coordonnées de datums équivalents correspondent au même endroit sur la Terre. Certains paramètres de datums équivalents peuvent être différents, par exemple [`Name`](../identifiableobject/name/). |

### Voir aussi

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


