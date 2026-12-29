---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileDriver. Détermine si le système de référence spatiale spécifié est pris en charge par le pilote"
type: docs
weight: 100
url: /fr/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Détermine si le système de référence spatiale spécifié est pris en charge par le pilote.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Valeur booléenne indiquant si le système de référence spatiale spécifié est pris en charge par le pilote. `null` est considéré comme pris en charge par tout pilote.

## Remarques

Si le système de référence spatiale n'est pas pris en charge et que vous le transmettez à la méthode [`CreateLayer`](../createlayer/), une NotSupportedException sera levée.

### Voir aussi

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


