---
title: "FileGdbDriver.OpenDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileGdbDriver. Ouvre le jeu de données"
type: docs
weight: 80
url: /fr/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Ouvre l'ensemble de données.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de la couche depuis le jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Ouvre l'ensemble de données.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de la couche depuis le jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Ouvre l'ensemble de données.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de la couche depuis le jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


