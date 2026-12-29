---
title: "Map.Add"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Map. تُنشئ VectorMapLayer مع symbolizer الافتراضي وتضيفه إلى الخريطة. تُرسم الطبقات بترتيب الإضافة"
type: docs
weight: 110
url: /ar/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

ينشئ [`VectorMapLayer`](../../vectormaplayer/) مع symbolizer الافتراضي ويضيفه إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة لتمثيلها بواسطة [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` لترك الطبقة المتجهة مفتوحة بعد التخلص من كائن [`Map`](../); `false` لتدمير الطبقة. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

ينشئ ويضيف [`VectorMapLayer`](../../vectormaplayer/) إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة لتمثيلها بواسطة [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | رمّاز للاستخدام في العرض. إذا كان `null`، يتم استخدام الرّمّاز الافتراضي. |
| keepOpen | Boolean | `true` لترك الطبقة المتجهة مفتوحة بعد التخلص من كائن [`Map`](../); `false` لتدمير الطبقة. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

ينشئ ويضيف [`VectorMapLayer`](../../vectormaplayer/) إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة لتمثيلها بواسطة [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | رمّاز للاستخدام في العرض. إذا كان `null`، يتم استخدام الرّمّاز الافتراضي. |
| labeling | Labeling | التصنيف (Labeling) المستخدم لتسمية المميزات في الطبقة. إذا كان `null`، سيُستخدم [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`Map`](../); وإلا `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

ينشئ ويضيف [`VectorMapLayer`](../../vectormaplayer/) إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | VectorLayer | طبقة متجهة لتمثيلها بواسطة [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | رمّاز للاستخدام في العرض. إذا كان `null`، يتم استخدام الرّمّاز الافتراضي. |
| labeling | Labeling | التصنيف (Labeling) المستخدم لتسمية المميزات في الطبقة. إذا كان `null`، سيُستخدم [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| defaultReferenceSystem | SpatialReferenceSystem | يحدد قيمة للمرجع المكاني المصدر (layer\\sequence) إذا كان مفقودًا. القيمة الافتراضية **null** ستُستخدم. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`Map`](../); وإلا `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

ينشئ ويضيف [`VectorMapLayer`](../../vectormaplayer/) إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | تسلسل مميزات لتمثيله بواسطة [`VectorMapLayer`](../../vectormaplayer/). |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | تسلسل المميزات هو `null`. |

### انظر أيضًا

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

ينشئ ويضيف [`VectorMapLayer`](../../vectormaplayer/) إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | تسلسل مميزات لتمثيله بواسطة [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | رمّاز للاستخدام في العرض. إذا كان `null`، يتم استخدام الرّمّاز الافتراضي. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | تسلسل المميزات هو `null`. |

### انظر أيضًا

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

ينشئ ويضيف [`VectorMapLayer`](../../vectormaplayer/) إلى الخريطة. تُرسم الطبقات بترتيب الإضافة.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | تسلسل مميزات لتمثيله بواسطة [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | symbolizer للاستخدام في التصيير. |
| labeling | Labeling | التصنيف (Labeling) المستخدم لتسمية المميزات في الطبقة. إذا كان `null`، سيُستخدم [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | تسلسل المميزات هو `null`. |

### انظر أيضًا

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

يضيف طبقة إلى الخريطة. تُعرض الطبقات بترتيب الإضافة.

```csharp
public void Add(MapLayer mapLayer)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| mapLayer | MapLayer | الطبقة التي ستُضاف. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |

### انظر أيضًا

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

ينشئ [`RasterMapLayer`](../../rastermaplayer/) مع colorizer الافتراضي ويضيفه إلى الخريطة.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | RasterLayer | طبقة متجهة لتمثيلها بواسطة [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| مُلوّن | RasterColorizer | مُلوّن لاستخدامه في التصيير. إذا كان `null`، يُستخدم المُلوّن الافتراضي. |
| keepOpen | Boolean | `true` لترك طبقة الراستر مفتوحة بعد التخلص من كائن [`Map`](../)؛ `false` لتدمير الطبقة. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


