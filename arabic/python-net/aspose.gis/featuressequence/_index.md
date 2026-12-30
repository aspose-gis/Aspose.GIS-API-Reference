---
title: "فئة FeaturesSequence"
type: docs
weight: 870
url: /ar/python-net/aspose.gis/featuressequence/
---

**Summary:** [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence/) represents a set of vector features.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeaturesSequence

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| attributes | [BaseFeatureAttributeCollection](/psd/python-net/aspose.gis/basefeatureattributecollection) | r | يحصل على مجموعة السمات المخصصة للميزات في هذا [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r | يحصل على نظام الإحداثيات المكانية لتسلسل هذه الميزات. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [get_extent()](#get_extent__1) | يحصل على الامتداد المكاني لهذه الطبقة. |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_2) | يحفظ تسلسل العناصر إلى الطبقة. |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_3) | يحفظ تسلسل العناصر إلى الطبقة. |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_4) | يحفظ تسلسل العناصر إلى الطبقة. |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_5) | يحفظ تسلسل العناصر إلى الطبقة. |
| [split_to()](#split_to__6) | تقسيم العناصر حسب نوع الهندسة. |
| [where_equal(attribute_name, value)](#where_equal_attribute_name_value_7) | يختار العناصر التي تكون قيمة السمة لها مساوية للقيمة المقدمة. |
| [where_greater(attribute_name, value)](#where_greater_attribute_name_value_8) | يختار العناصر التي تكون قيمة السمة لها أكبر من القيمة المقدمة. |
| [where_greater_or_equal(attribute_name, value)](#where_greater_or_equal_attribute_name_value_9) | يختار العناصر التي تكون قيمة السمة لها أكبر أو مساوية للقيمة المقدمة. |
| [where_intersects(extent)](#where_intersects_extent_10) | يقوم بترشيح العناصر بناءً على الامتداد. |
| [where_intersects(geometry)](#where_intersects_geometry_11) | يقوم بترشيح العناصر بناءً على الهندسة المقدمة. |
| [where_intersects(sequence)](#where_intersects_sequence_12) | يقوم بترشيح العناصر بناءً على اتحاد جميع الهندسات في تسلسل العناصر الأخرى. |
| [where_not_equal(attribute_name, value)](#where_not_equal_attribute_name_value_13) | يختار العناصر التي تكون قيمة السمة لها غير مساوية للقيمة المقدمة. |
| [where_not_null(attribute_name)](#where_not_null_attribute_name_14) | يختار العناصر التي تكون السمة غير مساوية لـ null. |
| [where_null(attribute_name)](#where_null_attribute_name_15) | يختار العناصر التي تكون السمة مساوية لـ null. |
| [where_set(attribute_name)](#where_set_attribute_name_16) | يختار المعالم التي تم تعيين السمة لها. |
| [where_smaller(attribute_name, value)](#where_smaller_attribute_name_value_17) | يختار المعالم التي تكون قيمة السمة أصغر من القيمة المقدمة. |
| [where_smaller_or_equal(attribute_name, value)](#where_smaller_or_equal_attribute_name_value_18) | يختار المعالم التي تكون قيمة السمة أصغر أو مساوية للقيمة المقدمة. |
| [where_unset(attribute_name)](#where_unset_attribute_name_19) | يختار المعالم التي لم يتم تعيين السمة المحددة لها. |


### Method: get_extent() {#get_extent__1}


```
 get_extent() 
```

يحصل على الامتداد المكاني لهذه الطبقة.

**Returns**

| نوع | الوصف |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | امتداد مكاني لهذه الطبقة. |


### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_2}


```
 save_to(destination_path, destination_driver) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | string | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_3}


```
 save_to(destination_path, destination_driver) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_4}


```
 save_to(destination_path, destination_driver, options) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | string | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | خيارات عملية الحفظ. |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_5}


```
 save_to(destination_path, destination_driver, options) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | خيارات عملية الحفظ. |

### Method: split_to() {#split_to__6}


```
 split_to() 
```

تقسيم العناصر حسب نوع الهندسة.

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer[]](/psd/python-net/aspose.gis/vectorlayer) | طبقات ذات نفس نوع الهندسة. |


### Method: where_equal(attribute_name, value) {#where_equal_attribute_name_value_7}


```
 where_equal(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة مساوية للقيمة المقدمة. |


### Method: where_greater(attribute_name, value) {#where_greater_attribute_name_value_8}


```
 where_greater(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها أكبر من القيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة أكبر من القيمة المقدمة. |


### Method: where_greater_or_equal(attribute_name, value) {#where_greater_or_equal_attribute_name_value_9}


```
 where_greater_or_equal(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها أكبر أو مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة أكبر أو مساوية للقيمة المقدمة. |


### Method: where_intersects(extent) {#where_intersects_extent_10}


```
 where_intersects(extent) 
```

يقوم بترشيح العناصر بناءً على الامتداد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | نطاق الفلترة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات تتقاطع مع الهندسة المقدمة. |


### Method: where_intersects(geometry) {#where_intersects_geometry_11}


```
 where_intersects(geometry) 
```

يقوم بترشيح العناصر بناءً على الهندسة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | هندسة الفلترة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات تتقاطع مع الهندسة المقدمة. |


### Method: where_intersects(sequence) {#where_intersects_sequence_12}


```
 where_intersects(sequence) 
```

يقوم بترشيح العناصر بناءً على اتحاد جميع الهندسات في تسلسل العناصر الأخرى.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل الميزات الأخرى. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات تتقاطع مع اتحاد جميع الهندسات في تسلسل الميزات الأخرى. |


### Method: where_not_equal(attribute_name, value) {#where_not_equal_attribute_name_value_13}


```
 where_not_equal(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها غير مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة غير مساوية للقيمة المقدمة. |


### Method: where_not_null(attribute_name) {#where_not_null_attribute_name_14}


```
 where_not_null(attribute_name) 
```

يختار العناصر التي تكون السمة غير مساوية لـ null.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية غير مساوية لـ null. |


### Method: where_null(attribute_name) {#where_null_attribute_name_15}


```
 where_null(attribute_name) 
```

يختار العناصر التي تكون السمة مساوية لـ null.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية مساوية لـ null. |


### Method: where_set(attribute_name) {#where_set_attribute_name_16}


```
 where_set(attribute_name) 
```

يختار المعالم التي تم تعيين السمة لها.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية المحددة. |


### Method: where_smaller(attribute_name, value) {#where_smaller_attribute_name_value_17}


```
 where_smaller(attribute_name, value) 
```

يختار المعالم التي تكون قيمة السمة أصغر من القيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات التي تكون قيمة الخاصية فيها أصغر من القيمة المقدمة. |


### Method: where_smaller_or_equal(attribute_name, value) {#where_smaller_or_equal_attribute_name_value_18}


```
 where_smaller_or_equal(attribute_name, value) 
```

يختار المعالم التي تكون قيمة السمة أصغر أو مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات التي تكون قيمة الخاصية فيها أصغر أو مساوية للقيمة المقدمة. |


### Method: where_unset(attribute_name) {#where_unset_attribute_name_19}


```
 where_unset(attribute_name) 
```

يختار المعالم التي لم يتم تعيين السمة المحددة لها.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية غير مضبوطة. |


