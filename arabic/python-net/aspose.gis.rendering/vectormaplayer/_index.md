---
title: "فئة VectorMapLayer"
type: docs
weight: 390
url: /ar/python-net/aspose.gis.rendering/vectormaplayer/
---

**Summary:** A layer inside [Map](/psd/python-net/aspose.gis.rendering/map/) that represents a vector layer data.

**Module:** [aspose.gis.rendering](/psd/python-net/aspose.gis.rendering/)

**Full Name:** aspose.gis.rendering.VectorMapLayer

**Inheritance:** MapLayer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [VectorMapLayer(features_sequence)](#VectorMapLayer_features_sequence_1) | ينشئ نسخة جديدة مع symbolizer الافتراضي. |
| [VectorMapLayer(features_sequence, symbolizer)](#VectorMapLayer_features_sequence_symbolizer_2) | ينشئ نسخة جديدة مع symbolizer الافتراضي. |
| [VectorMapLayer(features_sequence, symbolizer, labeling, default_reference_system)](#VectorMapLayer_features_sequence_symbolizer_labeling_default_reference_system_3) | ينشئ نسخة جديدة مع symbolizer الافتراضي. |
| [VectorMapLayer(layer, keep_open)](#VectorMapLayer_layer_keep_open_4) | ينشئ نسخة جديدة مع symbolizer الافتراضي. |
| [VectorMapLayer(layer, symbolizer, keep_open)](#VectorMapLayer_layer_symbolizer_keep_open_5) | إنشاء نسخة جديدة. |
| [VectorMapLayer(layer, symbolizer, labeling, default_reference_system, keep_open)](#VectorMapLayer_layer_symbolizer_labeling_default_reference_system_keep_open_6) | إنشاء نسخة جديدة. |
| [VectorMapLayer(layer, symbolizer, labeling, keep_open)](#VectorMapLayer_layer_symbolizer_labeling_keep_open_7) | إنشاء نسخة جديدة. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | r | تسلسل العناصر الممثل بواسطة هذا <c>VectorMapLayer</c>. |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | r/w | يحدد خيارات الالتواء لطبقة الخريطة. |
| opacity | double | r/w | شفافية الطبقة. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | r/w | Symbolizer للاستخدام في عرض عناصر الطبقة. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [import_sld(path, options)](#import_sld_path_options_1) | يستورد النمط من ملف Styled Layer Descriptor الموجود في المسار المحدد. |
| [import_sld(path, options)](#import_sld_path_options_2) | يستورد النمط من ملف Styled Layer Descriptor الموجود في المسار المحدد. |
| [import_sld_from_string(sld, options)](#import_sld_from_string_sld_options_3) | يستورد النمط من سلسلة Styled Layer Descriptor المحددة. |


### Constructor: VectorMapLayer(features_sequence) {#VectorMapLayer_features_sequence_1}


```
 VectorMapLayer(features_sequence) 
```

ينشئ نسخة جديدة مع symbolizer الافتراضي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل الميزات. |

### Constructor: VectorMapLayer(features_sequence, symbolizer) {#VectorMapLayer_features_sequence_symbolizer_2}


```
 VectorMapLayer(features_sequence, symbolizer) 
```

ينشئ نسخة جديدة مع symbolizer الافتراضي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل الميزات. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Symbolizer للاستخدام في عرض الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام symbolizer الافتراضي. |

### Constructor: VectorMapLayer(features_sequence, symbolizer, labeling, default_reference_system) {#VectorMapLayer_features_sequence_symbolizer_labeling_default_reference_system_3}


```
 VectorMapLayer(features_sequence, symbolizer, labeling, default_reference_system) 
```

ينشئ نسخة جديدة مع symbolizer الافتراضي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل الميزات. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Symbolizer للاستخدام في عرض الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام symbolizer الافتراضي. |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | التصنيف لاستخدامه لتسمية العناصر في الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| default_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | يحدد قيمة للمرجع المكاني المصدر (layer\\sequence) إذا كان مفقودًا. سيتم استخدام null الافتراضي. |

### Constructor: VectorMapLayer(layer, keep_open) {#VectorMapLayer_layer_keep_open_4}


```
 VectorMapLayer(layer, keep_open) 
```

ينشئ نسخة جديدة مع symbolizer الافتراضي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة متجهة. |
| keep_open | bool | <see langword="true" /> لترك الطبقة مفتوحة بعد التخلص من كائن [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/); وإلا، <see langword="false" />. |

### Constructor: VectorMapLayer(layer, symbolizer, keep_open) {#VectorMapLayer_layer_symbolizer_keep_open_5}


```
 VectorMapLayer(layer, symbolizer, keep_open) 
```

إنشاء نسخة جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة متجهة. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Symbolizer للاستخدام في عرض الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام symbolizer الافتراضي. |
| keep_open | bool | <see langword="true" /> لترك الطبقة مفتوحة بعد التخلص من كائن [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/); وإلا، <see langword="false" />. |

### Constructor: VectorMapLayer(layer, symbolizer, labeling, default_reference_system, keep_open) {#VectorMapLayer_layer_symbolizer_labeling_default_reference_system_keep_open_6}


```
 VectorMapLayer(layer, symbolizer, labeling, default_reference_system, keep_open) 
```

إنشاء نسخة جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة متجهة. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Symbolizer للاستخدام في عرض الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام symbolizer الافتراضي. |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | التصنيف لاستخدامه لتسمية العناصر في الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| default_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | يحدد قيمة للمرجع المكاني المصدر (layer\\sequence) إذا كان مفقودًا. سيتم استخدام null الافتراضي. |
| keep_open | bool | <see langword="true" /> لترك الطبقة مفتوحة بعد التخلص من كائن [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/); وإلا، <see langword="false" />. |

### Constructor: VectorMapLayer(layer, symbolizer, labeling, keep_open) {#VectorMapLayer_layer_symbolizer_labeling_keep_open_7}


```
 VectorMapLayer(layer, symbolizer, labeling, keep_open) 
```

إنشاء نسخة جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة متجهة. |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer/) | Symbolizer للاستخدام في عرض الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام symbolizer الافتراضي. |
| labeling | [Labeling](/psd/python-net/aspose.gis.rendering.labelings/labeling/) | التصنيف لاستخدامه لتسمية العناصر في الطبقة. إذا كان <see langword=\"null\" />, سيتم استخدام [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) الافتراضي. |
| keep_open | bool | <see langword="true" /> لترك الطبقة مفتوحة بعد التخلص من كائن [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/); وإلا، <see langword="false" />. |

### Method: import_sld(path, options) {#import_sld_path_options_1}


```
 import_sld(path, options) 
```

يستورد النمط من ملف Styled Layer Descriptor الموجود في المسار المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى ملف Styled Layer Descriptor. |
| options | [SldImportOptions](/psd/python-net/aspose.gis.rendering.sld/sldimportoptions/) | خيارات الاستيراد. |

### Method: import_sld(path, options) {#import_sld_path_options_2}


```
 import_sld(path, options) 
```

يستورد النمط من ملف Styled Layer Descriptor الموجود في المسار المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى ملف Styled Layer Descriptor. |
| options | [SldImportOptions](/psd/python-net/aspose.gis.rendering.sld/sldimportoptions/) | خيارات الاستيراد. |

### Method: import_sld_from_string(sld, options) {#import_sld_from_string_sld_options_3}


```
 import_sld_from_string(sld, options) 
```

يستورد النمط من سلسلة Styled Layer Descriptor المحددة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| sld | string | Styled Layer Descriptor. |
| options | [SldImportOptions](/psd/python-net/aspose.gis.rendering.sld/sldimportoptions/) | خيارات الاستيراد. |

