---
title: "TopoJsonDriver.CreateLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode TopoJsonDriver. Crée une couche et l'ouvre pour ajouter de nouvelles entités"
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.topojson/topojsondriver/createlayer/
---
## CreateLayer(string, TopoJsonOptions) {#createlayer_9}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(string path, TopoJsonOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | TopoJsonOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [TopoJsonOptions](../../topojsonoptions/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, TopoJsonOptions) {#createlayer_3}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(AbstractPath path, TopoJsonOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | TopoJsonOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [TopoJsonOptions](../../topojsonoptions/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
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
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, TopoJsonOptions, SpatialReferenceSystem) {#createlayer_4}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(AbstractPath path, TopoJsonOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | TopoJsonOptions | Options spécifiques au pilote. |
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
* class [TopoJsonOptions](../../topojsonoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


