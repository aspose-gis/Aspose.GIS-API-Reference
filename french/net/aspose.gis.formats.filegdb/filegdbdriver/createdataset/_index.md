---
title: "FileGdbDriver.CreateDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileGdbDriver. Crée un jeu de données"
type: docs
weight: 50
url: /fr/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Crée un ensemble de données.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le jeu de données. |
| options | FileGdbOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../../../aspose.gis/dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Crée un ensemble de données.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le jeu de données. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../../../aspose.gis/dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Crée un ensemble de données.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le jeu de données. |
| options | FileGdbOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../../../aspose.gis/dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


