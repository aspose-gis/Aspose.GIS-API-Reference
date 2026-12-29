---
title: "VectorLayer.Convert"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Convertit une couche vers un format différent."
type: docs
weight: 220
url: /fr/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Convertit une couche en un format différent.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| sourcePath | String | Chemin vers la couche qui sera convertie. |
| sourceDriver | FileDriver | Le pilote de format pour la couche source. |
| destinationPath | String | Chemin vers la couche qui sera créée à la suite de la conversion. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de destination. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'un des chemins est `null`. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Convertit une couche en un format différent.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| sourcePath | AbstractPath | Chemin vers la couche qui sera convertie. |
| sourceDriver | FileDriver | Le pilote de format pour la couche source. |
| destinationPath | AbstractPath | Chemin vers la couche qui sera créée à la suite de la conversion. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de destination. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'un des chemins est `null`. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Convertit une couche en un format différent.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| sourcePath | String | Chemin vers la couche qui sera convertie. |
| sourceDriver | FileDriver | Le pilote de format pour la couche source. |
| destinationPath | String | Chemin vers la couche qui sera créée à la suite de la conversion. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de destination. |
| options | ConversionOptions | Options pour la procédure de conversion. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'un des chemins est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale spécifié dans *options* n'est pas pris en charge par *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformation de la géométrie des entités du système de référence spatiale source vers le système de référence spatiale cible a échoué. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Convertit une couche en un format différent.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| sourcePath | AbstractPath | Chemin vers la couche qui sera convertie. |
| sourceDriver | FileDriver | Le pilote de format pour la couche source. |
| destinationPath | AbstractPath | Chemin vers la couche qui sera créée à la suite de la conversion. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de destination. |
| options | ConversionOptions | Options pour la procédure de conversion. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'un des chemins est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale spécifié dans *options* n'est pas pris en charge par *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformation de la géométrie des entités du système de référence spatiale source vers le système de référence spatiale cible a échoué. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


