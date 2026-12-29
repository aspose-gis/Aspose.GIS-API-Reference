---
title: "Dataset.OpenLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Dataset. Ouvre la couche avec le nom spécifié en lecture"
type: docs
weight: 130
url: /fr/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Ouvre la couche avec le nom spécifié en lecture.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom de la couche à ouvrir. |
| options | DriverOptions | Options d'ouverture. |

### Valeur de retour

La couche ouverte en lecture.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | La couche avec le nom spécifié n'existe pas; l'objet Options a un type incorrect pour cet ensemble de données. |
| ArgumentException | L'objet Options a un type incorrect pour cet ensemble de données. |
| ArgumentNullException | Le nom est `null`. |
| [GisException](../../gisexception/) | Erreur de lecture de l'entité depuis la couche. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


