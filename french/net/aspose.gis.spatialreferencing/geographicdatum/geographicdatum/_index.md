---
title: "GeographicDatum.GeographicDatum"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Constructeur GeographicDatum. Crée une nouvelle instance"
type: docs
weight: 10
url: /fr/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Crée une nouvelle instance.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom de ce datum. |
| ellipsoïde | Ellipsoid | Ellipsoïde de ce datum. Ne peut pas être nul. |
| toWgs84Parameters | BursaWolfParameters | Paramètres pouvant être fournis à la formule bursa wolf, pour convertir les coordonnées de ce datum en coordonnées du datum WGS84. Si ce datum est proche de WGS84 et qu'aucune transformation n'est nécessaire, transmettez les paramètres bursa wolf avec toutes les valeurs à 0. Si nul, ToWgs84 sera défini sur les paramètres [`IsNull`](../../bursawolfparameters/isnull/). |
| identifiant | Identifiant | Identifiant de ce datum. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | ellipsoïde est nul. |

### Voir aussi

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


