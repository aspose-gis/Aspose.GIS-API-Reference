---
title: "Feature فئة"
type: docs
weight: 830
url: /ar/python-net/aspose.gis/feature/
---

**Summary:** A geographic feature composed of a geometry and user-defined attributes.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.Feature

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | r/w | يحصل أو يعيّن هندسة العنصر.<br/>            لا يمكن أن تكون <see langword=\"null\" />، استخدم [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/) للإشارة إلى هندسة مفقودة. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [copy_values(input_feature)](#copy_values_input_feature_1) | ينسخ قيم السمات من عنصر آخر. |
| [get_value(attribute_name)](#get_value_attribute_name_2) | يحصل على قيمة السمة. |
| [get_value_or_default(attribute_name, default_value)](#get_value_or_default_attribute_name_default_value_3) | يحصل على قيمة السمة، أو [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) إذا كانت القيمة غير محددة أو <c>null</c>. |
| [get_values(values, default_value)](#get_values_values_default_value_4) | يعيد القيم لجميع السمات في مصفوفة. |
| [get_values(values_count, default_value)](#get_values_values_count_default_value_5) | يعيد القيم لجميع السمات في مصفوفة. |
| [get_values_dump(default_value)](#get_values_dump_default_value_6) | يعيد القيم لجميع السمات في مصفوفة.<br/>            يُنصح باستخدام طريقة Aspose.Gis.Feature.GetValues(int,System.Object) لتجنب تخصيص الذاكرة الإضافي. |
| [get_values_list(attribute_name, separator, count)](#get_values_list_attribute_name_separator_count_7) | يحصل على قائمة القيم. نظير غير عام لـ List T GetValuesList |
| [is_value_null(attribute_name)](#is_value_null_attribute_name_8) | يحدد ما إذا كانت السمة المحددة قد تم تعيينها صراحةً إلى القيمة <c>null</c>. |
| [is_value_set(attribute_name)](#is_value_set_attribute_name_9) | يتحقق مما إذا كانت قيمة السمة مضبوطة في هذا العنصر. |
| [set_value(attribute_name, value)](#set_value_attribute_name_value_10) | يضبط القيمة. نظير غير عام لـ void SetValue (string attributeName, T value) |
| [set_value_null(attribute_name)](#set_value_null_attribute_name_11) | يضبط قيمة السمة إلى <c>null</c>. |
| [set_values(values)](#set_values_values_12) | يضبط قيمًا جديدة لجميع السمات.<br/>            كما يُنصح باستخدام طريقة [Feature.copy_values(input_feature)](/psd/python-net/aspose.gis/feature/) لتبسيط ضبط القيم في استدعاء واحد. |
| [unset_value(attribute_name)](#unset_value_attribute_name_13) | يزيل قيمة السمة من هذه الميزة. |


### Method: copy_values(input_feature) {#copy_values_input_feature_1}


```
 copy_values(input_feature) 
```

ينسخ قيم السمات من عنصر آخر.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| input_feature | [Feature](/psd/python-net/aspose.gis/feature) | الميزة لنسخ القيم منها. |

### Method: get_value(attribute_name) {#get_value_attribute_name_2}


```
 get_value(attribute_name) 
```

يحصل على قيمة السمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم السمة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| كائن | قيمة السمة. |


### Method: get_value_or_default(attribute_name, default_value) {#get_value_or_default_attribute_name_default_value_3}


```
 get_value_or_default(attribute_name, default_value) 
```

يحصل على قيمة السمة، أو [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) إذا كانت القيمة غير محددة أو <c>null</c>.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم السمة. |
| default_value | كائن | القيمة التي تُرجع إذا كانت قيمة السمة مفقودة. القيمة الافتراضية هي <see langword="null" />. |

**Returns**

| نوع | الوصف |
| :- | :- |
| كائن | قيمة السمة. |


### Method: get_values(values, default_value) {#get_values_values_default_value_4}


```
 get_values(values, default_value) 
```

يعيد القيم لجميع السمات في مصفوفة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| القيم | كائن |  |
| default_value | كائن | القيمة التي تُرجع إذا كانت قيمة السمة مفقودة (غير مُعيَّنة). القيمة الافتراضية هي <see langword="null" />.<br/>            فكر في استخدام '.Value' لفصل القيم 'غير المُعيَّنة' و '<see langword="null" />'. |

**Returns**

| نوع | الوصف |
| :- | :- |
| int | عدد السمات المنسوخة. |


### Method: get_values(values_count, default_value) {#get_values_values_count_default_value_5}


```
 get_values(values_count, default_value) 
```

يعيد القيم لجميع السمات في مصفوفة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| values_count | int | عدد القيم. |
| default_value | كائن | القيمة التي تُرجع إذا كانت قيمة السمة مفقودة (غير مُعيَّنة). القيمة الافتراضية هي <see langword="null" />.<br/>            فكر في استخدام '.Value' لفصل القيم 'غير المُعيَّنة' و '<see langword="null" />'. |

**Returns**

| نوع | الوصف |
| :- | :- |
| كائن | عدد السمات المنسوخة. |


### Method: get_values_dump(default_value) {#get_values_dump_default_value_6}


```
 get_values_dump(default_value) 
```

يعيد القيم لجميع السمات في مصفوفة.<br/>            يُنصح باستخدام طريقة Aspose.Gis.Feature.GetValues(int,System.Object) لتجنب تخصيص الذاكرة الإضافي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| default_value | كائن | القيمة التي تُرجع إذا كانت قيمة السمة مفقودة (غير مُعيَّنة). القيمة الافتراضية هي <see langword="null" />.<br/>            فكر في استخدام '.Value' لفصل القيم 'غير المُعيَّنة' و '<see langword="null" />'. |

**Returns**

| نوع | الوصف |
| :- | :- |
| كائن | مصفوفة جديدة لنسخ قيم السمات إليها. |


### Method: get_values_list(attribute_name, separator, count) {#get_values_list_attribute_name_separator_count_7}


```
 get_values_list(attribute_name, separator, count) 
```

يحصل على قائمة القيم. نظير غير عام لـ List T GetValuesList

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم السمة. |
| separator | string | سلسلة تُستخدم لفصل اسم السمة وقيمة الفهرس في التسلسل. |
| العدد | int | عدد القيم التي تُرجع (القيمة المفقودة تُملأ كقيمة null) |

**Returns**

| نوع | الوصف |
| :- | :- |
| كائن | قائمة القيم للسمات التي تختلف أسماؤها حسب قيمة فهرس التسلسل. |


### Method: is_value_null(attribute_name) {#is_value_null_attribute_name_8}


```
 is_value_null(attribute_name) 
```

يحدد ما إذا كانت السمة المحددة قد تم تعيينها صراحةً إلى القيمة <c>null</c>.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم السمة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | <see langword="true" /> إذا كانت قيمة السمة <c>null</c>; وإلا، <see langword="false" />. |


### Method: is_value_set(attribute_name) {#is_value_set_attribute_name_9}


```
 is_value_set(attribute_name) 
```

يتحقق مما إذا كانت قيمة السمة مضبوطة في هذا العنصر.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم السمة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | <see langword="true" /> إذا تم تعيين قيمة السمة المحددة; وإلا، <see langword="false" />. |


### Method: set_value(attribute_name, value) {#set_value_attribute_name_value_10}


```
 set_value(attribute_name, value) 
```

يضبط القيمة. نظير غير عام لـ void SetValue (string attributeName, T value)

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم الخاصية. |
| القيمة | كائن | قيمة السمة. |

### Method: set_value_null(attribute_name) {#set_value_null_attribute_name_11}


```
 set_value_null(attribute_name) 
```

يضبط قيمة السمة إلى <c>null</c>.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم الخاصية. |

### Method: set_values(values) {#set_values_values_12}


```
 set_values(values) 
```

يضبط قيمًا جديدة لجميع السمات.<br/>            كما يُنصح باستخدام طريقة [Feature.copy_values(input_feature)](/psd/python-net/aspose.gis/feature/) لتبسيط ضبط القيم في استدعاء واحد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| القيم | كائن | مصفوفة القيم الجديدة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| int | عدد قيم السمات المعينة. |


### Method: unset_value(attribute_name) {#unset_value_attribute_name_13}


```
 unset_value(attribute_name) 
```

يزيل قيمة السمة من هذه الميزة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | اسم السمة. |

