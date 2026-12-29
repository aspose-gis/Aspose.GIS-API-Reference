---
title: "Dataset.CreateLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Dataset méthode. Crée une nouvelle couche vectorielle et l'ouvre en mode ajout"
type: docs
weight: 70
url: /fr/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Crée une nouvelle couche vectorielle et l'ouvre en mode ajout.

```csharp
public virtual VectorLayer CreateLayer()
```

### Valeur de retour

Un [`VectorLayer`](../../vectorlayer/) ouvert en écriture.

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Crée une nouvelle couche vectorielle et l'ouvre en mode ajout.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale de la nouvelle couche. |

### Valeur de retour

Un [`VectorLayer`](../../vectorlayer/) ouvert en écriture.

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Crée une nouvelle couche vectorielle et l'ouvre en mode ajout.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| options | DriverOptions | Options d'ouverture. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale de la nouvelle couche. |

### Valeur de retour

Un [`VectorLayer`](../../vectorlayer/) ouvert en écriture.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | La création de couche n'est pas prise en charge pour cet ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../gisexception/) | Erreur lors de la création de la couche. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Crée une nouvelle couche vectorielle avec le nom spécifié et l'ouvre en mode ajout.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom de la couche. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale de la nouvelle couche. |

### Valeur de retour

Un [`VectorLayer`](../../vectorlayer/) ouvert en écriture.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | La création de couche n'est pas prise en charge pour cet ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../gisexception/) | Erreur lors de la création de la couche. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Crée une nouvelle couche vectorielle avec le nom spécifié et l'ouvre en mode ajout.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom de la couche. |
| options | DriverOptions | Options d'ouverture. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale de la nouvelle couche. |

### Valeur de retour

Un [`VectorLayer`](../../vectorlayer/) ouvert en écriture.

### Exceptions

| exception | condition |
| --- | --- |
| NotSupportedException | La création de couche n'est pas prise en charge pour cet ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |
| [GisException](../../gisexception/) | Erreur lors de la création de la couche. |

### Voir aussi

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


