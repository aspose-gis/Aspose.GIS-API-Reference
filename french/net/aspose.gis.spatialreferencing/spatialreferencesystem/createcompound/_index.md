---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Créer un SRS composé"
type: docs
weight: 340
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Créez un SRS composé.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom du nouveau SRS. |
| head | SpatialReferenceSystem | SRS de tête du nouveau SRS. |
| tail | SpatialReferenceSystem | SRS de queue du nouveau SRS. |
| identifiant | Identifiant | Identifiant qui sera attaché au SRS. Attacher un Identifiant ne modifiera pas les autres paramètres du SRS. Il vous appartient de garantir la cohérence de l'identifiant et des paramètres du SRS. |

### Valeur de retour

Nouveau SRS composé.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Tout argument sauf *identifier* est `null`. |
| InvalidOperationException | *head* ou *tail* sont eux-mêmes des SRS composés. |

### Voir aussi

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


