---
title: "EsriJsonDriver.CreateLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode EsriJsonDriver. Crée une couche et l'ouvre pour ajouter de nouvelles entités"
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.esrijson/esrijsondriver/createlayer/
---
## CreateLayer(string, EsriJsonOptions) {#createlayer_9}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(string path, EsriJsonOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | EsriJsonOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [EsriJsonOptions](../../esrijsonoptions/)
* class [EsriJsonDriver](../)
* namespace [Aspose.Gis.Formats.EsriJson](../../esrijsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, EsriJsonOptions) {#createlayer_3}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(AbstractPath path, EsriJsonOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | EsriJsonOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriJsonOptions](../../esrijsonoptions/)
* class [EsriJsonDriver](../)
* namespace [Aspose.Gis.Formats.EsriJson](../../esrijsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | DriverOptions | Options spécifiques au pilote. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [EsriJsonDriver](../)
* namespace [Aspose.Gis.Formats.EsriJson](../../esrijsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, EsriJsonOptions, SpatialReferenceSystem) {#createlayer_4}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(AbstractPath path, EsriJsonOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | EsriJsonOptions | Options spécifiques au pilote. |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |
| NotSupportedException | Le système de référence spatiale n'est pas pris en charge par le pilote. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriJsonOptions](../../esrijsonoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [EsriJsonDriver](../)
* namespace [Aspose.Gis.Formats.EsriJson](../../esrijsondriver/)
* assembly [Aspose.GIS](../../../)


