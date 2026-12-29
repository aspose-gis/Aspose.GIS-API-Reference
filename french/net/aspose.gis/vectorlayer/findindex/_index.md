---
title: "VectorLayer.FindIndex"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Recherche l'index d'une Feature selon la condition"
type: docs
weight: 140
url: /fr/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Recherche de l'index d'une [`Feature`](../../feature/) selon la condition.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| correspondance | Func`2 | Prédicat pour la recherche. |

### Valeur de retour

L'index zéro‑basé de la première occurrence d'un [`Feature`](../../feature/) qui correspond aux conditions définies par *match*, si trouvé ; sinon, -1.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Si le prédicat est nul. |

### Voir aussi

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


