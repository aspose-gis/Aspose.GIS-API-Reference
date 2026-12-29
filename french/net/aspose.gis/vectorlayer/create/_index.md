---
title: "VectorLayer.Create"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode VectorLayer. Crée la couche et l'ouvre pour ajouter de nouvelles entités"
type: docs
weight: 10
url: /fr/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Crée la couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |

### Valeur de retour

Une couche en écriture seule.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Crée la couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une couche en écriture seule.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Crée la couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |

### Valeur de retour

Une couche en écriture seule.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Crée la couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |
| options | DriverOptions | Options spécifiques au pilote. |

### Valeur de retour

Une couche en écriture seule.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur d'écriture de l'entité dans le fichier. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Crée la couche et l'ouvre en mode ajout.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Crée la couche et l'ouvre en mode ajout.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Crée la couche et l'ouvre en mode ajout.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |
| options | DriverOptions | Options spécifiques au pilote. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |

### Voir aussi

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Crée la couche et l'ouvre en mode ajout.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| pilote | FileDriver | Pilote à utiliser. |
| options | DriverOptions | Options spécifiques au pilote. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le chemin est `null`. |
| ArgumentException | L'objet Options a un type incorrect pour ce pilote. |
| [GisException](../../gisexception/) | Erreur lors de la lecture ou de l'écriture de l'entité depuis/vers le fichier. |
| IOException | Une erreur d’E/S s’est produite. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. Utilisez [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) pour vérifier si le système de référence spatiale est pris en charge. |

### Voir aussi

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


