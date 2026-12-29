---
title: "FileDriver.CreateLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FileDriver. Crée la couche et l'ouvre en ajout."
type: docs
weight: 60
url: /fr/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(string path)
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
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas créer des couches vectorielles (voir [`CanCreateLayers`](../cancreatelayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas créer des couches vectorielles (voir [`CanCreateLayers`](../cancreatelayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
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
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas créer des couches vectorielles (voir [`CanCreateLayers`](../cancreatelayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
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
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le pilote ne peut pas créer des couches vectorielles (voir [`CanCreateLayers`](../cancreatelayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Crée la couche et l'ouvre en mode ajout.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |
| NotSupportedException | Le pilote ne peut pas créer des couches vectorielles (voir [`CanCreateLayers`](../cancreatelayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crée la couche et l'ouvre en mode ajout.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |
| NotSupportedException | Le pilote ne peut pas créer des couches vectorielles (voir [`CanCreateLayers`](../cancreatelayers/)). |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


