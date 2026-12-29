---
title: "Dataset.OpenLayerAt"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Dataset. Ouvre la couche à l'index spécifié en lecture"
type: docs
weight: 140
url: /fr/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Ouvre la couche à l'index spécifié en lecture.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| indice | Int32 | Index de la couche à ouvrir. |
| options | DriverOptions | Options d'ouverture. |

### Valeur de retour

La couche ouverte en lecture.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour cet ensemble de données. |
| ArgumentOutOfRangeException | L'index est hors limites |
| ArgumentException | L'objet Options a un type incorrect pour cet ensemble de données. |
| [GisException](../../gisexception/) | Erreur de lecture de l'entité depuis la couche. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


