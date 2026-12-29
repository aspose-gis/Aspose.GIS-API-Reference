---
title: "FeaturesSequence.SaveTo"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FeaturesSequence. Enregistre la séquence d'entités dans la couche"
type: docs
weight: 50
url: /fr/net/aspose.gis/featuressequence/saveto/
---
## SaveTo(string, FileDriver) {#saveto_2}

Enregistre la séquence de features dans la couche.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destinationPath | String | Chemin vers la couche de sortie. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de sortie. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Tout argument est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformation de la géométrie des entités du système de référence spatiale source vers le système de référence spatiale cible a échoué. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver) {#saveto}

Enregistre la séquence de features dans la couche.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destinationPath | AbstractPath | Chemin vers la couche de sortie. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de sortie. |

### Exceptions

| exception | condition |
| --- | --- |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformation de la géométrie des entités du système de référence spatiale source vers le système de référence spatiale cible a échoué. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(string, FileDriver, SavingOptions) {#saveto_3}

Enregistre la séquence de features dans la couche.

```csharp
public void SaveTo(string destinationPath, FileDriver destinationDriver, SavingOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destinationPath | String | Chemin vers la couche de sortie. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de sortie. |
| options | SavingOptions | Options pour la procédure d'enregistrement. |

### Exceptions

| exception | condition |
| --- | --- |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformation de la géométrie des entités du système de référence spatiale source vers le système de référence spatiale cible a échoué. |
| NotSupportedException | Le système de référence spatiale spécifié dans *options* n'est pas pris en charge par *destinationDriver*. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)

---

## SaveTo(AbstractPath, FileDriver, SavingOptions) {#saveto_1}

Enregistre la séquence de features dans la couche.

```csharp
public void SaveTo(AbstractPath destinationPath, FileDriver destinationDriver, 
    SavingOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| destinationPath | AbstractPath | Chemin vers la couche de sortie. |
| destinationDriver | FileDriver | Le pilote de format pour la couche de sortie. |
| options | SavingOptions | Options pour la procédure d'enregistrement. |

### Exceptions

| exception | condition |
| --- | --- |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformation de la géométrie des entités du système de référence spatiale source vers le système de référence spatiale cible a échoué. |
| NotSupportedException | Le système de référence spatiale spécifié dans *options* n'est pas pris en charge par *destinationDriver*. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SavingOptions](../../savingoptions/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


