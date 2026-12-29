---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "SpatialReferenceSystem méthode. Crée un SRS vertical"
type: docs
weight: 390
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Créez un SRS vertical.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom du SRS. Si `null`. |
| verticalDatum | VerticalDatum | Datum à utiliser dans le SRS. |
| verticalUnit | Unit | Unité à utiliser dans le SRS. Si `null`, [`Meter`](../../unit/meter/) sera utilisé. |
| verticalAxis | Axe | Axe avec la direction "up" ou "down", à utiliser dans le SRS. Si `null`, l'axe avec la direction up sera utilisé. |
| identifiant | Identifiant | Identifiant qui sera attaché au SRS. Attacher un Identifiant ne modifiera pas les autres paramètres du SRS. Il vous appartient de garantir la cohérence de l'identifiant et des paramètres du SRS. |

### Valeur de retour

Nouveau SRS vertical.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | *verticalAxis* direction n'est pas up ou down. |
| ArgumentNullException | Certains des paramètres requis sont null. |

### Voir aussi

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


