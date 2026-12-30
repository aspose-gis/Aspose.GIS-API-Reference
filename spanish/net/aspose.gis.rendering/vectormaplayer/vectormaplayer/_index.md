---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Constructor VectorMapLayer. Crea una nueva instancia con el symbolizer predeterminado"
type: docs
weight: 10
url: /es/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Crea una nueva instancia con simbolizador predeterminado.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Secuencia de características. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Crea una nueva instancia con simbolizador predeterminado.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Secuencia de características. |
| symbolizer | VectorSymbolizer | Symbolizer a usar para representar la capa. Si `null`, se usará el symbolizer predeterminado. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Crea una nueva instancia con simbolizador predeterminado.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Secuencia de características. |
| symbolizer | VectorSymbolizer | Symbolizer a usar para representar la capa. Si `null`, se usará el symbolizer predeterminado. |
| labeling | Labeling | Etiquetado a usar para etiquetar características en la capa. Si `null`, se usará el [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predeterminado. |
| defaultReferenceSystem | SpatialReferenceSystem | Especifica un valor para una referencia espacial de origen (capa\secuencia) si falta. Se usará **null** predeterminado. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |

### Ver también

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Crea una nueva instancia con simbolizador predeterminado.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | VectorLayer | Capa vectorial. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`VectorMapLayer`](../) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Crea una nueva instancia.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | VectorLayer | Capa vectorial. |
| symbolizer | VectorSymbolizer | Symbolizer a usar para representar la capa. Si `null`, se usará el symbolizer predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`VectorMapLayer`](../) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Crea una nueva instancia.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | VectorLayer | Capa vectorial. |
| symbolizer | VectorSymbolizer | Symbolizer a usar para representar la capa. Si `null`, se usará el symbolizer predeterminado. |
| labeling | Labeling | Etiquetado a usar para etiquetar características en la capa. Si `null`, se usará el [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`VectorMapLayer`](../) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Crea una nueva instancia.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | VectorLayer | Capa vectorial. |
| symbolizer | VectorSymbolizer | Symbolizer a usar para representar la capa. Si `null`, se usará el symbolizer predeterminado. |
| labeling | Labeling | Etiquetado a usar para etiquetar características en la capa. Si `null`, se usará el [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predeterminado. |
| defaultReferenceSystem | SpatialReferenceSystem | Especifica un valor para una referencia espacial de origen (capa\secuencia) si falta. Se usará **null** predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`VectorMapLayer`](../) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


