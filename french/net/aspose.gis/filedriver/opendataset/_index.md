---
title: "FileDriver.OpenDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileDriver. Ouvre l'ensemble de données"
type: docs
weight: 80
url: /fr/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Ouvre l'ensemble de données.

```csharp
public Dataset OpenDataset(string path)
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
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Ouvre l'ensemble de données.

```csharp
public Dataset OpenDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Ouvre l'ensemble de données.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Ouvre l'ensemble de données.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les jeux de données (voir [`CanOpenDatasets`](../canopendatasets/)). |

### Voir aussi

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


