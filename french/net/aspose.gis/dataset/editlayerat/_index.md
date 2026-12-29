---
title: "Dataset.EditLayerAt"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Dataset. Ouvre la couche avec le nom spécifié pour l'éditer"
type: docs
weight: 100
url: /fr/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Ouvre la couche avec le nom spécifié pour la modification.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| indice | Int32 | Indice de la couche à modifier. |
| options | DriverOptions | Options d'ouverture. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale pour les nouvelles géométries. |

### Valeur de retour

La couche ouverte pour l'édition.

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
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


