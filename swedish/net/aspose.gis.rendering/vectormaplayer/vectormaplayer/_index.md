---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorMapLayer konstruktor. Skapar en ny instans med standard-symbolizer"
type: docs
weight: 10
url: /sv/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Skapar en ny instans med standard‑symbolisator.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Funktionsekvens. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Skapar en ny instans med standard‑symbolisator.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Funktionsekvens. |
| symbolizer | VectorSymbolizer | Symbolizer att använda för att rendera lagret. Om `null` kommer standard-symbolizer att användas. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Skapar en ny instans med standard‑symbolisator.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Funktionsekvens. |
| symbolizer | VectorSymbolizer | Symbolizer att använda för att rendera lagret. Om `null` kommer standard-symbolizer att användas. |
| labeling | Labeling | Etikettering att använda för att märka funktioner i lagret. Om `null`, används standard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Anger ett värde för en källrumslig referens (layer\sequence) om den saknas. Standard **null** kommer att användas. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Skapar en ny instans med standard‑symbolisator.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | VectorLayer | Vektorlager. |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`VectorMapLayer`](../)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Skapar ny instans.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | VectorLayer | Vektorlager. |
| symbolizer | VectorSymbolizer | Symbolizer att använda för att rendera lagret. Om `null` kommer standard-symbolizer att användas. |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`VectorMapLayer`](../)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Skapar ny instans.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | VectorLayer | Vektorlager. |
| symbolizer | VectorSymbolizer | Symbolizer att använda för att rendera lagret. Om `null` kommer standard-symbolizer att användas. |
| labeling | Labeling | Etikettering att använda för att märka funktioner i lagret. Om `null`, används standard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`VectorMapLayer`](../)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Skapar ny instans.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | VectorLayer | Vektorlager. |
| symbolizer | VectorSymbolizer | Symbolizer att använda för att rendera lagret. Om `null` kommer standard-symbolizer att användas. |
| labeling | Labeling | Etikettering att använda för att märka funktioner i lagret. Om `null`, används standard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Anger ett värde för en källrumslig referens (layer\sequence) om den saknas. Standard **null** kommer att användas. |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`VectorMapLayer`](../)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


