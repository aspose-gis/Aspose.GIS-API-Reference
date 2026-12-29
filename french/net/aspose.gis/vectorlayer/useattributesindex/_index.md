---
title: "VectorLayer.UseAttributesIndex"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Charge l'index des attributs pour accélérer le filtrage par valeur d'attribut dans les méthodes de filtrage comme WhereGreater. Si l'index n'existe pas, il le crée d'abord. Utilisez forceRebuild pour forcer la recréation de l'index."
type: docs
weight: 200
url: /fr/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Charge l'index d'attributs pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtrage comme [`WhereGreater`](../../featuressequence/wheregreater/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| indexPath | String | Chemin du fichier d'index. |
| attributeName | String | Nom de l'attribut sur lequel construire l'index. |
| forceRebuild | Booléen | Indique s'il faut recréer l'index même s'il existe déjà. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans la couche. |
| IOException | Une erreur d’E/S s’est produite. |
| InvalidOperationException | L'index pour l'attribut spécifié est déjà chargé pour cette couche. |
| [GisException](../../gisexception/) | Le fichier existe et ce n'est pas un fichier d'index d'attribut créé par Aspose.GIS. |

### Voir aussi

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Charge l'index d'attributs pour accélérer le filtrage par valeur d'attributs dans les méthodes de filtrage comme [`WhereGreater`](../../featuressequence/wheregreater/). Si l'index n'existe pas, il le crée d'abord. Utilisez *forceRebuild* pour forcer la recréation de l'index.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| indexPath | AbstractPath | Chemin du fichier d'index. |
| attributeName | String | Nom de l'attribut sur lequel construire l'index. |
| forceRebuild | Booléen | Indique s'il faut recréer l'index même s'il existe déjà. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans la couche. |
| IOException | Une erreur d’E/S s’est produite. |
| InvalidOperationException | L'index pour l'attribut spécifié est déjà chargé pour cette couche. |
| [GisException](../../gisexception/) | Le fichier existe et ce n'est pas un fichier d'index d'attribut créé par Aspose.GIS. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


