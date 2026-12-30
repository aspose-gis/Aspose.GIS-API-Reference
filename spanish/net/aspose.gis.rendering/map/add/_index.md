---
title: "Map.Add"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Map. Crea un VectorMapLayer con simbolizador predeterminado y lo agrega al mapa. Las capas se renderizan en orden de adición."
type: docs
weight: 110
url: /es/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Crea un [`VectorMapLayer`](../../vectormaplayer/) con simbolizador predeterminado y lo agrega al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| layer | VectorLayer | Una capa vectorial para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` para dejar la capa vectorial abierta después de que el objeto [`Map`](../) sea eliminado; `false` para eliminar la capa. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Crea y agrega un [`VectorMapLayer`](../../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| layer | VectorLayer | Una capa vectorial para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa vectorial abierta después de que el objeto [`Map`](../) sea eliminado; `false` para eliminar la capa. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Crea y agrega un [`VectorMapLayer`](../../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| layer | VectorLayer | Una capa vectorial para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |
| labeling | Labeling | Etiquetado a usar para etiquetar características en la capa. Si `null`, se usará el [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`Map`](../) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Crea y agrega un [`VectorMapLayer`](../../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| layer | VectorLayer | Una capa vectorial para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |
| labeling | Labeling | Etiquetado a usar para etiquetar características en la capa. Si `null`, se usará el [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predeterminado. |
| defaultReferenceSystem | SpatialReferenceSystem | Especifica un valor para una referencia espacial de origen (capa\secuencia) si falta. Se usará **null** predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`Map`](../) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Crea y agrega un [`VectorMapLayer`](../../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Una secuencia de características para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La secuencia de características es `null`. |

### Ver también

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Crea y agrega un [`VectorMapLayer`](../../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Una secuencia de características para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La secuencia de características es `null`. |

### Ver también

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Crea y agrega un [`VectorMapLayer`](../../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Una secuencia de características para representar mediante [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Un simbolizador a usar para renderizar. |
| labeling | Labeling | Etiquetado a usar para etiquetar características en la capa. Si `null`, se usará [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La secuencia de características es `null`. |

### Ver también

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Agrega una capa al mapa. Las capas se renderizan en orden de adición.

```csharp
public void Add(MapLayer mapLayer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| mapLayer | MapLayer | La capa a agregar. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Crea un [`RasterMapLayer`](../../rastermaplayer/) con colorizador predeterminado y lo agrega al mapa.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| layer | RasterLayer | Una capa vectorial para representar mediante [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| colorizer | RasterColorizer | Un colorizador a usar para renderizar. Si `null`, se usa el colorizador predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa raster abierta después de que el objeto [`Map`](../) sea eliminado; `false` para eliminar la capa. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


