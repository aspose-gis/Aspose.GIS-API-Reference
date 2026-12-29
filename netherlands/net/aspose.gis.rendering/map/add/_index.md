---
title: "Map.Add"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Map-methode. Maakt een VectorMapLayer met standaard symbolizer en voegt deze toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen"
type: docs
weight: 110
url: /nl/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Maakt een [`VectorMapLayer`](../../vectormaplayer/) met standaard symbolizer en voegt deze toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| layer | VectorLayer | Een vectorlaag die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` om de vectorlaag open te laten nadat het [`Map`](../) object is vrijgegeven; `false` om de laag vrij te geven. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Maakt en voegt een [`VectorMapLayer`](../../vectormaplayer/) toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| layer | VectorLayer | Een vectorlaag die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |
| keepOpen | Boolean | `true` om de vectorlaag open te laten nadat het [`Map`](../) object is vrijgegeven; `false` om de laag vrij te geven. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Maakt en voegt een [`VectorMapLayer`](../../vectormaplayer/) toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| layer | VectorLayer | Een vectorlaag die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |
| labeling | Labeling | Labeling die wordt gebruikt om kenmerken in de laag te labelen. Als `null`, wordt de standaard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) gebruikt. |
| keepOpen | Boolean | `true` om de laag open te laten nadat het [`Map`](../) object is vrijgegeven; anders `false`. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Maakt en voegt een [`VectorMapLayer`](../../vectormaplayer/) toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| layer | VectorLayer | Een vectorlaag die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |
| labeling | Labeling | Labeling die wordt gebruikt om kenmerken in de laag te labelen. Als `null`, wordt de standaard [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) gebruikt. |
| defaultReferenceSystem | SpatialReferenceSystem | Specificeert een waarde voor een bron ruimtelijke referentie (layer\sequence) als deze ontbreekt. Standaard **null** wordt gebruikt. |
| keepOpen | Boolean | `true` om de laag open te laten nadat het [`Map`](../) object is vrijgegeven; anders `false`. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Maakt en voegt een [`VectorMapLayer`](../../vectormaplayer/) toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Een kenmerkenreeks die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Kenmerkenreeks is `null`. |

### Zie ook

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Maakt en voegt een [`VectorMapLayer`](../../vectormaplayer/) toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Een kenmerkenreeks die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Een symbolizer om te gebruiken voor het renderen. Als `null`, wordt de standaard symbolizer gebruikt. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Kenmerkenreeks is `null`. |

### Zie ook

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Maakt en voegt een [`VectorMapLayer`](../../vectormaplayer/) toe aan de kaart. Lagen worden gerenderd in de volgorde van toevoegen.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Een kenmerkenreeks die wordt weergegeven door [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Een symbolizer die wordt gebruikt voor weergave. |
| labeling | Labeling | Labeling die wordt gebruikt om kenmerken in de laag te labelen. Als `null`, wordt [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) gebruikt. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Kenmerkenreeks is `null`. |

### Zie ook

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Voegt een laag toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde.

```csharp
public void Add(MapLayer mapLayer)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| mapLayer | MapLayer | De laag die moet worden toegevoegd. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Maakt een [`RasterMapLayer`](../../rastermaplayer/) met standaard colorizer en voegt deze toe aan de kaart.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| layer | RasterLayer | Een vectorlaag die wordt weergegeven door [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| colorizer | RasterColorizer | Een colorizer die wordt gebruikt voor weergave. Als `null`, wordt de standaard colorizer gebruikt. |
| keepOpen | Boolean | `true` om de rasterlaag open te laten nadat het [`Map`](../) object is vrijgegeven; `false` om de laag vrij te geven. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Laag is `null`. |

### Zie ook

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


