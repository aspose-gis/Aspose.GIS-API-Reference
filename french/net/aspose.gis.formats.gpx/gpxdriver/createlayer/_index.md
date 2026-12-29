---
title: "GpxDriver.CreateLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode GpxDriver. Crée une couche et l'ouvre pour ajouter de nouvelles entités"
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.gpx/gpxdriver/createlayer/
---
## CreateLayer(string, GpxOptions) {#createlayer_9}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(string path, GpxOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | String | Chemin vers le fichier. |
| options | GpxOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GpxOptions](../../gpxoptions/)
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GpxOptions) {#createlayer_3}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GpxOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | GpxOptions | Options spécifiques au pilote. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | La couche existe déjà. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GpxOptions](../../gpxoptions/)
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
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
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GpxOptions, SpatialReferenceSystem) {#createlayer_4}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GpxOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| chemin | AbstractPath | Chemin vers le fichier. |
| options | GpxOptions | Options spécifiques au pilote. |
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
* class [GpxOptions](../../gpxoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GpxDriver](../)
* namespace [Aspose.Gis.Formats.Gpx](../../gpxdriver/)
* assembly [Aspose.GIS](../../../)


