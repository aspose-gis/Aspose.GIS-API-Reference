---
title: "AbstractPath.Location"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété AbstractPath. Obtient une représentation sous forme de chaîne de l'emplacement de cet AbstractPath"
type: docs
weight: 30
url: /fr/net/aspose.gis/abstractpath/location/
---
## AbstractPath.Location property

Obtient une représentation sous forme de chaîne de l'emplacement de cet `AbstractPath`.

```csharp
public abstract string Location { get; }
```

## Remarques

Deux [`AbstractPath`](../)s dont les `Location`s sont égaux pointent vers le même fichier ou répertoire. La représentation sous forme de chaîne doit utiliser le [`Separator`](../separator/) pour séparer les niveaux de répertoire.  Par exemple, pour le système de fichiers local, un emplacement est un chemin de fichier, pour les blobs Azure il peut s'agir d'un chemin vers le blob au sein d'un conteneur de blobs.

### Voir aussi

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


