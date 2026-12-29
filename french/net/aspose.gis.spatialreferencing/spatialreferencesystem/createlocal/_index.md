---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Créer un système de référence spatiale local"
type: docs
weight: 370
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Créez un système de référence spatiale local.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom du système de référence spatiale. |
| référentiel | LocalDatum | Datum à utiliser dans le SRS. |
| unité | Unité | Unité à utiliser dans le SRS. |
| axes | ICollection`1 | Axes à utiliser dans le SRS. Doit être non vide |
| identifiant | Identifiant | Identifiant qui sera attaché au SRS. Attacher un Identifiant ne modifiera pas les autres paramètres du SRS. Il vous appartient de garantir la cohérence de l'identifiant et des paramètres du SRS. |

### Valeur de retour

Nouveau système de référence spatiale local.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Il doit y avoir au moins un axe. |
| InvalidOperationException | *axes* est vide. |
| ArgumentNullException | Tout argument, sauf *identifier*, est nul. |

### Voir aussi

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


