---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorMapLayer yapıcı. Varsayılan symbolizer ile yeni bir örnek oluşturur"
type: docs
weight: 10
url: /tr/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Varsayılan sembolleyici ile yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Özellikler dizisi. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Varsayılan sembolleyici ile yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Özellikler dizisi. |
| symbolizer | VectorSymbolizer | Katmanı renderlamak için kullanılacak Symbolizer. `null` ise, varsayılan symbolizer kullanılacaktır. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Varsayılan sembolleyici ile yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Özellikler dizisi. |
| symbolizer | VectorSymbolizer | Katmanı renderlamak için kullanılacak Symbolizer. `null` ise, varsayılan symbolizer kullanılacaktır. |
| labeling | Labeling | Katmandaki öznitelikleri etiketlemek için kullanılacak etiketleme. `null` ise, varsayılan [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) kullanılacaktır. |
| defaultReferenceSystem | SpatialReferenceSystem | Eksikse kaynak uzamsal referans (layer\sequence) için bir değer belirtir. Varsayılan olarak **null** kullanılacaktır. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Varsayılan sembolleyici ile yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| katman | VectorLayer | Vektör katmanı. |
| keepOpen | Boolean | `true` katman, [`VectorMapLayer`](../) nesnesi yok edildikten sonra açık bırakılır; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| katman | VectorLayer | Vektör katmanı. |
| symbolizer | VectorSymbolizer | Katmanı renderlamak için kullanılacak Symbolizer. `null` ise, varsayılan symbolizer kullanılacaktır. |
| keepOpen | Boolean | `true` katman, [`VectorMapLayer`](../) nesnesi yok edildikten sonra açık bırakılır; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| katman | VectorLayer | Vektör katmanı. |
| symbolizer | VectorSymbolizer | Katmanı renderlamak için kullanılacak Symbolizer. `null` ise, varsayılan symbolizer kullanılacaktır. |
| labeling | Labeling | Katmandaki öznitelikleri etiketlemek için kullanılacak etiketleme. `null` ise, varsayılan [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) kullanılacaktır. |
| keepOpen | Boolean | `true` katman, [`VectorMapLayer`](../) nesnesi yok edildikten sonra açık bırakılır; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Yeni bir örnek oluşturur.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| katman | VectorLayer | Vektör katmanı. |
| symbolizer | VectorSymbolizer | Katmanı renderlamak için kullanılacak Symbolizer. `null` ise, varsayılan symbolizer kullanılacaktır. |
| labeling | Labeling | Katmandaki öznitelikleri etiketlemek için kullanılacak etiketleme. `null` ise, varsayılan [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) kullanılacaktır. |
| defaultReferenceSystem | SpatialReferenceSystem | Eksikse kaynak uzamsal referans (layer\sequence) için bir değer belirtir. Varsayılan olarak **null** kullanılacaktır. |
| keepOpen | Boolean | `true` katman, [`VectorMapLayer`](../) nesnesi yok edildikten sonra açık bırakılır; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


