---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Crée une transformation de ce SpatialReferenceSystem vers un autre SpatialReferenceSystem"
type: docs
weight: 230
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

Crée une transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`.

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Un autre `SpatialReferenceSystem`. |
| valeur | SpatialReferenceSystemTransformation& | Lorsque cette méthode renvoie `true`, elle contient une transformation ; sinon, elle contient `null`. |

### Valeur de retour

Transformation de ce `SpatialReferenceSystem` vers un autre `SpatialReferenceSystem`.

`true` si la transformation a été créée avec succès ; `false` sinon.

### Voir aussi

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


