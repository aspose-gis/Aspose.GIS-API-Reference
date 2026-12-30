---
title: "Map.Add"
second_title: "Aspose.GIS för .NET API-referens"
description: "Map-metod. Skapar ett VectorMapLayer med standardsymboliserare och lägger till det på kartan. Lager renderas i tilläggsordning"
type: docs
weight: 110
url: /sv/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Skapar ett [`VectorMapLayer`](../../vectormaplayer/) med standardsymboliserare och lägger till det på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| layer | VectorLayer | Ett vektorlager att representera med [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` för att lämna vektorlager öppet efter att [`Map`](../)-objektet har frigjorts; `false` för att frigöra lagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Skapar och lägger till ett [`VectorMapLayer`](../../vectormaplayer/) på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| layer | VectorLayer | Ett vektorlager att representera med [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |
| keepOpen | Boolean | `true` för att lämna vektorlager öppet efter att [`Map`](../)-objektet har frigjorts; `false` för att frigöra lagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Skapar och lägger till ett [`VectorMapLayer`](../../vectormaplayer/) på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| layer | VectorLayer | Ett vektorlager att representera med [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |
| labeling | Labeling | Etikettering att använda för att märka funktioner i lagret. Om `null`, används standard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`Map`](../)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Skapar och lägger till ett [`VectorMapLayer`](../../vectormaplayer/) på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| layer | VectorLayer | Ett vektorlager att representera med [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |
| labeling | Labeling | Etikettering att använda för att märka funktioner i lagret. Om `null`, används standard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Anger ett värde för en källrumslig referens (layer\sequence) om den saknas. Standard **null** kommer att användas. |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`Map`](../)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Skapar och lägger till ett [`VectorMapLayer`](../../vectormaplayer/) på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | En funktionssekvens att representera med [`VectorMapLayer`](../../vectormaplayer/). |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Funktionssekvensen är `null`. |

### Se även

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Skapar och lägger till ett [`VectorMapLayer`](../../vectormaplayer/) på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | En funktionssekvens att representera med [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | En symbolizer att använda för rendering. Om `null` används standard‑symbolizer. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Funktionssekvensen är `null`. |

### Se även

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Skapar och lägger till ett [`VectorMapLayer`](../../vectormaplayer/) på kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | En funktionssekvens att representera med [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | En symboliserare att använda för rendering. |
| labeling | Labeling | Etikettering att använda för att märka funktioner i lagret. Om `null`, används [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Funktionssekvensen är `null`. |

### Se även

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Lägger till ett lager i kartan. Lager renderas i tilläggsordning.

```csharp
public void Add(MapLayer mapLayer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| mapLayer | MapLayer | Lagret som ska läggas till. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Skapar ett [`RasterMapLayer`](../../rastermaplayer/) med standardfärgläggare och lägger till det på kartan.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| layer | RasterLayer | Ett vektorlager att representera med [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| färgsättare | RasterColorizer | En färgläggare att använda för rendering. Om `null`, används standardfärgläggare. |
| keepOpen | Boolean | `true` för att lämna rasterlagret öppet efter att [`Map`](../)-objektet har frigjorts; `false` för att frigöra lagret. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


