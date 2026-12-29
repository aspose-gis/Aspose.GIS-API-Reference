---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Costruttore di VectorMapLayer. Crea una nuova istanza con lo symbolizer predefinito"
type: docs
weight: 10
url: /it/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Crea una nuova istanza con simbolizzatore predefinito.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Sequenza di funzionalità. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Crea una nuova istanza con simbolizzatore predefinito.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Sequenza di funzionalità. |
| symbolizer | VectorSymbolizer | Symbolizer da utilizzare per renderizzare il layer. Se `null`, verrà utilizzato lo symbolizer predefinito. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Crea una nuova istanza con simbolizzatore predefinito.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Sequenza di funzionalità. |
| symbolizer | VectorSymbolizer | Symbolizer da utilizzare per renderizzare il layer. Se `null`, verrà utilizzato lo symbolizer predefinito. |
| labeling | Labeling | Etichettatura da utilizzare per etichettare le feature nel layer. Se `null`, verrà utilizzato il [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predefinito. |
| defaultReferenceSystem | SpatialReferenceSystem | Specifica un valore per un riferimento spaziale di origine (layer\sequence) se mancante. Verrà utilizzato **null** predefinito. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Crea una nuova istanza con simbolizzatore predefinito.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | VectorLayer | Layer vettoriale. |
| keepOpen | Boolean | `true` per lasciare il layer aperto dopo che l'oggetto [`VectorMapLayer`](../) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Crea una nuova istanza.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | VectorLayer | Layer vettoriale. |
| symbolizer | VectorSymbolizer | Symbolizer da utilizzare per renderizzare il layer. Se `null`, verrà utilizzato lo symbolizer predefinito. |
| keepOpen | Boolean | `true` per lasciare il layer aperto dopo che l'oggetto [`VectorMapLayer`](../) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Crea una nuova istanza.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | VectorLayer | Layer vettoriale. |
| symbolizer | VectorSymbolizer | Symbolizer da utilizzare per renderizzare il layer. Se `null`, verrà utilizzato lo symbolizer predefinito. |
| labeling | Labeling | Etichettatura da utilizzare per etichettare le feature nel layer. Se `null`, verrà utilizzato il [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predefinito. |
| keepOpen | Boolean | `true` per lasciare il layer aperto dopo che l'oggetto [`VectorMapLayer`](../) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Crea una nuova istanza.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | VectorLayer | Layer vettoriale. |
| symbolizer | VectorSymbolizer | Symbolizer da utilizzare per renderizzare il layer. Se `null`, verrà utilizzato lo symbolizer predefinito. |
| labeling | Labeling | Etichettatura da utilizzare per etichettare le feature nel layer. Se `null`, verrà utilizzato il [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) predefinito. |
| defaultReferenceSystem | SpatialReferenceSystem | Specifica un valore per un riferimento spaziale di origine (layer\sequence) se mancante. Verrà utilizzato **null** predefinito. |
| keepOpen | Boolean | `true` per lasciare il layer aperto dopo che l'oggetto [`VectorMapLayer`](../) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


