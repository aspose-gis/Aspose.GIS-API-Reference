---
title: "Classe Dataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Dataset. Un jeu de données est la collection d'instances VectorLayer"
type: docs
weight: 1430
url: /fr/net/aspose.gis/dataset/
---
## Dataset class

Un jeu de données est la collection d'instances [`VectorLayer`](../vectorlayer/).

```csharp
public abstract class Dataset : IDisposable
```

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | Obtient une valeur indiquant si ce jeu de données peut créer des couches vectorielles. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | Obtient une valeur indiquant si ce jeu de données peut supprimer des couches vectorielles. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | Obtient le [`Driver`](./driver/) qui a instancié ce jeu de données. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | Obtient le nombre de couches dans ce jeu de données. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | Crée un ensemble de données. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | Crée un ensemble de données. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Crée un ensemble de données. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | Crée un ensemble de données. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | Ouvre l'ensemble de données. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | Ouvre l'ensemble de données. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | Ouvre l'ensemble de données. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Ouvre l'ensemble de données. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | Ouvre l'ensemble de données. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | Crée une nouvelle couche vectorielle et l'ouvre en mode ajout. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | Crée une nouvelle couche vectorielle et l'ouvre en mode ajout. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | Crée une nouvelle couche vectorielle et l'ouvre en mode ajout. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | Crée une nouvelle couche vectorielle avec le nom spécifié et l'ouvre en mode ajout. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | Crée une nouvelle couche vectorielle avec le nom spécifié et l'ouvre en mode ajout. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | Libère les ressources utilisées par le `Dataset`. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | Ouvre la couche avec le nom spécifié pour la modification. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | Ouvre la couche avec le nom spécifié pour la modification. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | Obtient le nom de la couche à l'index spécifié. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | Vérifie si le jeu de données actuel possède une couche avec un nom spécifique. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | Ouvre la couche avec le nom spécifié en lecture. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | Ouvre la couche à l'index spécifié en lecture. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | Supprime la couche vectorielle avec le nom spécifié. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | Supprime la couche vectorielle à l'index spécifié. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | Renommer la couche dans le jeu de données |

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


