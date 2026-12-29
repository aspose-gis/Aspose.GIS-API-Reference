---
title: "VectorMapLayer.VectorMapLayer"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "منشئ VectorMapLayer. ينشئ نسخة جديدة مع Symbolizer افتراضي"
type: docs
weight: 10
url: /ar/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

ينشئ نسخة جديدة مع المُرمّز الافتراضي.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | تسلسل الميزات. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |

### انظر أيضًا

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

ينشئ نسخة جديدة مع المُرمّز الافتراضي.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | تسلسل الميزات. |
| symbolizer | VectorSymbolizer | Symbolizer لاستخدامه في عرض الطبقة. إذا كان `null`، سيتم استخدام Symbolizer الافتراضي. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |

### انظر أيضًا

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

ينشئ نسخة جديدة مع المُرمّز الافتراضي.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | تسلسل الميزات. |
| symbolizer | VectorSymbolizer | Symbolizer لاستخدامه في عرض الطبقة. إذا كان `null`، سيتم استخدام Symbolizer الافتراضي. |
| labeling | Labeling | التصنيف (Labeling) المستخدم لتسمية المميزات في الطبقة. إذا كان `null`، سيُستخدم [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| defaultReferenceSystem | SpatialReferenceSystem | يحدد قيمة للمرجع المكاني المصدر (layer\\sequence) إذا كان مفقودًا. القيمة الافتراضية **null** ستُستخدم. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |

### انظر أيضًا

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

ينشئ نسخة جديدة مع المُرمّز الافتراضي.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`VectorMapLayer`](../)؛ وإلا `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

ينشئ نسخة جديدة.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة. |
| symbolizer | VectorSymbolizer | Symbolizer لاستخدامه في عرض الطبقة. إذا كان `null`، سيتم استخدام Symbolizer الافتراضي. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`VectorMapLayer`](../)؛ وإلا `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

ينشئ نسخة جديدة.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة. |
| symbolizer | VectorSymbolizer | Symbolizer لاستخدامه في عرض الطبقة. إذا كان `null`، سيتم استخدام Symbolizer الافتراضي. |
| labeling | Labeling | التصنيف (Labeling) المستخدم لتسمية المميزات في الطبقة. إذا كان `null`، سيُستخدم [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`VectorMapLayer`](../)؛ وإلا `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

ينشئ نسخة جديدة.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة. |
| symbolizer | VectorSymbolizer | Symbolizer لاستخدامه في عرض الطبقة. إذا كان `null`، سيتم استخدام Symbolizer الافتراضي. |
| labeling | Labeling | التصنيف (Labeling) المستخدم لتسمية المميزات في الطبقة. إذا كان `null`، سيُستخدم [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| defaultReferenceSystem | SpatialReferenceSystem | يحدد قيمة للمرجع المكاني المصدر (layer\\sequence) إذا كان مفقودًا. القيمة الافتراضية **null** ستُستخدم. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`VectorMapLayer`](../)؛ وإلا `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


