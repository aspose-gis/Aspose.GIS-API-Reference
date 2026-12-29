---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorMapLayer constructor. Maakt een nieuw exemplaar met standaard symbolizer"
type: docs
weight: 10
url: /nl/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Maakt een nieuw exemplaar aan met standaard symbolizer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Features-reeks. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Maakt een nieuw exemplaar aan met standaard symbolizer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Features-reeks. |
| symbolizer | VectorSymbolizer | Symbolizer om te gebruiken voor het renderen van de laag. Als `null`, wordt de standaard symbolizer gebruikt. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Maakt een nieuw exemplaar aan met standaard symbolizer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Features-reeks. |
| symbolizer | VectorSymbolizer | Symbolizer om te gebruiken voor het renderen van de laag. Als `null`, wordt de standaard symbolizer gebruikt. |
| labeling | Labeling | Labeling die wordt gebruikt om kenmerken in de laag te labelen. Als `null`, wordt de standaard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) gebruikt. |
| defaultReferenceSystem | SpatialReferenceSystem | Specificeert een waarde voor een bron ruimtelijke referentie (layer\sequence) als deze ontbreekt. Standaard **null** wordt gebruikt. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Maakt een nieuw exemplaar aan met standaard symbolizer.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| laag | VectorLayer | Vectorlaag. |
| keepOpen | Boolean | `true` om de laag open te laten nadat het [`VectorMapLayer`](../) object is vrijgegeven; anders `false`. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Maakt een nieuwe instantie.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| laag | VectorLayer | Vectorlaag. |
| symbolizer | VectorSymbolizer | Symbolizer om te gebruiken voor het renderen van de laag. Als `null`, wordt de standaard symbolizer gebruikt. |
| keepOpen | Boolean | `true` om de laag open te laten nadat het [`VectorMapLayer`](../) object is vrijgegeven; anders `false`. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Maakt een nieuwe instantie.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| laag | VectorLayer | Vectorlaag. |
| symbolizer | VectorSymbolizer | Symbolizer om te gebruiken voor het renderen van de laag. Als `null`, wordt de standaard symbolizer gebruikt. |
| labeling | Labeling | Labeling die wordt gebruikt om kenmerken in de laag te labelen. Als `null`, wordt de standaard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) gebruikt. |
| keepOpen | Boolean | `true` om de laag open te laten nadat het [`VectorMapLayer`](../) object is vrijgegeven; anders `false`. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Maakt een nieuwe instantie.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| laag | VectorLayer | Vectorlaag. |
| symbolizer | VectorSymbolizer | Symbolizer om te gebruiken voor het renderen van de laag. Als `null`, wordt de standaard symbolizer gebruikt. |
| labeling | Labeling | Labeling die wordt gebruikt om kenmerken in de laag te labelen. Als `null`, wordt de standaard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) gebruikt. |
| defaultReferenceSystem | SpatialReferenceSystem | Specificeert een waarde voor een bron ruimtelijke referentie (layer\sequence) als deze ontbreekt. Standaard **null** wordt gebruikt. |
| keepOpen | Boolean | `true` om de laag open te laten nadat het [`VectorMapLayer`](../) object is vrijgegeven; anders `false`. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


