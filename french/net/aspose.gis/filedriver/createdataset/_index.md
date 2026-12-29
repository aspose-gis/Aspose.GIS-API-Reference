---
title: "FileDriver.CreateDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileDriver. Crée un jeu de données."
type: docs
weight: 50
url: /fr/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Crée un ensemble de données.

```csharp
public Dataset CreateDataset(string path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le jeu de données. |

### Valeur de retour

Une instance de [`Dataset`](../../dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la création du jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Crée un ensemble de données.

```csharp
public Dataset CreateDataset(AbstractPath path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le jeu de données. |

### Valeur de retour

Une instance de [`Dataset`](../../dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la création du jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Crée un ensemble de données.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le jeu de données. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../../dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la création du jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Crée un ensemble de données.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le jeu de données. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`Dataset`](../../dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la création du jeu de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Le jeu de données existe déjà. |

### Voir aussi

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


