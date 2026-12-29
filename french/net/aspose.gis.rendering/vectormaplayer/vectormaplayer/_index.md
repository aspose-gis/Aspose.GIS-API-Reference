---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Constructeur VectorMapLayer. Crée une nouvelle instance avec le symbolizer par défaut"
type: docs
weight: 10
url: /fr/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Crée une nouvelle instance avec le symboliseur par défaut.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Séquence de fonctionnalités. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Crée une nouvelle instance avec le symboliseur par défaut.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Séquence de fonctionnalités. |
| symbolizer | VectorSymbolizer | Symbolizer à utiliser pour rendre la couche. Si `null`, le symbolizer par défaut sera utilisé. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Crée une nouvelle instance avec le symboliseur par défaut.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Séquence de fonctionnalités. |
| symbolizer | VectorSymbolizer | Symbolizer à utiliser pour rendre la couche. Si `null`, le symbolizer par défaut sera utilisé. |
| labeling | Labeling | Étiquetage à utiliser pour nommer les entités du calque. Si `null`, le [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) par défaut sera utilisé. |
| defaultReferenceSystem | SpatialReferenceSystem | Spécifie une valeur pour une référence spatiale source (layer\sequence) si elle est manquante. **null** sera utilisé par défaut. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Crée une nouvelle instance avec le symboliseur par défaut.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| couche | VectorLayer | Couche vectorielle. |
| keepOpen | Boolean | `true` pour laisser la couche ouverte après que l'objet [`VectorMapLayer`](../) soit libéré ; sinon, `false`. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Crée une nouvelle instance.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| couche | VectorLayer | Couche vectorielle. |
| symbolizer | VectorSymbolizer | Symbolizer à utiliser pour rendre la couche. Si `null`, le symbolizer par défaut sera utilisé. |
| keepOpen | Boolean | `true` pour laisser la couche ouverte après que l'objet [`VectorMapLayer`](../) soit libéré ; sinon, `false`. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Crée une nouvelle instance.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| couche | VectorLayer | Couche vectorielle. |
| symbolizer | VectorSymbolizer | Symbolizer à utiliser pour rendre la couche. Si `null`, le symbolizer par défaut sera utilisé. |
| labeling | Labeling | Étiquetage à utiliser pour nommer les entités du calque. Si `null`, le [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) par défaut sera utilisé. |
| keepOpen | Boolean | `true` pour laisser la couche ouverte après que l'objet [`VectorMapLayer`](../) soit libéré ; sinon, `false`. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Crée une nouvelle instance.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| couche | VectorLayer | Couche vectorielle. |
| symbolizer | VectorSymbolizer | Symbolizer à utiliser pour rendre la couche. Si `null`, le symbolizer par défaut sera utilisé. |
| labeling | Labeling | Étiquetage à utiliser pour nommer les entités du calque. Si `null`, le [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) par défaut sera utilisé. |
| defaultReferenceSystem | SpatialReferenceSystem | Spécifie une valeur pour une référence spatiale source (layer\sequence) si elle est manquante. **null** sera utilisé par défaut. |
| keepOpen | Boolean | `true` pour laisser la couche ouverte après que l'objet [`VectorMapLayer`](../) soit libéré ; sinon, `false`. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le calque est `null`. |

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


