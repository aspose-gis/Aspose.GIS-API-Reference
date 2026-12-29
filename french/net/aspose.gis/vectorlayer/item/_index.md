---
title: "VectorLayer.Item"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété VectorLayer. Obtient le Feature à l'index spécifié"
type: docs
weight: 70
url: /fr/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Obtient le [`Feature`](../../feature/) à l'index spécifié.

```csharp
public virtual Feature this[int index] { get; }
```

| Paramètre | Description |
| --- | --- |
| indice | L'index de l'entité. |

### Property Value

Le [`Feature`](../../feature/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | est levée si la couche est ouverte en écriture seule. |
| ArgumentOutOfRangeException | L'indice est hors limites. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


