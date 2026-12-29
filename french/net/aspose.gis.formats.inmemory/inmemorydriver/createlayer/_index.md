---
title: "InMemoryDriver.CreateLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "InMemoryDriver méthode. Crée une couche et l'ouvre pour ajouter de nouvelles entités."
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.inmemory/inmemorydriver/createlayer/
---
## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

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
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(FeaturesSequence) {#createlayer_5}

Crée une couche à partir d'une séquence de fonctionnalités et l'ouvre pour ajouter de nouvelles fonctionnalités.

```csharp
public VectorLayer CreateLayer(FeaturesSequence featuresSequence)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Séquence de fonctionnalités. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_6}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Système de référence spatiale. |

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer() {#createlayer}

Crée une couche et l'ouvre pour ajouter de nouvelles entités.

```csharp
public VectorLayer CreateLayer()
```

### Valeur de retour

Une instance de [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [InMemoryDriver](../)
* namespace [Aspose.Gis.Formats.InMemory](../../inmemorydriver/)
* assembly [Aspose.GIS](../../../)


