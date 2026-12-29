---
title: "MultiStreamPath.Location"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété MultiStreamPath. Obtient une représentation sous forme de chaîne de l'emplacement de cet AbstractPath"
type: docs
weight: 20
url: /fr/net/aspose.gis/multistreampath/location/
---
## MultiStreamPath.Location property

Obtient une représentation sous forme de chaîne de l'emplacement de cet `AbstractPath`.

```csharp
public override string Location { get; }
```

## Remarques

Deux [`AbstractPath`](../../abstractpath/) quelconques qui ont des `Location`s égaux pointent vers le même fichier ou répertoire. La représentation sous forme de chaîne doit utiliser [`Separator`](../separator/) pour séparer les niveaux de répertoire.  Par exemple, pour le système de fichiers local, un emplacement est un chemin de fichier, pour les blobs Azure il peut s'agir d'un chemin vers le blob dans un conteneur de blobs.

### Voir aussi

* class [MultiStreamPath](../)
* namespace [Aspose.Gis](../../multistreampath/)
* assembly [Aspose.GIS](../../../)


