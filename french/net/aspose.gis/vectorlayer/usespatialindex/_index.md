---
title: "VectorLayer.UseSpatialIndex"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Charge l'index spatial pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtrage comme WhereIntersects et NearestTo. Si l'index n'existe pas, il le crée d'abord. Utilisez forceRebuild pour forcer la recréation de l'index."
type: docs
weight: 210
url: /fr/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Charge l'index spatial pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtrage comme [`WhereIntersects`](../../featuressequence/whereintersects/) et [`NearestTo`](../nearestto/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| indexPath | String | Chemin du fichier d'index. |
| forceRebuild | Booléen | Indique s'il faut recréer l'index même s'il existe déjà. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| InvalidOperationException | L'index spatial est déjà chargé pour cette couche. |
| [GisException](../../gisexception/) | Le fichier existe et ce n'est pas un fichier d'index spatial créé par Aspose.GIS. |

### Voir aussi

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Charge l'index spatial pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtrage comme [`WhereIntersects`](../../featuressequence/whereintersects/) et [`NearestTo`](../nearestto/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| indexPath | AbstractPath | Chemin du fichier d'index. |
| forceRebuild | Booléen | Indique s'il faut recréer l'index même s'il existe déjà. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| IOException | Une erreur d’E/S s’est produite. |
| InvalidOperationException | L'index spatial est déjà chargé pour cette couche. |
| [GisException](../../gisexception/) | Le fichier existe et ce n'est pas un fichier d'index spatial créé par Aspose.GIS. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


