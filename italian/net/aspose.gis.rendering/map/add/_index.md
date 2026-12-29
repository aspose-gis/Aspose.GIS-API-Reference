---
title: "Map.Add"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Map. Crea un VectorMapLayer con symbolizer predefinito e lo aggiunge alla mappa. I layer vengono renderizzati nell'ordine di aggiunta"
type: docs
weight: 110
url: /it/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Crea un [`VectorMapLayer`](../../vectormaplayer/) con symbolizer predefinito e lo aggiunge alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| layer | VectorLayer | Un layer vettoriale da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` per lasciare il layer vettoriale aperto dopo che l'oggetto [`Map`](../) è stato eliminato; `false` per eliminare il layer. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Crea e aggiunge un [`VectorMapLayer`](../../vectormaplayer/) alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| layer | VectorLayer | Un layer vettoriale da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |
| keepOpen | Boolean | `true` per lasciare il layer vettoriale aperto dopo che l'oggetto [`Map`](../) è stato eliminato; `false` per eliminare il layer. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Crea e aggiunge un [`VectorMapLayer`](../../vectormaplayer/) alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| layer | VectorLayer | Un layer vettoriale da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |
| labeling | Labeling | Etichettatura da utilizzare per etichettare le feature nel layer. Se `null`, verrà utilizzato il [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predefinito. |
| keepOpen | Boolean | `true` per lasciare il layer aperto dopo che l'oggetto [`Map`](../) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Crea e aggiunge un [`VectorMapLayer`](../../vectormaplayer/) alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| layer | VectorLayer | Un layer vettoriale da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |
| labeling | Labeling | Etichettatura da utilizzare per etichettare le feature nel layer. Se `null`, verrà utilizzato il [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predefinito. |
| defaultReferenceSystem | SpatialReferenceSystem | Specifica un valore per un riferimento spaziale di origine (layer\sequence) se mancante. Verrà utilizzato **null** predefinito. |
| keepOpen | Boolean | `true` per lasciare il layer aperto dopo che l'oggetto [`Map`](../) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Crea e aggiunge un [`VectorMapLayer`](../../vectormaplayer/) alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Una sequenza di feature da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | La sequenza di feature è `null`. |

### Vedi anche

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Crea e aggiunge un [`VectorMapLayer`](../../vectormaplayer/) alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Una sequenza di feature da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. Se `null`, viene utilizzato il symbolizer predefinito. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | La sequenza di feature è `null`. |

### Vedi anche

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Crea e aggiunge un [`VectorMapLayer`](../../vectormaplayer/) alla mappa. I layer vengono renderizzati nell'ordine di aggiunta.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Una sequenza di feature da rappresentare con [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer da utilizzare per il rendering. |
| labeling | Labeling | Etichettatura da utilizzare per etichettare le feature nel layer. Se `null`, verrà utilizzato [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | La sequenza di feature è `null`. |

### Vedi anche

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Aggiunge un layer alla mappa. I layer vengono renderizzati in ordine di aggiunta.

```csharp
public void Add(MapLayer mapLayer)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| mapLayer | MapLayer | Il layer da aggiungere. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Crea un [`RasterMapLayer`](../../rastermaplayer/) con colorizer predefinito e lo aggiunge alla mappa.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| layer | RasterLayer | Un layer vettoriale da rappresentare con [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| colorizer | RasterColorizer | Un colorizer da utilizzare per il rendering. Se `null`, viene utilizzato il colorizer predefinito. |
| keepOpen | Boolean | `true` per lasciare il raster layer aperto dopo che l'oggetto [`Map`](../) è stato eliminato; `false` per eliminare il layer. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


