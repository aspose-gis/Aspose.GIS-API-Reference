---
title: "FileDriver.OpenLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileDriver. Ouvre la couche en lecture."
type: docs
weight: 90
url: /fr/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Ouvre la couche en lecture.

```csharp
public VectorLayer OpenLayer(string path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches vectorielles (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Ouvre la couche en lecture.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches vectorielles (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Ouvre la couche en lecture.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches vectorielles (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Ouvre la couche en lecture.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'entité depuis le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas ouvrir les couches vectorielles (voir [`CanOpenLayers`](../canopenlayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


